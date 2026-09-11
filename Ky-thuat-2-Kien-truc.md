> Nguồn: `Loomline_Tai_lieu_ky_thuat.docx` v1.0 (10/09/2026) · định danh khách/OC/IP đã được mask · xem [[Home]]

# 2. Kiến trúc tổng thể

## 2.1. Luồng dữ liệu

Dữ liệu chảy một chiều từ trái sang phải. Airflow điều khiển từng chặng, mỗi chặng ghi vào một schema riêng của LoomlineDW, và chỉ có chặng cuối (publish) chạm vào serve.

| **Chặng** | **Từ** | **Tới** | **Cơ chế** | **Chạy bởi** |
| --- | --- | --- | --- | --- |
| 1. Land | 5 DB mirror qua linked server SRC | land.* (22 bảng) | TRUNCATE + INSERT … SELECT, có scope theo OC ở daily/backfill | SQLExecuteQueryOperator |
| 2. Diff → Bronze | land.* | bronze.* SCD2 | HASHBYTES SHA2_256 trên cột nghiệp vụ; FULL JOIN theo khoá tự nhiên; ghi I/U/D; đóng phiên bản cũ | SQL template Jinja, một task mỗi bảng |
| 3. Silver | bronze.* | silver.stg_*, hist_*, snp_* | dbt view/table/snapshot; Type 1 + Type 3 tính lại, Type 4 dẫn xuất, chín bẫy xử lý một lần | Cosmos → TaskGroup dbt |
| 4. Gold | silver.* | gold.dim_*, gold.fct_* | dbt incremental delete+insert theo (oc_no, step_code); periodic snapshot append | Cosmos |
| 5. Selvedge | gold.* + serve.* | audit.quarantine, audit.dq_results | dbt tests + SQL guard hồi quy; fail thì dừng trước publish | SQLCheckOperator + @task |
| 6. Publish | gold.* | serve.TnaOrder* | MERGE trong transaction theo lô OC; thay trọn detail theo (step, source) | @task Python mở transaction, chạy script SQL |

## 2.2. Nguyên tắc thiết kế

**Idempotent theo snapshot.** Chạy lại một task cho cùng snapshot_id cho cùng kết quả; bronze diff không tạo phiên bản khi hash bằng nhau.

**Bronze là sổ cái.** Nguồn ghi đè và xoá cứng, nên bronze là nơi duy nhất còn lịch sử; mọi kiểu SCD ở tầng trên đều dẫn xuất được từ bronze.

**Một task, một bảng.** Không loop per OC trong Python; đơn vị song song là câu SQL set-based, đơn vị quan sát là task.

**Cờ dataset tách khỏi cờ job.** Asset nói 'dữ liệu X của snapshot S đã có'; run_registry nói 'DAG Y của snapshot S đã xong'. Hai điều kiện đều phải đúng.

**Ba luồng, một bộ code.** init, daily, backfill khác nhau ở tham số run_mode, hàm scope và đích ghi; không có DAG riêng cho từng nghiệp vụ.

**Schema đích là hợp đồng.** serve giữ DDL TCTNA; cột người dùng nhập (TargetDate, PlannedCompletionDate, IsTracked, Weight) không bao giờ bị pipeline chạm.

**Hằng số là dữ liệu.** Site pattern, process code, tolerance nằm trong seed và gold.config, model đọc bằng join.

**Tri-state được giữ.** IsApplicable là 1, 0 hoặc NULL; thiếu BOM trong IED là NULL, không phải 0.

## 2.3. Quyết định kiến trúc

| **Chủ đề** | **Quyết định** | **Vì sao** |
| --- | --- | --- |
| Runtime | Apache Airflow 3.x, Helm chart chính thức, CeleryExecutor + Redis, metadata Postgres trong cụm | Asset API, Task SDK, AssetOrTimeSchedule; Celery để luyện KEDA scale worker |
| Kho dữ liệu | SQL Server 2022 Developer chạy StatefulSet trong k8s, DB LoomlineDW, 7 schema | Cùng engine với nguồn nên linked server và T-SQL dùng lại được; tách hẳn khỏi instance của team |
| Extract | Linked server SRC từ LoomlineDW tới mirror, login read-only; INSERT … SELECT theo bảng | Nhanh nhất, không qua Python; script sync của team đã kéo 2,9 triệu dòng trong 90 giây theo cách này |
| Bắt thay đổi | Snapshot trọn + diff hash theo khoá tự nhiên, không watermark | Đo được: ModifiedDate lọt ExecuteUpdate, Id không ổn định, không CDC |
| Transform | T-SQL trong dbt-core 1.9 + dbt-sqlserver, chạy qua astronomer-cosmos | Test, doc, lineage, unit test bằng fixture; grid Airflow chính là lineage dbt |
| Publish | MERGE vào serve sau guard hồi quy; không có Force | Mọi run là rebuild trọn scope; hồi quy bị chặn ở quarantine chứ không đè |
| Điều phối | Asset kèm extra snapshot_id + audit.run_registry + SqlSensor deferrable | Mô phỏng DataSetProgress và SyncJob.Phase của .NET, nhưng nhìn thấy được trên UI |
| Ba luồng | run_mode init/daily/backfill; backfill @monthly catchup theo tháng giao | Daily là chính; backfill nạp đơn hoàn thành cho BA; init tách riêng để không giả vờ có lịch sử |
| CI/CD | GitHub Actions (CI + image lên GHCR) → git-sync cho DAG/dbt → Argo CD cho Helm values và tag image | Cụm chỉ cần kết nối ra ngoài; không mở cổng vào máy |
| Scale | KEDA scale worker 1 → 8 theo task queued/running trong Postgres; tải ×20 trên FPPOOutput + ProductionOutput | Có số đo trước/sau cho từng đòn bẩy |


---
← [[Ky-thuat-1-Tong-quan]] · [[Ky-thuat-3-Ha-tang]] →
