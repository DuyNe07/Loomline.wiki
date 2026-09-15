> Nguồn: `Loomline_Tai_lieu_ky_thuat.docx` v1.0 (10/09/2026) · định danh khách/OC/IP đã được mask · xem [[Home]]

# 1. Tổng quan

## 1.1. Mục tiêu và phạm vi

Loomline là một pipeline dữ liệu tự xây để luyện kỹ năng Data Engineering trên dữ liệu thật của nhà máy dệt may. Nó thay luồng đồng bộ TnA hiện đang viết trong .NET (Quartz, RabbitMQ, 18 builder C#) bằng một kiến trúc ELT tiêu chuẩn: snapshot toàn bộ bảng nguồn mỗi lần chạy, nhận diện thay đổi bằng diff hash rồi lưu lịch sử SCD, mô hình hoá bằng dbt-core trên T-SQL, điều phối bằng Apache Airflow, chạy trên Kubernetes local và triển khai bằng GitHub CI/CD.

**Đầu vào:** bản mirror prod của 5 cơ sở dữ liệu nghiệp vụ (TCMaster, TCPlanning, TCProduction, TCBarcode, TCIED) nằm trên chính máy này, chỉ đọc.

**Đầu ra:** kho LoomlineDW với các tầng land, bronze, silver, gold, audit và schema serve sao chép DDL ba bảng TnA (TnaOrder, TnaOrderStep, TnaOrderStepDetail) để đo parity với hệ thống thật.

**Nghiệp vụ cover trong 4 tuần:** họ step dùng phiếu sản lượng (Đan step 2, May step 15 tới 20) chạy end-to-end; Nhuộm step 7 tới 10 là phần thưởng tuần 4; các step cần WFXGateway (3, 4, 5-start, 11, 12, 14) thuộc phase 2.

**Không nằm trong phạm vi:** ghi vào bất kỳ DB nào của công ty, thay thế hệ thống đang chạy, rollup và target, realtime qua RabbitMQ, BI.

## 1.2. Ranh giới an toàn

Lab **chỉ đọc** DB công ty qua login read-only loomline_ro; mọi thứ ghi ra đều nằm trong LoomlineDW chạy trong cụm k8s local.

Không có credential nào trong Git. Secret tạo tay trong Kubernetes, đưa vào Airflow và dbt qua biến môi trường.

Repo GitHub private. Nếu công khai để làm portfolio thì phải mask tên khách hàng, số OC và số lượng trước khi đưa dữ liệu mẫu vào fixture.

Không đụng LNK_PROD (linked server tới prod ERP). Độ tươi của dữ liệu phụ thuộc lịch chạy script sync của team; ghi rõ trong README.

> ℹ️ **Cập nhật 11/09/2026:** chủ repo chốt giữ repo **public** (kể cả wiki). Mọi chỗ ghi "repo private" trong mục này được thay bằng quyết định đó; phần còn hiệu lực: không secret trong Git, fixture mask, không commit dữ liệu nguồn. Xem [[Diem-lech-tai-lieu]] mục 8.

## 1.3. Thuật ngữ

| **Thuật ngữ** | **Nghĩa trong Loomline** |
| --- | --- |
| land | Tầng đổ nguyên bản: bản sao trọn (hoặc theo scope) của bảng nguồn tại một thời điểm, TRUNCATE + INSERT mỗi run. |
| bronze | Sổ cái lịch sử: mỗi khoá tự nhiên có nhiều phiên bản (SCD Type 2), mỗi phiên bản mang _op I/U/D/S, _valid_from, _valid_to, _is_current, _hash, _snapshot_id. |
| silver | Tầng làm sạch và chuẩn hoá do dbt dựng: đổi tên snake_case, ép kiểu, xử lý chín bẫy dữ liệu, chọn SCD theo thuộc tính (Type 1, 3, 4, 2). |
| gold | Mô hình sao: dim_* và fct_* theo luật từng step; fct_step_status là accumulating snapshot, fct_step_status_daily là periodic snapshot. |
| serve | Schema đích y hệt DDL TCTNA để đo parity; MERGE từ gold sau khi qua guard. |
| audit | Sổ vận hành: snapshot_log, snapshot_scope, run_registry, frozen_oc, quarantine, parity_diff, dq_results. |
| snapshot_id | Mã một lần chụp nguồn, dạng yyyyMMddTHHmm; xuyên suốt land → bronze → silver → gold → audit. |
| run_mode | Tham số của mọi DAG: init (một lần), daily (22:00), backfill (theo tháng giao hàng). |
| Asset | Cờ dataset của Airflow 3: DAG phía sau chạy khi Asset nó cần được phát; extra mang snapshot_id. |
| run_registry | Bảng audit ghi (dag_id, snapshot_id, status); sensor wait_registry chờ đúng snapshot_id, không chờ 'đã từng xong'. |
| selvedge | Tên của cổng chất lượng: DQ test + guard hồi quy chạy trước khi MERGE vào serve. |
| scope | Tập OC được xử lý trong một run; init không scope, daily theo cửa sổ giao hàng, backfill theo tháng giao. |

## 1.4. Số liệu nền (đo trên mirror <lab-host>, 04 và 09/09/2026)

| **Chỉ số** | **Giá trị** | **Ý nghĩa cho thiết kế** |
| --- | --- | --- |
| Bảng nguồn cần cho TnA | 22 bảng, ≈3,68 triệu dòng | Snapshot trọn mỗi đêm là rẻ; không cần PySpark. |
| OC đang theo dõi trong TCTNA | 766 OC · 17.618 step · 32.960 detail | Tập parity cho tuần 2 và 3. |
| Round sync .NET hiện tại | ≈52 giây cho ≤25 OC; campaign 766 OC ≈24 phút | Mốc so sánh cho daily end-to-end (< 20 phút). |
| Cách nguồn ghi | Update tại chỗ là chủ đạo; xoá cứng phổ biến; ModifiedDate không tin tuyệt đối; không CDC/rowversion | Bắt buộc snapshot + diff hash theo khoá tự nhiên. |
| Máy | i9-14900KF 24 lõi, 128 GB RAM, ~290 GB trống, Windows 11 + WSL2 Ubuntu (Docker Engine + kind — [[Runtime-k8s-tren-WSL2]]) | Đủ cho cụm một node kèm mssql, Airflow, KEDA và tải ×20. |


---
[[Ky-thuat-2-Kien-truc]] →
