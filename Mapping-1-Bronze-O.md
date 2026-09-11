> Nguồn: `Loomline_Mapping_1_Bronze.xlsx` (cập nhật 10/09/2026) · cột công thức đếm/ghép tên của file Excel được bỏ · định danh đã mask · xem [[Home]]

# Bronze · nhóm O (đơn hàng)

← [[Mapping-1-Bronze]]

## bronze.wfx_sales_order
*Nguồn TCMaster.dbo.WFXSalesOrder · nhóm O · 29.786 dòng*

| Thuộc tính | Giá trị |
|---|---|
| Tầng | bronze |
| Linked server | SRC |
| Database | LoomlineDW |
| DB nguồn | TCMaster |
| Schema | bronze |
| Schema nguồn | dbo |
| Bảng | wfx_sales_order |
| Bảng nguồn | WFXSalesOrder |
| Schema land | land |
| Materialization | table, partition RANGE theo tháng _valid_from; filtered index (khoá) WHERE _is_current = 1 |
| Grain | 1 dòng / (khoá tự nhiên, phiên bản) |
| Nhóm | O đơn hàng |
| Kiểu SCD | Type 2 + op D (xoá logic) |
| Số dòng 09/09/2026 | 29786 |
| Khoá tự nhiên | Delivery_OC_No |
| Cách nguồn ghi | Upsert 39 thuộc tính, ghi đè; 130 dòng trùng do sync chồng |
| Cột OC cho scope | Delivery_OC_No |
| Phát hiện xoá | Op D khi khoá biến mất trong scope |
| Ba luồng | Init: land trọn, op S · Daily: land trọn + diff · Backfill: không land lại |
| Ghi chú | Dedupe theo ModifiedDate DESC, Id DESC trước khi diff |
| Tuần làm | Tuần 1 |

**Cột (52)**

| STT | Cột nguồn | Kiểu nguồn | Null | Cột bronze | Kiểu bronze | Vai trò | Ghi chú |
|---|---|---|---|---|---|---|---|
| 1 | Id | int | NOT NULL | id | int | surrogate | Id nguồn có thể đổi khi phát hành lại; không so sánh |
| 2 | OC_Company | nvarchar(500) | NULL | oc_company | nvarchar(500) | hash |  |
| 3 | OC_Division | nvarchar(500) | NULL | oc_division | nvarchar(500) | hash |  |
| 4 | Delivery_OC_No | nvarchar(500) | NULL | delivery_oc_no | nvarchar(500) | key |  |
| 5 | Main_OC_No | nvarchar(500) | NULL | main_oc_no | nvarchar(500) | hash |  |
| 6 | Customer_Account | nvarchar(500) | NULL | customer_account | nvarchar(500) | hash |  |
| 7 | Customer_Name | nvarchar(500) | NULL | customer_name | nvarchar(500) | hash |  |
| 8 | Product_Type | nvarchar(500) | NULL | product_type | nvarchar(500) | hash |  |
| 9 | Style_Code | nvarchar(500) | NULL | style_code | nvarchar(500) | hash |  |
| 10 | Style_Name | nvarchar(500) | NULL | style_name | nvarchar(500) | hash |  |
| 11 | Season | nvarchar(500) | NULL | season | nvarchar(500) | hash |  |
| 12 | Initial_PONO | nvarchar(500) | NULL | initial_pono | nvarchar(500) | hash |  |
| 13 | Latest_PO | nvarchar(500) | NULL | latest_po | nvarchar(500) | hash |  |
| 14 | Initial_DPONO | nvarchar(500) | NULL | initial_dpono | nvarchar(500) | hash |  |
| 15 | Latest_DPONO | nvarchar(500) | NULL | latest_dpono | nvarchar(500) | hash |  |
| 16 | Buyer_Delivery_Date | datetime2 | NULL | buyer_delivery_date | datetime2 | hash |  |
| 17 | Destination | nvarchar(500) | NULL | destination | nvarchar(500) | hash |  |
| 18 | Order_Qty | decimal | NULL | order_qty | decimal | hash |  |
| 19 | Fob_Pcs | nvarchar(500) | NULL | fob_pcs | nvarchar(500) | hash |  |
| 20 | Packing_Kit_ID | nvarchar(500) | NULL | packing_kit_id | nvarchar(500) | hash |  |
| 21 | Packing_Kit_Name | nvarchar(500) | NULL | packing_kit_name | nvarchar(500) | hash |  |
| 22 | Packing_Kit_Name_DC | nvarchar(500) | NULL | packing_kit_name_dc | nvarchar(500) | hash |  |
| 23 | Sam_Techpack | decimal | NULL | sam_techpack | decimal | hash |  |
| 24 | Sam_Pcs_Costing | nvarchar(500) | NULL | sam_pcs_costing | nvarchar(500) | hash |  |
| 25 | Number_of_PCs_In_Pack | decimal | NULL | number_of_pcs_in_pack | decimal | hash |  |
| 26 | Packing_Kit_Ratio | decimal | NULL | packing_kit_ratio | decimal | hash |  |
| 27 | Packing_Kit_Color_Ratio | decimal | NULL | packing_kit_color_ratio | decimal | hash |  |
| 28 | Status | nvarchar(500) | NULL | status | nvarchar(500) | hash |  |
| 29 | Buyer_Style_Reference | nvarchar(500) | NULL | buyer_style_reference | nvarchar(500) | hash |  |
| 30 | Sketch | nvarchar(500) | NULL | sketch | nvarchar(500) | hash |  |
| 31 | Sam_PK_Costing | nvarchar(500) | NULL | sam_pk_costing | nvarchar(500) | hash |  |
| 32 | Fob_TechPack | decimal | NULL | fob_techpack | decimal | hash |  |
| 33 | Fob_Pack | nvarchar(500) | NULL | fob_pack | nvarchar(500) | hash |  |
| 34 | Va_Pack | nvarchar(500) | NULL | va_pack | nvarchar(500) | hash |  |
| 35 | Va_Pcs | nvarchar(500) | NULL | va_pcs | nvarchar(500) | hash |  |
| 36 | RevisionCode | nvarchar(500) | NULL | revision_code | nvarchar(500) | hash |  |
| 37 | RevisionDate | datetime2 | NULL | revision_date | datetime2 | hash |  |
| 38 | IsActive | bit | NOT NULL | is_active | bit | hash |  |
| 39 | CreatedDate | datetime | NULL | created_date | datetime | audit | → _src_created_at / _src_modified_at |
| 40 | ModifiedDate | datetime | NULL | modified_date | datetime | audit | → _src_created_at / _src_modified_at |
| 41 | CreatedUserId | uniqueidentifier | NULL | created_user_id | uniqueidentifier | audit |  |
| 42 | ModifiedUserId | uniqueidentifier | NULL | modified_user_id | uniqueidentifier | audit |  |
| 43 | Buyer_Style_Reference_OC | nvarchar(500) | NULL | buyer_style_reference_oc | nvarchar(500) | hash |  |
| 44 | Merchandiser | nvarchar(max) | NULL | merchandiser | nvarchar(max) | hash |  |
| 1001 |  |  | NOT NULL | _hash | binary(32) | tech | HASHBYTES('SHA2_256', CONCAT_WS('\|', <cột hash>)). so sánh phiên bản |
| 1002 |  |  | NOT NULL | _op | char(1) | tech | S init · I thêm · U đổi · D biến mất |
| 1003 |  |  | NOT NULL | _valid_from | datetime2(0) | tech | thời điểm snapshot (audit.snapshot_log.started_at). partition RANGE theo tháng |
| 1004 |  |  | NULL | _valid_to | datetime2(0) | tech | NULL khi hiện hành; = _valid_from của phiên bản sau |
| 1005 |  |  | NOT NULL | _is_current | bit | tech | 1 phiên bản hiện hành (kể cả op D cho tới khi xuất hiện lại). filtered index |
| 1006 |  |  | NOT NULL | _snapshot_id | char(13) | tech | yyyyMMddHHmm + mode (D/I/B). khoá lineage |
| 1007 |  |  | NULL | _src_created_at | datetime2(0) | tech | CreatedDate của nguồn. loại khỏi hash |
| 1008 |  |  | NULL | _src_modified_at | datetime2(0) | tech | ModifiedDate của nguồn. loại khỏi hash |

## bronze.wfx_sales_order_color_size
*Nguồn TCMaster.dbo.WFXSalesOrderColorSize · nhóm O · 143.867 dòng*

| Thuộc tính | Giá trị |
|---|---|
| Tầng | bronze |
| Linked server | SRC |
| Database | LoomlineDW |
| DB nguồn | TCMaster |
| Schema | bronze |
| Schema nguồn | dbo |
| Bảng | wfx_sales_order_color_size |
| Bảng nguồn | WFXSalesOrderColorSize |
| Schema land | land |
| Materialization | table, partition RANGE theo tháng _valid_from; filtered index (khoá) WHERE _is_current = 1 |
| Grain | 1 dòng / (khoá tự nhiên, phiên bản) |
| Nhóm | O đơn hàng |
| Kiểu SCD | Type 2 + op D (xoá logic) |
| Số dòng 09/09/2026 | 143867 |
| Khoá tự nhiên | Id |
| Cách nguồn ghi | Thay theo cha |
| Cột OC cho scope | (qua WFXSalesOrderId) |
| Phát hiện xoá | Op D khi khoá biến mất trong scope |
| Ba luồng | Init: land trọn, op S · Daily: land trọn + diff · Backfill: không land lại |
| Tuần làm | Tuần 1 |

**Cột (21)**

| STT | Cột nguồn | Kiểu nguồn | Null | Cột bronze | Kiểu bronze | Vai trò | Ghi chú |
|---|---|---|---|---|---|---|---|
| 1 | Id | int | NOT NULL | id | int | key | Id làm khoá vì bảng không xoá-ghi-lại theo khoá nghiệp vụ |
| 2 | ColorID | nvarchar(100) | NULL | color_id | nvarchar(100) | hash |  |
| 3 | Color_Name | nvarchar(100) | NULL | color_name | nvarchar(100) | hash |  |
| 4 | SizeID | nvarchar(100) | NULL | size_id | nvarchar(100) | hash |  |
| 5 | Size_Name | nvarchar(100) | NULL | size_name | nvarchar(100) | hash |  |
| 6 | SkuQty | decimal | NULL | sku_qty | decimal | hash |  |
| 7 | KitRatio | decimal | NULL | kit_ratio | decimal | hash |  |
| 8 | WFXSalesOrderId | int | NOT NULL | wfx_sales_order_id | int | hash |  |
| 9 | IsActive | bit | NOT NULL | is_active | bit | hash |  |
| 10 | CreatedDate | datetime | NULL | created_date | datetime | audit | → _src_created_at / _src_modified_at |
| 11 | ModifiedDate | datetime | NULL | modified_date | datetime | audit | → _src_created_at / _src_modified_at |
| 12 | CreatedUserId | uniqueidentifier | NULL | created_user_id | uniqueidentifier | audit |  |
| 13 | ModifiedUserId | uniqueidentifier | NULL | modified_user_id | uniqueidentifier | audit |  |
| 1001 |  |  | NOT NULL | _hash | binary(32) | tech | HASHBYTES('SHA2_256', CONCAT_WS('\|', <cột hash>)). so sánh phiên bản |
| 1002 |  |  | NOT NULL | _op | char(1) | tech | S init · I thêm · U đổi · D biến mất |
| 1003 |  |  | NOT NULL | _valid_from | datetime2(0) | tech | thời điểm snapshot (audit.snapshot_log.started_at). partition RANGE theo tháng |
| 1004 |  |  | NULL | _valid_to | datetime2(0) | tech | NULL khi hiện hành; = _valid_from của phiên bản sau |
| 1005 |  |  | NOT NULL | _is_current | bit | tech | 1 phiên bản hiện hành (kể cả op D cho tới khi xuất hiện lại). filtered index |
| 1006 |  |  | NOT NULL | _snapshot_id | char(13) | tech | yyyyMMddHHmm + mode (D/I/B). khoá lineage |
| 1007 |  |  | NULL | _src_created_at | datetime2(0) | tech | CreatedDate của nguồn. loại khỏi hash |
| 1008 |  |  | NULL | _src_modified_at | datetime2(0) | tech | ModifiedDate của nguồn. loại khỏi hash |
