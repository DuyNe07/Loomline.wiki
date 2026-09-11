> Nguồn: `Loomline_Tai_lieu_ky_thuat.docx` v1.0 (10/09/2026) · định danh khách/OC/IP đã được mask · xem [[Home]]

# 5. Kiến trúc CI/CD

## 5.1. Repo và nhánh

Cấu trúc repo

```text
loomline/
├── dags/                      tna_land_{ref,orders,plan,txn}, tna_orders, tna_steps_*, tna_publish, tna_init, tna_backfill
│   └── common/                registry.py, assets.py, land.py, modes.py (run_mode + scope), config.py
├── sql/ddl/                   00_schemas, land, bronze (partition, index), audit, serve (DDL TCTNA), load (×20)
├── sql/bronze/                diff_template.sql.j2 + tables.yaml (khoá, cột hash, cột OC)
├── sql/publish/               guard_regressions.sql, merge_steps.sql, replace_details.sql, upsert_orders.sql
├── dbt/                       dbt_project.yml, models/{staging,silver,gold}, snapshots/, seeds/, tests/, unit_tests/
├── tests/                     test_dag_integrity.py, test_diff_iud.py, test_parity.py
├── gitops/                    airflow/values.yaml, argocd/application.yaml, keda/scaledobject.yaml, mssql/statefulset.yaml
├── docker/Dockerfile          airflow + dbt-core + dbt-sqlserver + msodbcsql18 + astronomer-cosmos
├── .github/workflows/         ci.yml, image.yml
├── docs/                      adr/, measurements/, runbook.md
└── README.md
```

main được bảo vệ: chỉ merge qua PR, CI phải xanh, một reviewer (chính bạn, để luyện thói quen).

Nhánh tính năng đặt theo tuần và việc: w1/landing-bronze, w2/dbt-silver, …; squash merge để lịch sử sạch.

Tag v0.1.0 … v0.4.0 cuối mỗi tuần; image mang cả tag sha lẫn semver.

> ⚠️ **Cập nhật 11/09/2026:** repo đã có thêm nhánh `dev` và `uat` (uat được bảo vệ). Mô hình nhánh, rule bảo vệ và chỗ lệch với mục này ("main được bảo vệ, một reviewer", `targetRevision: main`, `pull_request: branches: [main]`) xem [[Quy-trinh-nhanh-va-PR]] và [[Diem-lech-tai-lieu]].

## 5.2. CI: ci.yml

| **Job** | **Chạy khi** | **Việc làm** | **Điều kiện xanh** |
| --- | --- | --- | --- |
| lint | mọi push, PR | ruff (Python), sqlfluff dialect tsql (models dbt), yamllint (gitops) | 0 lỗi |
| dag-integrity | mọi push, PR | pytest: DagBag import không lỗi, không vòng, mọi task có owner và timeout, mọi Asset có DAG phát | pytest xanh |
| diff-unit | mọi push, PR | Service container mcr.microsoft.com/mssql/server:2022-latest; tạo bản sao 1.000 dòng; chạy diff hai lần; assert 1 U / 1 D / 1 I rồi 0 | assert đúng |
| dbt-build | PR vào main | dbt deps → dbt seed → dbt build --select tag:unit với fixture nhỏ trên service container | 0 test đỏ |
| dbt-docs | merge main | dbt docs generate, upload artifact | artifact có |

Khung job dbt-build (rút gọn)

```yaml
name: ci
on: { push: { branches: ['**'] }, pull_request: { branches: [main] } }
jobs:
  dbt-build:
    runs-on: ubuntu-latest
    services:
      mssql:
        image: mcr.microsoft.com/mssql/server:2022-latest
        env: { ACCEPT_EULA: Y, MSSQL_SA_PASSWORD: ${{ secrets.CI_SA_PASSWORD }} }
        ports: ['1433:1433']
        options: >-
          --health-cmd "/opt/mssql-tools18/bin/sqlcmd -C -S localhost -U sa -P $MSSQL_SA_PASSWORD -Q 'SELECT 1'"
          --health-interval 10s --health-retries 10
    steps:
      - uses: actions/checkout@v4
      - uses: actions/setup-python@v5
        with: { python-version: '3.11', cache: pip }
      - run: sudo ACCEPT_EULA=Y apt-get install -y msodbcsql18 unixodbc-dev
      - run: pip install -r requirements-ci.txt
      - run: sqlcmd -C -S localhost -U sa -P "$CI_SA_PASSWORD" -i sql/ddl/00_schemas.sql -i tests/fixtures/bronze_mini.sql
      - run: cd dbt && dbt deps && dbt seed --target ci && dbt build --select tag:unit --target ci
        env: { LOOMLINE_DB_HOST: localhost, LOOMLINE_DB_USER: sa, LOOMLINE_DB_PASSWORD: ${{ secrets.CI_SA_PASSWORD }} }
```

## 5.3. Build image: image.yml

Kích hoạt khi merge vào main và khi tạo tag v*; dùng docker/build-push-action với cache GitHub Actions.

Image ghcr.io/<user>/loomline-airflow gắn tag sha-<7 ký tự> và v0.x.y; permissions: packages: write cho GITHUB_TOKEN.

Dockerfile: từ apache/airflow:3.x-python3.11 → cài msodbcsql18 + unixodbc bằng root → về user airflow cài dbt-core, dbt-sqlserver, astronomer-cosmos, apache-airflow-providers-microsoft-mssql, apache-airflow-providers-common-sql → copy dbt/ (chỉ để dbt deps sẵn; code thật do git-sync kéo).

Bước cuối của workflow mở PR tự động bump image.tag trong gitops/airflow/values.yaml (hoặc commit thẳng nếu muốn nhanh); Argo CD nhìn thấy commit này.

## 5.4. CD: hai kênh

| **Kênh** | **Thay đổi gì** | **Cơ chế** | **Độ trễ** | **Rollback** |
| --- | --- | --- | --- | --- |
| git-sync | Code DAG, dbt models, SQL template | Sidecar kéo nhánh main mỗi 60 giây vào volume dags; dag-processor parse lại | ≈1 phút | git revert rồi đợi 1 phút |
| Argo CD | Helm values (image tag, replicas, resources), KEDA ScaledObject, mssql manifest | Application trỏ gitops/; sync policy automated + selfHeal + prune; poll GitHub 3 phút | ≈3–5 phút + rolling restart | git revert; Argo tự đồng bộ về bản cũ |

gitops/argocd/application.yaml (chart Airflow được vendor vào gitops/airflow qua Chart.yaml dependency)

```yaml
apiVersion: argoproj.io/v1alpha1
kind: Application
metadata: { name: loomline-airflow, namespace: argocd }
spec:
  project: default
  source:
    repoURL: https://github.com/<user>/loomline.git
    targetRevision: main
    path: gitops/airflow
    helm: { valueFiles: [values.yaml] }
  destination: { server: https://kubernetes.default.svc, namespace: loomline }
  syncPolicy:
    automated: { prune: true, selfHeal: true }
    syncOptions: [CreateNamespace=true]
```

## 5.5. Đường đi của một thay đổi

Sửa model dbt hoặc DAG trên nhánh w2/…, chạy dbt build --target dev trong WSL2 để tự kiểm.

Mở PR: CI chạy lint, dag-integrity, diff-unit, dbt-build. Đỏ thì không merge được.

Merge vào main: git-sync kéo code mới vào cụm trong 1 phút; DAG chạy tối 22:00 đã dùng bản mới.

Nếu đổi dependency Python hoặc Dockerfile: image.yml build, đẩy GHCR, bump tag trong gitops/airflow/values.yaml.

Argo CD thấy commit bump tag, đồng bộ Helm release, pod scheduler/worker rolling restart với image mới.

Kiểm: argocd app get loomline-airflow Healthy/Synced; kubectl -n loomline get pods; DAG test tna_land_txn chạy tay một snapshot.

## 5.6. Môi trường

| **Môi trường** | **Ở đâu** | **Dữ liệu** | **Ai chạy** |
| --- | --- | --- | --- |
| dev | WSL2: dbt target dev → schema dev_duy trong LoomlineDW; Airflow không cần | Bronze thật của Lab | Bạn, tay |
| ci | GitHub runner + mssql service container | Fixture nhỏ (vài trăm dòng, đã mask) | GitHub Actions |
| lab | Cụm k8s local, target lab | Bronze thật, serve so parity với TCTNA | Airflow theo lịch |


---
← [[Ky-thuat-4-Dich-vu-du-lieu]] · [[Ky-thuat-6-Scale-Van-hanh]] →
