> Nguồn: `Loomline_Tai_lieu_ky_thuat.docx` v1.0 (10/09/2026) · định danh khách/OC/IP đã được mask · xem [[Home]]

# 6. Scale và vận hành

## 6.1. KEDA autoscale worker

Helm chart Airflow có sẵn workers.keda.enabled=true; KEDA tạo ScaledObject với trigger postgresql chạy câu đếm task ở trạng thái running + queued chia cho worker_concurrency.

Cấu hình: minReplicaCount 1, maxReplicaCount 8, pollingInterval 10 giây, cooldownPeriod 120 giây; queue land và dbt chung worker, publish riêng worker concurrency 2.

Quan sát bằng kubectl -n loomline get hpa và biểu đồ số worker theo thời gian; chương scale ghi số này cạnh thời gian land.

## 6.2. Bài đo ×20

| **Đòn bẩy** | **Làm gì** | **Đo gì** | **Tuần** |
| --- | --- | --- | --- |
| Land theo lô | Dynamic task mapping chia ProductionOutput ×20 (≈11 triệu dòng) theo khoảng Id 500 K, pool land = 6 | Thời gian land tuần tự so với 6 lô; số worker KEDA kéo lên | 4 |
| Diff theo bucket hash | Chia diff theo ABS(CHECKSUM(khoá)) % 8, 8 task song song, gộp kết quả | Thời gian FULL JOIN; CXPACKET, PAGEIOLATCH trên mssql | 4 |
| Columnstore + partition | Clustered columnstore cho bronze history; filtered index _is_current = 1; partition theo tháng | Kích thước đĩa; thời gian truy vấn as-of | 4 |
| dbt threads | 4 → 16 | Tổng thời gian dbt build; số model chạy song song | 4 |
| Type 4 ở bronze | Tách bronze_current + bronze_history khi phiên bản > 10 triệu | Thời gian diff trước/sau | phase 2 |
| KubernetesExecutor, kind đa node (kind đã dùng từ tuần 0, phase 2 chỉ thêm node) | So sánh executor; node mất | Độ trễ khởi động task; hành vi khi mất node | phase 2 |

Điều kiện xong của chương trong 4 tuần: land + diff 20 triệu dòng dưới 15 phút, daily end-to-end dưới 40 phút, và một trang docs/measurements/ ghi số đo trước/sau từng đòn bẩy.

## 6.3. Quan sát

Airflow UI: grid theo snapshot, Asset view cho bus dữ liệu, task log; REST v2 cho script parity đọc trạng thái DagRun.

Bảng audit là dashboard tối thiểu: ba truy vấn cố định trong docs/runbook.md (run hôm nay, dòng I/U/D theo bảng, quarantine mở).

Grafana + Prometheus (statsd exporter của chart) là tuỳ chọn tuần 4 nếu còn giờ; OpenLineage + Marquez là phase 2.

Cảnh báo: on_failure_callback gửi email qua SMTP cá nhân hoặc webhook; tối thiểu là DAG fail hiện đỏ trên UI và Argo CD báo Degraded.

## 6.4. Runbook rút gọn

| **Tình huống** | **Làm gì** |
| --- | --- |
| Dựng lần đầu / làm lại từ đầu | Trigger tna_init với force_reinit=true khi bronze đã có dữ liệu; DAG tự TRUNCATE bronze, land trọn 22 bảng, bronze op S, dbt --full-refresh, serve nạp lần đầu. |
| Daily đêm qua fail ở land | Xem audit.snapshot_log bảng nào thiếu; clear task đó với cùng snapshot_id; Asset phát lại; DAG phía sau tự chạy. Nếu quá 22:30 thì AssetOrTimeSchedule đã chạy dự phòng trên snapshot cũ; chạy lại là an toàn vì idempotent. |
| Diff sinh quá nhiều U bất thường | Kiểm cột hash có lẫn ModifiedDate/CreatedBy không; kiểm NULL chuẩn hoá; nếu do nguồn thật sự đổi (sync mirror lại) thì đúng. |
| Guard hồi quy chặn publish | Đọc audit.quarantine; nếu hồi quy là do luật mới đúng hơn thì chạy tna_publish với allow_regression=true; nếu không, sửa model rồi chạy lại dbt. |
| Cần huỷ một snapshot | EXEC audit.rollback_snapshot @snapshot_id; chạy lại dbt cho snapshot trước; serve không cần chạm nếu publish chưa chạy. |
| Backfill một tháng chạy lại | Clear DagRun của tháng đó; model delete+insert theo delivery_month nên không trùng. |
| Worker không scale | kubectl -n loomline get scaledobject; kiểm trigger query chạy được trên Postgres; kiểm resource quota còn chỗ. |
| Image mới không lên | argocd app get; xem OutOfSync vì values chưa đổi hay ImagePullBackOff vì thiếu imagePullSecret. |


---
← [[Ky-thuat-5-CICD]] · [[Ky-thuat-7-Bao-mat]] →
