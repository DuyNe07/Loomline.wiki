> Nguồn: `Loomline_Tai_lieu_ky_thuat.docx` v1.0 (10/09/2026) · định danh khách/OC/IP đã được mask · xem [[Home]]

# 3. Hạ tầng

> ⚠️ **Cập nhật 11/09/2026 — bỏ Docker Desktop.** Runtime là **Docker Engine cài trong WSL2 Ubuntu + kind** (cụm `loomline`, context `kind-loomline`). Mọi chỗ trong mục này nói Docker Desktop, Settings → Kubernetes, context `docker-desktop` hay `host.docker.internal` đều được thay bằng [[Runtime-k8s-tren-WSL2]]; phần còn lại (mssql StatefulSet, Airflow Helm, KEDA, Argo CD, tài nguyên) giữ nguyên.

## 3.1. Máy và môi trường

| **Thành phần** | **Giá trị / phiên bản** | **Ghi chú** |
| --- | --- | --- |
| Máy | <lab-host-name>, IP <lab-host>, Windows 11 Pro | Chính là máy đang giữ SQL Server dev của team; Lab chỉ đọc instance đó |
| CPU / RAM / Disk | i9-14900KF 24C/32T · 128 GB · ~290 GB trống | Docker Desktop cấp 16 CPU, 48 GB cho VM WSL2 là đủ |
| Container runtime | Docker Desktop 4.x + WSL2 Ubuntu | Bật Kubernetes trong Settings → Kubernetes |
| Kubernetes | Docker Desktop k8s, một node, kubectl context docker-desktop | kind chỉ dùng ở phase 2 cho bài đa node |
| Công cụ CLI | kubectl, helm 3, gh, git, sqlcmd (ODBC 17/18), python 3.11, dbt-core trong WSL2 | dbt và msodbcsql18 chạy trong Linux (WSL2 và image), không native Windows |
| SQL Server nguồn | SQL Server 2022 Developer trên máy, 5 DB TC* | Login loomline_ro chỉ có db_datareader trên 5 DB |

## 3.2. Cụm Kubernetes: namespace loomline

| **Workload** | **Kind** | **Số bản** | **Image / chart** | **Lưu trữ** | **Vai trò** |
| --- | --- | --- | --- | --- | --- |
| mssql | StatefulSet | 1 | mcr.microsoft.com/mssql/server:2022-latest | PVC 50 GB (data) + PVC 20 GB (backup) | Kho LoomlineDW |
| airflow-scheduler | Deployment | 1 | ghcr.io/<user>/loomline-airflow:<sha> | — | Lập lịch, parse DAG |
| airflow-api-server | Deployment | 1 | cùng image | — | UI + REST v2 (Airflow 3) |
| airflow-worker | Deployment (KEDA ScaledObject) | 1 → 8 | cùng image | — | Chạy task Celery; queue land, dbt, publish |
| airflow-triggerer | Deployment | 1 | cùng image | — | Sensor deferrable (wait_registry) |
| airflow-dag-processor | Deployment | 1 | cùng image | — | Parse DAG tách khỏi scheduler (Airflow 3) |
| git-sync | sidecar | — | registry.k8s.io/git-sync | emptyDir | Kéo thư mục dags/ và dbt/ từ GitHub mỗi 60 giây |
| postgresql | StatefulSet (subchart) | 1 | bitnami/postgresql | PVC 10 GB | Metadata Airflow |
| redis | StatefulSet (subchart) | 1 | bitnami/redis | PVC 2 GB | Broker Celery |
| keda-operator | Deployment (ns keda) | 1 | kedacore/keda | — | Autoscale worker |
| argocd | Deployment set (ns argocd) | — | argoproj/argocd | PVC nhỏ | GitOps: đồng bộ Helm values và tag image |

Cài đặt theo thứ tự: namespace và Secret → mssql → Airflow (Helm) → KEDA → Argo CD. Airflow được cài bằng Helm lần đầu để có vòng lặp nhanh; từ tuần 3 Argo CD sở hữu release đó bằng cùng values.yaml trong thư mục gitops/.

Bộ lệnh dựng cụm tuần 1 (giá trị secret nhập tay, không lưu file)

```bash
kubectl create namespace loomline
kubectl -n loomline create secret generic loomline-db --from-literal=SA_PASSWORD=... --from-literal=LOOMLINE_DB_PASSWORD=...
kubectl -n loomline create secret generic airflow-conns \
  --from-literal=AIRFLOW_CONN_DW='mssql+pyodbc://loomline:***@mssql.loomline.svc:1433/LoomlineDW?driver=ODBC+Driver+18+for+SQL+Server&TrustServerCertificate=yes'
helm repo add apache-airflow https://airflow.apache.org && helm repo update
helm upgrade --install airflow apache-airflow/airflow -n loomline -f gitops/airflow/values.yaml
helm repo add kedacore https://kedacore.github.io/charts && helm install keda kedacore/keda -n keda --create-namespace
kubectl create namespace argocd && kubectl apply -n argocd -f https://raw.githubusercontent.com/argoproj/argo-cd/stable/manifests/install.yaml
```

## 3.3. Lưu trữ và sao lưu

PVC của Docker Desktop nằm trên đĩa máy (hostPath qua WSL2). Dung lượng dự kiến: land ≈ 2 GB, bronze ≈ 6 GB sau 4 tuần, load ×20 ≈ 25 GB.

Sao lưu hằng đêm bằng CronJob k8s chạy BACKUP DATABASE LoomlineDW TO DISK vào PVC backup, rồi kubectl cp bản mới nhất ra thư mục trên máy; giữ 7 bản.

Metadata Airflow (Postgres) dump mỗi tuần; mất metadata không mất dữ liệu, chỉ mất lịch sử run.

Bronze giữ mãi (đó là sổ cái); land bị ghi đè mỗi run; audit giữ 90 ngày.

## 3.4. Mạng và kết nối

| **Tên kết nối** | **Từ → tới** | **Xác thực** | **Dùng cho** |
| --- | --- | --- | --- |
| Linked server SRC | mssql (pod) → <lab-host>,1433 (host) | login loomline_ro, db_datareader trên 5 DB TC* | Land 22 bảng bằng INSERT … SELECT |
| Airflow conn dw | worker → mssql.loomline.svc | login loomline (db_owner LoomlineDW) | Mọi task SQL, dbt, publish |
| dbt profile loomline | worker → mssql.loomline.svc | env LOOMLINE_DB_USER / PASSWORD | Cosmos chạy dbt trong image |
| Postgres metadata | scheduler, api-server, worker → postgresql | secret của chart | Airflow |
| Redis broker | scheduler, worker → redis | secret của chart | Celery |
| GHCR | kubelet → ghcr.io | imagePullSecret (PAT read:packages) | Kéo image loomline-airflow |
| GitHub | git-sync, Argo CD → github.com | deploy key read-only | Kéo dags/, dbt/, gitops/ |
| WFXGateway (phase 2) | mssql → <wfx-gateway-host> (prod ERP, read-only) | login read-only riêng, cần xin | Step 3, 4, 5-start, 11, 12, 14 |

Đường mạng duy nhất từ cụm ra máy chủ là kết nối 1433 tới host (Docker Desktop cấp qua host.docker.internal hoặc IP máy). Cụm không mở cổng vào; GitHub và GHCR chỉ bị kéo, không đẩy vào.

## 3.5. Secret và cấu hình

Secret k8s tạo tay ở tuần 1: loomline-db, airflow-conns, ghcr-pull, git-sync-key. Sealed Secrets là phase 2.

Airflow đọc connection từ biến môi trường AIRFLOW_CONN_* (chart map từ Secret); không dùng Variable cho secret.

dbt đọc profiles.yml sinh từ env_var(); file profiles nằm trong image nhưng không chứa giá trị.

Cấu hình nghiệp vụ (site pattern, process code, tolerance, cửa sổ scope) nằm trong seed config.csv → gold.config; đổi cấu hình là một PR.

## 3.6. Dự trù tài nguyên

| **Thành phần** | **CPU request / limit** | **RAM request / limit** | **Ghi chú** |
| --- | --- | --- | --- |
| mssql | 2 / 8 | 8 Gi / 24 Gi | Bật MSSQL_MEMORY_LIMIT_MB=20000; tải ×20 cần tới limit |
| airflow-scheduler | 0.5 / 2 | 1 Gi / 2 Gi |  |
| airflow-api-server | 0.5 / 1 | 1 Gi / 2 Gi |  |
| airflow-worker (mỗi bản) | 0.5 / 2 | 1 Gi / 3 Gi | dbt threads 8 chạy trong worker |
| airflow-triggerer | 0.2 / 1 | 512 Mi / 1 Gi |  |
| postgresql, redis | 0.5 / 1 mỗi cái | 512 Mi / 1 Gi |  |
| Tổng khi 8 worker | ≈ 10 / 30 | ≈ 20 Gi / 55 Gi | Docker Desktop cấp 16 CPU, 48 GB là đủ nếu limit không đồng thời chạm |


---
← [[Ky-thuat-2-Kien-truc]] · [[Ky-thuat-4-Dich-vu-du-lieu]] →
