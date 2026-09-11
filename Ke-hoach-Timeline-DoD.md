> Nguồn: `Loomline_Ke_hoach_trien_khai.xlsx` (cập nhật 10/09/2026) · cột công thức đếm/ghép tên của file Excel được bỏ · định danh đã mask · xem [[Home]]

# Kế hoạch triển khai 4 tuần

> Trạng thái, giờ thực tế và người làm được theo dõi trên **[GitHub Project](https://github.com/users/DuyNe07/projects/4)** (mỗi dòng timeline = một issue, mỗi tuần = một milestone). Trang này là bản gốc lịch, không cập nhật trạng thái.

| Mục | Nội dung |
|---|---|
| Tên dự án | Loomline (loom = khung dệt, line = đường ống dữ liệu). Guard chất lượng tên selvedge. |
| Một dòng cho CV | Loomline — snapshot-diff SCD pipeline for garment production tracking, on Airflow, dbt, SQL Server and Kubernetes. |
| Mục tiêu | Thay luồng sync TnA (.NET) bằng ELT: snapshot + diff hash → bronze SCD2 → dbt silver/gold → serve; ba luồng init/daily/backfill; Airflow trên k8s local; GitHub CI/CD → GHCR → Argo CD; KEDA + tải ×20. |
| Nghiệp vụ trong 4 tuần | Họ step phiếu sản lượng: Đan step 2 + May step 15–20 (đủ trong mirror). Phần thưởng tuần 4: Nhuộm 7–10. Step cần WFXGateway (3, 4, 5-start, 11, 12, 14) là phase 2. |
| Nguyên tắc cắt | Trễ thì cắt phạm vi theo cột 'Nếu trễ' của 3_DoD, không cắt chất lượng: diff đúng, test xanh, secret không vào Git. |
| Điểm dừng an toàn | Cuối tuần 2 đã có snapshot, SCD, dbt, gold và parity. Tuần 3–4 biến nó thành hệ thống chạy được và có số đo. |

## Timeline theo ngày
| Tuần | Ngày | Thứ | Dòng công việc | Chủ đề | Việc cụ thể | Bàn giao | Giờ |
|---|---|---|---|---|---|---|---|
| 0 | 09/09/2026 | Thứ 4 | Chuẩn bị | Chuẩn bị | Chốt 5 quyết định (ADR-001..005 trong tài liệu kỹ thuật). Tạo repo GitHub private loomline, cấu trúc thư mục, README khung, .gitignore, pre-commit detect-secrets. | Repo có commit đầu | 1 |
| 0 | 10/09/2026 | Thứ 5 | Chuẩn bị | Chuẩn bị | Bật Kubernetes trong Docker Desktop (16 CPU, 48 GB cho VM); cài helm, gh, argocd CLI; kubectl get nodes Ready. | Cụm 1 node Ready | 1 |
| 0 | 11/09/2026 | Thứ 6 | Chuẩn bị | Chuẩn bị | Tạo login loomline_ro (db_datareader trên TCMaster, TCPlanning, TCProduction, TCBarcode, TCIED) trên instance <lab-host>; thử sqlcmd; báo team một câu. | Login đọc được 22 bảng | 1 |
| 0 | 12/09/2026 | Thứ 7 | Chuẩn bị | Chuẩn bị | Đọc Airflow Assets, AssetOrTimeSchedule, outlet_events extra; đọc dbt snapshots, incremental, unit tests. Viết ADR-001 (nguồn = mirror), ADR-002 (Airflow 3, Celery). | 2 ADR | 1.5 |
| 0 | 13/09/2026 | Chủ nhật | Chuẩn bị | Chuẩn bị | Viết sql/bronze/tables.yaml: 22 bảng, khoá tự nhiên, cột hash, cột OC cho scope (lấy từ file Mapping 1_Bronze). | tables.yaml | 1 |
| 1 | 14/09/2026 | Thứ 2 | Hạ tầng | Nền k8s | Namespace loomline; Secret tay (loomline-db, airflow-conns, ghcr-pull, git-sync-key); mssql 2022 StatefulSet + PVC 50 GB + Service; tạo DB LoomlineDW và 7 schema (sql/ddl/00_schemas.sql). | sqlcmd vào LoomlineDW qua port-forward | 3 |
| 1 | 15/09/2026 | Thứ 3 | Hạ tầng | Airflow | Helm Airflow 3 với gitops/airflow/values.yaml: CeleryExecutor, Redis, Postgres subchart, git-sync dags/ từ GitHub; connection dw qua env; DAG hello chạy; airflow dags list trong pod. | Airflow UI mở, DAG hello xanh | 3 |
| 1 | 16/09/2026 | Thứ 4 | Hạ tầng | Image | docker/Dockerfile: apache/airflow:3 + msodbcsql18 + unixodbc + dbt-core + dbt-sqlserver + astronomer-cosmos + providers; build local, load vào Docker Desktop, trỏ values.yaml sang image; pod lên với image mới. | Image chạy trong cụm | 3 |
| 1 | 17/09/2026 | Thứ 5 | Bronze | Landing | Linked server SRC từ LoomlineDW tới mirror bằng loomline_ro; template land (Jinja) + tna_land_orders, tna_land_txn cho 10 bảng nhóm O + T (TRUNCATE + INSERT … SELECT); audit.snapshot_log. | 10 bảng land, log có dòng | 3 |
| 1 | 18/09/2026 | Thứ 6 | Bronze | Bronze SCD2 | sql/bronze/diff_template.sql.j2 + tables.yaml sinh diff cho 10 bảng: hash SHA2_256, dedupe khoá, FULL JOIN, đóng phiên bản, ghi I/U/D; DDL bronze (partition theo tháng, filtered index _is_current). | Bronze 10 bảng có phiên bản 0 | 3 |
| 1 | 19/09/2026 | Thứ 7 | Bronze | Tự kiểm | Bản sao 1.000 dòng: sửa 1, xoá 1, thêm 1 → diff → đúng 1 U, 1 D, 1 I; 4 ràng buộc SCD (singular SQL); procedure audit.rollback_snapshot; test pytest test_diff_iud.py. | Test I/U/D xanh, rollback chạy | 5 |
| 1 | 20/09/2026 | Chủ nhật | Bronze | Chốt tuần | Chạy land + diff hai lần liên tiếp (run 2 = 0 đổi); đo thời gian; DAG land phát Asset kèm extra snapshot_id và ghi audit.run_registry; ghi docs/measurements/w1.md; tag v0.1.0. | v0.1.0 | 5 |
| 2 | 21/09/2026 | Thứ 2 | Bronze | Land còn lại + dbt | Land + bronze nhóm R + P (12 bảng: Article*, Factory, FPPO, RecipeLinked, StripFactory*, BOM*); dbt init loomline, profiles env_var, dbt debug trong WSL2 và trong pod. | 22 bảng bronze; dbt debug OK | 3 |
| 2 | 22/09/2026 | Thứ 3 | Silver | dbt staging | sources.yml 22 bảng + freshness; view stg_* (Type 1, snake_case, ép kiểu); seed tna_master_step, tna_master_unit, config, dim_date; generic tests; dbt docs generate. | dbt build staging xanh | 3 |
| 2 | 23/09/2026 | Thứ 4 | Silver | Silver lõi | stg_sales_order (Type 3 tính lại), snp_sales_order (check), stg_fppo_line (line_key, line_role, PORId, Type 3 plan gốc), stg_output_ticket (ticket_date, is_counted_*), hist_output_ticket_status (Type 4). | 5 model + snapshot chạy | 3 |
| 2 | 24/09/2026 | Thứ 5 | Silver | Silver phụ + unit test | stg_article, stg_factory, stg_factory_assignment, stg_process_map, oc_scope; unit tests: PORId phát hành lại (OC <OC-A> / <ART-A>), article WIP May qua BOM, phiếu đếm theo step (Status 2 vs WFXExportStatus 1). | 3 unit test xanh | 3 |
| 2 | 25/09/2026 | Thứ 6 | Gold | Gold dim + step 2 | dim_order (Type 6), dim_article, dim_factory, dim_step, dim_date; macro count_rule(step); fct_step_status + fct_step_detail cho GREIGE_PRODUCTION (luật line, luỹ kế, phiếu vượt ngưỡng, NoOutput). | Step 2 ra số cho 766 OC | 3 |
| 2 | 26/09/2026 | Thứ 7 | Gold | Gold May + Cosmos | Step 15–20 (CUTTING, FG, SEWING, IRONING, PACKING, WASH) cùng macro, khác process code; fct_step_status_daily; Cosmos DAG tna_orders, tna_steps_knitting, tna_steps_sewing nối bằng Asset + wait_registry. | 3 DAG dbt chạy từ Airflow | 5 |
| 2 | 27/09/2026 | Chủ nhật | Gold | Parity + chốt tuần | tests/test_parity.py: so gold với TCTNA dev cho 766 OC theo step (ActualStart/Completed ngày, ProgressStatus, RequiredQty/CompletedQty ±0,5%, detail theo khoá); báo cáo theo step; giải thích lệch; tag v0.2.0. | Parity ≥ 95% các step làm; v0.2.0 | 5 |
| 3 | 28/09/2026 | Thứ 2 | Ba luồng | Ba luồng | dags/common/modes.py (RUN_MODES, scope_sql); audit.snapshot_scope; diff biết scope (xoá chỉ trong scope); params run_mode trên DAG land; audit.frozen_oc. | Daily land theo scope | 3 |
| 3 | 29/09/2026 | Thứ 3 | Ba luồng | Init + chuỗi daily | tna_init (force_reinit, op S, dbt --full-refresh) chạy lại từ DB sạch; chuỗi daily 22:00: Asset extra snapshot_id, SqlSensor deferrable wait_registry, AssetOrTimeSchedule 22:30 dự phòng. | Init xong < 30 phút; daily nối end-to-end | 3 |
| 3 | 30/09/2026 | Thứ 4 | Ba luồng | Selvedge + serve | dbt tests trong DAG; guard hồi quy → audit.quarantine; MERGE serve trong transaction theo lô 25 OC; replace detail theo (step, source); tna_publish; parity chạy sau publish. | Serve có dữ liệu, guard chặn được ca thử | 3 |
| 3 | 01/10/2026 | Thứ 5 | Ba luồng | Backfill | tna_backfill @monthly catchup 2025-01 → 2026-06: scope theo tháng giao và quy tắc hoàn thành (Closed/Shipped hoặc ngày giao + 60 ngày), lineage_mode = reconstructed, delete+insert theo tháng; chạy 18 tháng qua đêm; 3 truy vấn BA. | 18 DagRun xanh, 3 truy vấn có kết quả | 3 |
| 3 | 02/10/2026 | Thứ 6 | CI/CD | CI | .github/workflows/ci.yml: ruff, sqlfluff (tsql), pytest DAG integrity, diff-unit trên mssql service container, dbt build tag:unit; branch protection main; PR mẫu đỏ khi phá test. | CI xanh trên PR | 3 |
| 3 | 03/10/2026 | Thứ 7 | CI/CD | Image + Argo CD | image.yml → GHCR (tag sha + semver), imagePullSecret; gitops/airflow (Chart.yaml dependency + values), gitops/argocd/application.yaml; cài Argo CD, Application sync automated + selfHeal; bump tag = một commit. | Argo Synced/Healthy | 5 |
| 3 | 04/10/2026 | Chủ nhật | CI/CD | Kiểm end-to-end + chốt tuần | Merge main → image → bump tag → Argo sync → pod mới trong 10 phút; daily đã chạy 3 đêm liên tiếp không can thiệp tay; runbook cập nhật; tag v0.3.0. | v0.3.0 | 5 |
| 4 | 05/10/2026 | Thứ 2 | Scale | KEDA | Cài KEDA; workers.keda.enabled=true, ScaledObject min 1 max 8, trigger postgresql đếm task queued+running; kiểm kubectl get hpa; queue land/dbt/publish. | Worker scale thấy được | 3 |
| 4 | 06/10/2026 | Thứ 3 | Scale | Tải ×20 | Script sinh load.FPPOOutput, load.ProductionOutput ×20 (≈20 triệu dòng, khoá hậu tố, giữ phân phối); đo land + diff baseline; land theo lô Id 500 K bằng dynamic task mapping. | Số đo baseline | 3 |
| 4 | 07/10/2026 | Thứ 4 | Scale | Đòn bẩy | Diff theo bucket hash 8 task song song (worker 1→8); columnstore bronze history; filtered index; dbt threads 4→16; ghi số đo trước/sau từng đòn bẩy vào docs/measurements/w4.md. | Bảng số đo | 3 |
| 4 | 08/10/2026 | Thứ 5 | Kể chuyện | Quan sát + dọn dẹp | dbt docs artifact trong CI; 3 truy vấn audit làm dashboard tối thiểu (Grafana nếu còn giờ); rà secret, .gitignore, detect-secrets; mask fixture. | Repo sạch | 3 |
| 4 | 09/10/2026 | Thứ 6 | Kể chuyện | Kể chuyện | README: kiến trúc, số đo, bài học; GIF demo Airflow grid + Argo; tổng hợp ADR; điền số thật vào 3 dòng CV. | README + CV | 3 |
| 4 | 10/10/2026 | Thứ 7 | Nhuộm (thưởng) | Phần thưởng Nhuộm | stg_bom_routing (has_hp/lp/fin, chain head, base article, tri-state), stg_dye_fpo; step 7, 8, 9, 10 với luật đếm riêng (WFXExportStatus; op 96 không cộng dồn; op 162/235); parity Nhuộm. Không kịp thì viết retro. | Nhuộm 4 step hoặc retro | 5 |
| 4 | 11/10/2026 | Chủ nhật | Kể chuyện | Chốt dự án | Parity cuối; tag v0.4.0; retro (đúng/sai/học được); cập nhật backlog phase 2; chốt số đo cuối cùng cho CV. | v0.4.0 | 5 |

## Điều kiện xong (DoD) và quy tắc cắt
| Tuần | Tiêu chí | Mục tiêu đo được | Cách đo | Thực tế | Đạt? | Nếu trễ thì cắt |
|---|---|---|---|---|---|---|
| 1 | Diff SCD2 đúng | Bản sao 1.000 dòng: sửa 1, xoá 1, thêm 1 → đúng 1 U, 1 D, 1 I; chạy lại → 0 đổi | pytest test_diff_iud.py |  |  | Bỏ git-sync, mount DAG bằng ConfigMap tạm; rollback_snapshot dời sang tuần 3 |
| 1 | Ràng buộc SCD | 4 singular test xanh trên 10 bảng bronze | dbt test / SQL |  |  |  |
| 1 | Thời gian land | 10 bảng nhóm O + T dưới 3 phút | audit.snapshot_log |  |  |  |
| 1 | Asset + registry | DAG land phát Asset kèm snapshot_id và ghi run_registry | Airflow Asset view |  |  |  |
| 2 | dbt build xanh | Mọi model, snapshot, seed, test xanh với target lab | dbt build |  |  | Chỉ làm step 2 và 17 (SEWING), các step May khác sang tuần 4 |
| 2 | Parity họ phiếu sản lượng | ≥ 95% OC khớp ActualStart/Completed (ngày), ProgressStatus, qty ±0,5% cho step 2, 15–20 trên 766 OC; mọi lệch có nguyên nhân | test_parity.py → audit.parity_diff |  |  | Hạ ngưỡng 90% nếu lệch do luật cũ sai đã được giải thích |
| 2 | Unit test | 3 unit test crux xanh (PORId, article WIP, phiếu đếm) | dbt unit tests |  |  | Còn 1 |
| 2 | dbt docs | Mở được docs từ pod hoặc artifact | dbt docs generate |  |  |  |
| 3 | Daily ổn định | 3 đêm liên tiếp chạy end-to-end không can thiệp tay; 22:00 tới serve dưới 20 phút | Airflow grid + run_registry |  |  | Argo CD dời sang tuần 4, CD tạm bằng git-sync |
| 3 | Backfill | 18 tháng (2025-01 → 2026-06) xong một đêm; không trùng (oc_no, step_code, delivery_month); 3 truy vấn BA có kết quả | DagRun + SQL |  |  | Chỉ 6 tháng cuối 2025 |
| 3 | CI | PR đỏ khi phá một unit test; PR xanh khi sửa | GitHub Actions |  |  |  |
| 3 | CD | Merge main → image mới → bump tag → pod mới trong 10 phút | Argo CD app get |  |  |  |
| 3 | Guard hồi quy | Ca thử: hạ một step Completed trong gold → quarantine có dòng, publish không chạy | audit.quarantine |  |  |  |
| 4 | Scale | 20 triệu dòng land + diff dưới 15 phút; daily end-to-end dưới 40 phút | measurements/w4.md |  |  | ×20 chỉ trên FPPOOutput |
| 4 | KEDA | Worker scale 1 → ≥ 4 khi diff bucket chạy; về 1 sau cooldown | kubectl get hpa |  |  |  |
| 4 | README | Người ngoài đọc hiểu kiến trúc và số đo trong 10 phút; repo không có mật khẩu hay dữ liệu định danh | Tự đọc + detect-secrets |  |  | Bỏ Grafana và Nhuộm |
| 4 | Phần thưởng Nhuộm | Parity step 7–10 ≥ 90% | test_parity.py |  |  | Bỏ, ghi vào backlog |

Tiếp: [[Rui-ro-va-Backlog]]
