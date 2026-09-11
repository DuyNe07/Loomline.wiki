> Nguồn: `Loomline_Tai_lieu_ky_thuat.docx` v1.0 (10/09/2026) · định danh khách/OC/IP đã được mask · xem [[Home]]

# 4. Thành phần dịch vụ dữ liệu

## 4.1. Kho LoomlineDW

| **Schema** | **Nội dung** | **Vòng đời** | **Ai ghi** |
| --- | --- | --- | --- |
| land | 22 bảng cùng cột với nguồn + _snapshot_id, _landed_at | Ghi đè mỗi run | DAG tna_land_* |
| bronze | 22 bảng SCD2 + cột kỹ thuật tiền tố _ | Giữ mãi, partition theo tháng _valid_from | Task diff của DAG tna_land_* |
| silver | stg_* (view/table), hist_* (Type 4), snp_* (dbt snapshot), oc_scope | Rebuild hoặc incremental mỗi run | dbt qua Cosmos |
| gold | dim_order, dim_article, dim_factory, dim_step, dim_date, fct_step_status, fct_step_status_daily, fct_step_detail, config | Incremental; daily append | dbt qua Cosmos |
| audit | snapshot_log, snapshot_scope, run_registry, frozen_oc, quarantine, parity_diff, dq_results | Append; giữ 90 ngày | Mọi DAG |
| serve | TnaOrder, TnaOrderStep, TnaOrderStepDetail (DDL sao chép TCTNA) | MERGE mỗi daily | DAG tna_publish |
| load | Bản ×20 của FPPOOutput, ProductionOutput cho chương scale | Tạo một lần ở tuần 4 | Script sinh tải |

## 4.2. Landing

Một task mỗi bảng: TRUNCATE TABLE land.x; INSERT INTO land.x SELECT … FROM [SRC].[TCxxx].dbo.x WHERE <scope>; thứ tự nhóm R → O → P → T để bảng cha đi trước bảng con.

Scope là câu SQL trả về danh sách OC (hàm scope_sql(run_mode, delivery_month)); init không có scope, daily theo cửa sổ giao hàng −90 tới +180 ngày, backfill theo tháng giao. Scope được ghi vào audit.snapshot_scope cùng snapshot_id.

Bảng lớn (ProductionOutput, StripFactoryDetail, ArticleFlexFields) land theo lô Id 500 K bằng dynamic task mapping ở chương scale; tuần 1 land thẳng.

Mỗi bảng ghi một dòng audit.snapshot_log (snapshot_id, table, rows_landed, started_at, finished_at, scope_is_full).

## 4.3. Bronze: diff hash thành SCD Type 2

| **Bước** | **Việc làm** | **SQL chính** |
| --- | --- | --- |
| 1 | Tính hash nghiệp vụ trên land, bỏ CreatedDate, ModifiedDate, CreatedBy, ModifiedBy; NULL chuẩn hoá thành chuỗi cố định | HASHBYTES('SHA2_256', CONCAT_WS('│', ISNULL(CAST(c1 AS nvarchar(max)),'∅'), …)) |
| 2 | Khử trùng khoá tự nhiên trong land (WFXSalesOrder có 130 dòng trùng Delivery_OC_No) | ROW_NUMBER() OVER (PARTITION BY khoá ORDER BY ModifiedDate DESC, Id DESC) = 1 |
| 3 | So với bronze current bằng FULL JOIN theo khoá | phân loại: khoá mới → I; hash khác → U; vắng ở land trong scope → D; bằng → bỏ qua |
| 4 | Đóng phiên bản cũ của khoá có U hoặc D | UPDATE bronze SET _valid_to = @ts, _is_current = 0 WHERE _is_current = 1 AND khoá IN (…) |
| 5 | Chèn phiên bản mới I/U; chèn dòng D không cột nguồn | INSERT … SELECT … , _op, @ts, NULL, 1, @snapshot_id |
| 6 | Ghi audit và kiểm 4 ràng buộc SCD | một current mỗi khoá; không chồng khoảng; valid_from < valid_to; dòng D không có current sau nó |

| **Cột kỹ thuật** | **Kiểu** | **Nghĩa** |
| --- | --- | --- |
| _hash | binary(32) | SHA2_256 của cột nghiệp vụ |
| _op | char(1) | S seed (init/backfill), I insert, U update, D delete |
| _valid_from | datetime2 | Thời điểm snapshot nhìn thấy phiên bản này |
| _valid_to | datetime2 NULL | Thời điểm bị thay thế; NULL = hiện hành |
| _is_current | bit | 1 cho phiên bản hiện hành (index filtered) |
| _snapshot_id | char(13) | Snapshot sinh ra phiên bản |
| _src_created_at, _src_modified_at | datetime2 | Bản sao CreatedDate/ModifiedDate của nguồn để gold ước ngày khi cần |

**Lưu ý: **Diff biết scope: chỉ những dòng bronze current có OC nằm trong audit.snapshot_scope của snapshot này mới có thể bị đánh D. Dòng ngoài scope giữ nguyên. Đây là chỗ snapshot theo cửa sổ khác snapshot trọn về đúng sai, không chỉ về tốc độ.

Procedure audit.rollback_snapshot @snapshot_id xoá mọi phiên bản của snapshot đó và mở lại phiên bản bị nó đóng (_valid_to = NULL, _is_current = 1). Bài tự kiểm tuần 1: bản sao 1.000 dòng, sửa 1, xoá 1, thêm 1, chạy diff hai lần; kỳ vọng đúng 1 U, 1 D, 1 I rồi 0 thay đổi.

## 4.4. dbt project loomline

| **Thành phần** | **Cấu hình** | **Ghi chú** |
| --- | --- | --- |
| Adapter | dbt-core 1.9.x + dbt-sqlserver 1.9.x, ODBC Driver 18 | Chạy trong image Airflow; dev chạy trong WSL2 |
| Profile | target dev → schema dev_duy; target lab → schema chính; mọi giá trị qua env_var() | Tách môi trường không cần DB riêng |
| sources | bronze.* 22 bảng; freshness theo _valid_from | Test freshness chạy cuối land |
| staging | view stg_*, WHERE _is_current = 1 AND _op <> 'D', đổi tên snake_case, ép kiểu | Type 1 |
| silver models | stg_sales_order (Type 3 tính lại), stg_fppo_line (Type 3), hist_output_ticket_status (Type 4), stg_bom_routing, oc_scope | Chín bẫy xử lý ở đây |
| snapshots | snp_sales_order strategy check trên delivery_date, order_qty, status | Type 2 bằng công cụ dbt |
| seeds | tna_master_step.csv (23 bước), tna_master_unit.csv, config.csv, dim_date.csv | Type 0 |
| gold | dim_* table; fct_step_status incremental delete+insert theo (oc_no, step_code); fct_step_status_daily append; fct_step_detail delete+insert theo (oc_no, step_code, source) | tags daily, backfill, knitting, sewing, dyeing |
| tests | unique, not_null, relationships, accepted_values; singular: no_overlapping_versions, no_wip_article; unit_tests với fixture CSV từ ca thật | Chạy trong CI và trong DAG |
| docs | dbt docs generate → artifact CI; exposures cho serve |  |
| Cosmos | DbtTaskGroup(project_config, profile_config, render_config(select=tag:daily), operator_args={'vars': …}) | Mỗi node dbt thành một task Airflow |

Ba lệnh dbt cho ba luồng; Cosmos truyền cùng vars từ params của DAG

```bash
dbt build --full-refresh --vars '{"run_mode": "init", "snapshot_id": "0"}'
dbt build --select tag:daily --vars '{"run_mode": "daily", "snapshot_id": "20260921T2200"}'
dbt build --select tag:backfill --vars '{"run_mode": "backfill", "delivery_month": "2025-03"}'
```

## 4.5. Điều phối Airflow

| **DAG** | **Kích hoạt** | **Task chính** | **Phát Asset** | **Ghi run_registry** |
| --- | --- | --- | --- | --- |
| tna_land_ref | 22:00 daily; init/backfill qua trigger | land 6 bảng nhóm R → diff → log | bronze.ref {snapshot_id} | có |
| tna_land_orders | 22:00 daily | land WFXSalesOrder, ColorSize → diff | bronze.orders | có |
| tna_land_plan | 22:00 daily, scope | land 6 bảng nhóm P → diff | bronze.plan | có |
| tna_land_txn | 22:00 daily, scope; tuỳ chọn */15 | land 8 bảng nhóm T → diff | bronze.txn | có |
| tna_orders | Asset bronze.ref & bronze.orders | wait_registry → dbt silver orders → gold dim_order, dim_article, dim_factory | gold.orders | có |
| tna_steps_knitting | gold.orders & bronze.plan & bronze.txn | wait_registry → dbt tag:knitting (step 2; step 3 phase 2) | gold.knitting | có |
| tna_steps_sewing | gold.orders & bronze.plan & bronze.txn | dbt tag:sewing (step 15–20) | gold.sewing | có |
| tna_steps_dyeing (tuần 4) | gold.orders & bronze.plan & bronze.txn | dbt tag:dyeing (step 7–10, BOM routing) | gold.dyeing | có |
| tna_publish | any-of gold.knitting, gold.sewing, gold.dyeing | dbt test → selvedge guard → MERGE serve theo lô 25 OC → parity | serve.published | có |
| tna_init | Trigger tay, params run_mode=init, force_reinit | land 22 bảng không scope → bronze op S → dbt --full-refresh → serve nạp lần đầu | — | có |
| tna_backfill | @monthly, start 2025-01-01, catchup=True | land P+T theo tháng → bronze op S + frozen_oc → dbt tag:backfill | — | có |

**Asset kèm extra:** task cuối của DAG land ghi outlet_events[Asset(...)].extra = {'snapshot_id': ...}; DAG phía sau đọc triggering_asset_events để biết snapshot mình phải xử lý.

**wait_registry:** SqlSensor deferrable poll 60 giây, điều kiện EXISTS (SELECT 1 FROM audit.run_registry WHERE dag_id = 'tna_land_ref' AND snapshot_id = @s AND status = 'done') và đủ số bảng trong audit.snapshot_log; hết 45 phút thì fail.

**Dự phòng lịch:** AssetOrTimeSchedule 22:30 cho DAG xưởng, phòng khi Asset không phát vì land lỗi; run dự phòng dùng snapshot mới nhất còn nguyên vẹn.

**Retry và timeout:** land retries 2, execution_timeout 15 phút; dbt retries 1; publish retries 0 (transaction đã rollback thì chạy lại bằng tay).

**Pool:** publish giới hạn 2 lô cùng lúc; land giới hạn 6 bảng song song để không đè instance của team.

## 4.6. Selvedge và publish

| **Kiểm tra** | **Điều kiện fail** | **Xử lý** |
| --- | --- | --- |
| dbt tests | unique/not_null/relationships đỏ | Task fail, publish không chạy |
| Guard hồi quy | Step đang Completed trong serve mà gold ra NotStarted/InProgress; CompletedQty giảm > 20% | Ghi audit.quarantine, task fail; run với allow_regression=true mới ghi và lưu diff |
| Đối chiếu lát cắt | So fct_step_status_daily hôm qua với hôm nay: số OC Completed giảm > 5% một xưởng | Cảnh báo, không chặn |
| Freshness | MAX(_valid_from) của bronze quá 26 giờ | Cảnh báo |
| Parity | Với OC có trong TCTNA: lệch ActualStart/Completed (ngày), ProgressStatus, RequiredQty/CompletedQty ±0,5%, từng dòng detail theo khoá | Ghi audit.parity_diff, báo cáo theo step; không chặn |

Publish chạy trong một transaction cho mỗi lô 25 OC: xoá detail của các (step, source) được rebuild → insert detail từ gold.fct_step_detail → MERGE serve.TnaOrderStep → commit. Cột TargetDate, PlannedCompletionDate, IsTracked không bao giờ nằm trong SET. Audit field tự đặt: CreatedBy = 'loomline', ModifiedDate = SYSDATETIME().

## 4.7. Bảng audit

| **Bảng** | **Khoá** | **Cột chính** | **Dùng cho** |
| --- | --- | --- | --- |
| snapshot_log | (snapshot_id, table_name) | rows_landed, rows_i, rows_u, rows_d, started_at, finished_at, scope_is_full | Điều kiện wait_registry; số đo scale |
| snapshot_scope | (snapshot_id, oc_no) | — | Diff biết scope |
| run_registry | (dag_id, snapshot_id) | status queued/running/done/failed, run_id, finished_at | Cờ job |
| frozen_oc | oc_no | frozen_by_month, frozen_at | Loại OC đã backfill khỏi daily |
| quarantine | (run_id, oc_no, step_code) | reason, old_status, new_status, old_qty, new_qty | Guard hồi quy |
| parity_diff | (run_id, oc_no, step_code, field) | serve_value, tctna_value, note | Báo cáo parity |
| dq_results | (run_id, test_name) | status, failures | Lịch sử test |


---
← [[Ky-thuat-3-Ha-tang]] · [[Ky-thuat-5-CICD]] →
