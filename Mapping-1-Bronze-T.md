> Nguồn: `Loomline_Mapping_1_Bronze.xlsx` (cập nhật 10/09/2026) · cột công thức đếm/ghép tên của file Excel được bỏ · định danh đã mask · xem [[Home]]

# Bronze · nhóm T (giao dịch)

← [[Mapping-1-Bronze]]

## bronze.fppo_output
*Nguồn TCProduction.dbo.FPPOOutput · nhóm T · 431.701 dòng*

| Thuộc tính | Giá trị |
|---|---|
| Tầng | bronze |
| Linked server | SRC |
| Database | LoomlineDW |
| DB nguồn | TCProduction |
| Schema | bronze |
| Schema nguồn | dbo |
| Bảng | fppo_output |
| Bảng nguồn | FPPOOutput |
| Schema land | land |
| Materialization | table, partition RANGE theo tháng _valid_from; filtered index (khoá) WHERE _is_current = 1 |
| Grain | 1 dòng / (khoá tự nhiên, phiên bản) |
| Nhóm | T giao dịch |
| Kiểu SCD | Type 2 + op D (xoá logic) |
| Số dòng 09/09/2026 | 431701 |
| Khoá tự nhiên | WFXFPPONum, OperationId, ColorCode |
| Cách nguồn ghi | Phát hành lại = xoá dòng cũ, ghi dòng mới |
| Cột OC cho scope | OCNo |
| Phát hiện xoá | Op D khi khoá biến mất trong scope |
| Ba luồng | Init: land trọn, op S · Daily: land theo scope OC (−90/+180 ngày giao) · Backfill: theo scope OC của tháng giao |
| Ghi chú | Khoá phủ 424.071/424.319 dòng; dòng trùng lấy MAX PlannedQty |
| Tuần làm | Tuần 1 |

**Cột (62)**

| STT | Cột nguồn | Kiểu nguồn | Null | Cột bronze | Kiểu bronze | Vai trò | Ghi chú |
|---|---|---|---|---|---|---|---|
| 1 | Id | int | NOT NULL | id | int | surrogate | Id nguồn có thể đổi khi phát hành lại; không so sánh |
| 2 | WFXArticleId | decimal | NULL | wfx_article_id | decimal | hash |  |
| 3 | ArticleCode | nvarchar(100) | NULL | article_code | nvarchar(100) | hash |  |
| 4 | ArticleName | nvarchar(500) | NULL | article_name | nvarchar(500) | hash |  |
| 5 | PORId | int | NULL | por_id | int | hash |  |
| 6 | ProcessId | decimal | NULL | process_id | decimal | hash |  |
| 7 | LineId | int | NULL | line_id | int | hash |  |
| 8 | MachineId | int | NULL | machine_id | int | hash |  |
| 9 | OCNo | nvarchar(500) | NULL | oc_no | nvarchar(500) | hash |  |
| 10 | WFXFPPONum | nvarchar(100) | NULL | wfx_fppo_num | nvarchar(100) | key |  |
| 11 | PORNo | nvarchar(100) | NULL | por_no | nvarchar(100) | hash |  |
| 12 | ProcessCode | nvarchar(100) | NULL | process_code | nvarchar(100) | hash |  |
| 13 | OperationName | nvarchar(500) | NULL | operation_name | nvarchar(500) | hash |  |
| 14 | UOM | nvarchar(100) | NULL | uom | nvarchar(100) | hash |  |
| 16 | Start | datetime | NULL | start | datetime | hash |  |
| 17 | End | datetime | NULL | end | datetime | hash |  |
| 18 | IsActive | bit | NOT NULL | is_active | bit | hash |  |
| 19 | CreatedDate | datetime | NULL | created_date | datetime | audit | → _src_created_at / _src_modified_at |
| 20 | ModifiedDate | datetime | NULL | modified_date | datetime | audit | → _src_created_at / _src_modified_at |
| 21 | CreatedUserId | uniqueidentifier | NULL | created_user_id | uniqueidentifier | audit |  |
| 22 | ModifiedUserId | uniqueidentifier | NULL | modified_user_id | uniqueidentifier | audit |  |
| 26 | OperationCode | nvarchar(100) | NULL | operation_code | nvarchar(100) | hash |  |
| 27 | OperationId | int | NULL | operation_id | int | key |  |
| 28 | ProcessName | nvarchar(500) | NULL | process_name | nvarchar(500) | hash |  |
| 29 | BatchNo | nvarchar(500) | NULL | batch_no | nvarchar(500) | hash |  |
| 30 | JobOrderNo | nvarchar(100) | NULL | job_order_no | nvarchar(100) | hash |  |
| 33 | Buyer | nvarchar(200) | NULL | buyer | nvarchar(200) | hash |  |
| 34 | LineName | nvarchar(200) | NULL | line_name | nvarchar(200) | hash |  |
| 35 | MachineName | nvarchar(200) | NULL | machine_name | nvarchar(200) | hash |  |
| 36 | IsFromWFX | bit | NOT NULL | is_from_wfx | bit | hash |  |
| 37 | BOMId | int | NULL | bom_id | int | hash |  |
| 38 | WFXFPONum | nvarchar(100) | NULL | wfx_fpo_num | nvarchar(100) | hash |  |
| 39 | WipReceivingSite | nvarchar(250) | NULL | wip_receiving_site | nvarchar(250) | hash |  |
| 40 | IsFinalOperation | bit | NOT NULL | is_final_operation | bit | hash |  |
| 43 | PlannedQty | decimal | NOT NULL | planned_qty | decimal | hash |  |
| 44 | Color | nvarchar(100) | NULL | color | nvarchar(100) | hash |  |
| 45 | StripScheduleId | int | NOT NULL | strip_schedule_id | int | hash |  |
| 46 | IsBarcodeOutput | bit | NOT NULL | is_barcode_output | bit | hash |  |
| 47 | ProductGroup | nvarchar(200) | NULL | product_group | nvarchar(200) | hash |  |
| 48 | IsWip | bit | NOT NULL | is_wip | bit | hash |  |
| 49 | ColorCode | nvarchar(100) | NULL | color_code | nvarchar(100) | key |  |
| 50 | DyeingLot | nvarchar(250) | NULL | dyeing_lot | nvarchar(250) | hash |  |
| 51 | SortIndex | int | NULL | sort_index | int | hash |  |
| 52 | MachineCode | nvarchar(200) | NULL | machine_code | nvarchar(200) | hash |  |
| 53 | SourceType | int | NOT NULL | source_type | int | hash |  |
| 54 | AuthorizePath | nvarchar(max) | NULL | authorize_path | nvarchar(max) | hash |  |
| 55 | HangerLineColor | nvarchar(200) | NULL | hanger_line_color | nvarchar(200) | hash |  |
| 56 | HangerLineId | nvarchar(200) | NULL | hanger_line_id | nvarchar(200) | hash |  |
| 57 | HangerLineStation | nvarchar(200) | NULL | hanger_line_station | nvarchar(200) | hash |  |
| 58 | SubOperation | nvarchar(200) | NULL | sub_operation | nvarchar(200) | hash |  |
| 59 | ContractNo | nvarchar(200) | NULL | contract_no | nvarchar(200) | hash |  |
| 60 | ExecutionFactoryCode | nvarchar(200) | NULL | execution_factory_code | nvarchar(200) | hash |  |
| 61 | ShadeDepth | nvarchar(250) | NULL | shade_depth | nvarchar(250) | hash |  |
| 62 | QCScreenType | tinyint | NULL | qc_screen_type | tinyint | hash |  |
| 1001 |  |  | NOT NULL | _hash | binary(32) | tech | HASHBYTES('SHA2_256', CONCAT_WS('\|', <cột hash>)). so sánh phiên bản |
| 1002 |  |  | NOT NULL | _op | char(1) | tech | S init · I thêm · U đổi · D biến mất |
| 1003 |  |  | NOT NULL | _valid_from | datetime2(0) | tech | thời điểm snapshot (audit.snapshot_log.started_at). partition RANGE theo tháng |
| 1004 |  |  | NULL | _valid_to | datetime2(0) | tech | NULL khi hiện hành; = _valid_from của phiên bản sau |
| 1005 |  |  | NOT NULL | _is_current | bit | tech | 1 phiên bản hiện hành (kể cả op D cho tới khi xuất hiện lại). filtered index |
| 1006 |  |  | NOT NULL | _snapshot_id | char(13) | tech | yyyyMMddHHmm + mode (D/I/B). khoá lineage |
| 1007 |  |  | NULL | _src_created_at | datetime2(0) | tech | CreatedDate của nguồn. loại khỏi hash |
| 1008 |  |  | NULL | _src_modified_at | datetime2(0) | tech | ModifiedDate của nguồn. loại khỏi hash |

## bronze.production_output
*Nguồn TCProduction.dbo.ProductionOutput · nhóm T · 556.304 dòng*

| Thuộc tính | Giá trị |
|---|---|
| Tầng | bronze |
| Linked server | SRC |
| Database | LoomlineDW |
| DB nguồn | TCProduction |
| Schema | bronze |
| Schema nguồn | dbo |
| Bảng | production_output |
| Bảng nguồn | ProductionOutput |
| Schema land | land |
| Materialization | table, partition RANGE theo tháng _valid_from; filtered index (khoá) WHERE _is_current = 1 |
| Grain | 1 dòng / (khoá tự nhiên, phiên bản) |
| Nhóm | T giao dịch |
| Kiểu SCD | Type 2 + op D (xoá logic) |
| Số dòng 09/09/2026 | 556304 |
| Khoá tự nhiên | Id |
| Cách nguồn ghi | Update tại chỗ Status 0→1→2, WFXExportStatus 0→1; ExecuteDelete cascade |
| Cột OC cho scope | (qua FPPOOutputId → OCNo) |
| Phát hiện xoá | Op D khi khoá biến mất trong scope |
| Ba luồng | Init: land trọn, op S · Daily: land theo scope OC (−90/+180 ngày giao) · Backfill: theo scope OC của tháng giao |
| Ghi chú | Code trùng 5,3 K (GUID rỗng), không dùng làm khoá |
| Tuần làm | Tuần 1 |

**Cột (67)**

| STT | Cột nguồn | Kiểu nguồn | Null | Cột bronze | Kiểu bronze | Vai trò | Ghi chú |
|---|---|---|---|---|---|---|---|
| 1 | Id | int | NOT NULL | id | int | key | Id làm khoá vì bảng không xoá-ghi-lại theo khoá nghiệp vụ |
| 2 | QCDefinitionId | int | NULL | qc_definition_id | int | hash |  |
| 3 | FPPOOutputId | int | NULL | fppo_output_id | int | hash |  |
| 14 | WFXExportDate | datetime | NULL | wfx_export_date | datetime | hash |  |
| 16 | InputDate | datetime | NULL | input_date | datetime | hash |  |
| 17 | Status | tinyint | NULL | status | tinyint | hash |  |
| 18 | IsActive | bit | NOT NULL | is_active | bit | hash |  |
| 19 | CreatedDate | datetime | NULL | created_date | datetime | audit | → _src_created_at / _src_modified_at |
| 20 | ModifiedDate | datetime | NULL | modified_date | datetime | audit | → _src_created_at / _src_modified_at |
| 21 | CreatedUserId | uniqueidentifier | NULL | created_user_id | uniqueidentifier | audit |  |
| 22 | ModifiedUserId | uniqueidentifier | NULL | modified_user_id | uniqueidentifier | audit |  |
| 23 | Code | nvarchar(100) | NULL | code | nvarchar(100) | hash |  |
| 25 | WFXExportStatus | tinyint | NULL | wfx_export_status | tinyint | hash |  |
| 26 | ActualWeight | decimal | NOT NULL | actual_weight | decimal | hash |  |
| 27 | AttachmentId | int | NULL | attachment_id | int | hash |  |
| 28 | ActualLength | decimal | NOT NULL | actual_length | decimal | hash |  |
| 29 | Grade | nvarchar(100) | NULL | grade | nvarchar(100) | hash |  |
| 31 | PointSquareMeter | int | NOT NULL | point_square_meter | int | hash |  |
| 32 | Remark | nvarchar(100) | NULL | remark | nvarchar(100) | hash |  |
| 33 | Result | bit | NOT NULL | result | bit | hash |  |
| 34 | StockMovementNo | nvarchar(100) | NULL | stock_movement_no | nvarchar(100) | hash |  |
| 35 | SystemResult | bit | NOT NULL | system_result | bit | hash |  |
| 36 | TotalContDefect | int | NOT NULL | total_cont_defect | int | hash |  |
| 37 | TotalDefect | int | NOT NULL | total_defect | int | hash |  |
| 38 | TotalPoint | int | NOT NULL | total_point | int | hash |  |
| 39 | UserResult | bit | NOT NULL | user_result | bit | hash |  |
| 40 | WarpDensity | int | NULL | warp_density | int | hash |  |
| 41 | WeftDensity | int | NULL | weft_density | int | hash |  |
| 42 | WeightGM2 | decimal | NULL | weight_gm2 | decimal | hash |  |
| 43 | MadeQty | decimal | NULL | made_qty | decimal | hash |  |
| 44 | Reason | nvarchar(max) | NULL | reason | nvarchar(max) | hash |  |
| 45 | QCScreenType | tinyint | NULL | qc_screen_type | tinyint | hash |  |
| 46 | MovementUOM | nvarchar(100) | NULL | movement_uom | nvarchar(100) | hash |  |
| 47 | Shift | int | NOT NULL | shift | int | hash |  |
| 48 | WFXGRNCreatedBy | nvarchar(100) | NULL | wfx_grn_created_by | nvarchar(100) | hash |  |
| 49 | WFXGRNDate | datetime2 | NULL | wfx_grn_date | datetime2 | hash |  |
| 50 | WFXGRNNo | nvarchar(100) | NULL | wfx_grn_no | nvarchar(100) | hash |  |
| 51 | WFXStatus | nvarchar(100) | NULL | wfx_status | nvarchar(100) | hash |  |
| 52 | MaterialBarcode | nvarchar(100) | NULL | material_barcode | nvarchar(100) | hash |  |
| 53 | CuttingJobOrderId | int | NULL | cutting_job_order_id | int | hash |  |
| 54 | PersonInChargeName | nvarchar(500) | NULL | person_in_charge_name | nvarchar(500) | hash |  |
| 55 | CuttingCode | nvarchar(100) | NULL | cutting_code | nvarchar(100) | hash |  |
| 56 | WeightGM | nvarchar(50) | NULL | weight_gm | nvarchar(50) | hash |  |
| 57 | Composition | nvarchar(500) | NULL | composition | nvarchar(500) | hash |  |
| 58 | ProductionWeavingDrawingType | tinyint | NULL | production_weaving_drawing_type | tinyint | hash |  |
| 59 | Creator | nvarchar(max) | NULL | creator | nvarchar(max) | hash |  |
| 60 | End | datetime2 | NULL | end | datetime2 | hash |  |
| 61 | LineId | int | NULL | line_id | int | hash |  |
| 62 | LineName | nvarchar(max) | NULL | line_name | nvarchar(max) | hash |  |
| 63 | MachineCode | nvarchar(max) | NULL | machine_code | nvarchar(max) | hash |  |
| 64 | MachineId | int | NULL | machine_id | int | hash |  |
| 65 | MachineName | nvarchar(max) | NULL | machine_name | nvarchar(max) | hash |  |
| 66 | Start | datetime2 | NULL | start | datetime2 | hash |  |
| 67 | AuthorizePath | nvarchar(max) | NULL | authorize_path | nvarchar(max) | hash |  |
| 68 | ConfirmDate | datetime | NULL | confirm_date | datetime | hash |  |
| 69 | PTId | int | NULL | pt_id | int | hash |  |
| 70 | PTSystemResult | nvarchar(100) | NULL | pt_system_result | nvarchar(100) | hash |  |
| 71 | PTUserResult | nvarchar(100) | NULL | pt_user_result | nvarchar(100) | hash |  |
| 72 | PersonInchargeCode | nvarchar(500) | NULL | person_incharge_code | nvarchar(500) | hash |  |
| 1001 |  |  | NOT NULL | _hash | binary(32) | tech | HASHBYTES('SHA2_256', CONCAT_WS('\|', <cột hash>)). so sánh phiên bản |
| 1002 |  |  | NOT NULL | _op | char(1) | tech | S init · I thêm · U đổi · D biến mất |
| 1003 |  |  | NOT NULL | _valid_from | datetime2(0) | tech | thời điểm snapshot (audit.snapshot_log.started_at). partition RANGE theo tháng |
| 1004 |  |  | NULL | _valid_to | datetime2(0) | tech | NULL khi hiện hành; = _valid_from của phiên bản sau |
| 1005 |  |  | NOT NULL | _is_current | bit | tech | 1 phiên bản hiện hành (kể cả op D cho tới khi xuất hiện lại). filtered index |
| 1006 |  |  | NOT NULL | _snapshot_id | char(13) | tech | yyyyMMddHHmm + mode (D/I/B). khoá lineage |
| 1007 |  |  | NULL | _src_created_at | datetime2(0) | tech | CreatedDate của nguồn. loại khỏi hash |
| 1008 |  |  | NULL | _src_modified_at | datetime2(0) | tech | ModifiedDate của nguồn. loại khỏi hash |

## bronze.wfx_po
*Nguồn TCBarcode.dbo.WfxPO · nhóm T · 8.904 dòng*

| Thuộc tính | Giá trị |
|---|---|
| Tầng | bronze |
| Linked server | SRC |
| Database | LoomlineDW |
| DB nguồn | TCBarcode |
| Schema | bronze |
| Schema nguồn | dbo |
| Bảng | wfx_po |
| Bảng nguồn | WfxPO |
| Schema land | land |
| Materialization | table, partition RANGE theo tháng _valid_from; filtered index (khoá) WHERE _is_current = 1 |
| Grain | 1 dòng / (khoá tự nhiên, phiên bản) |
| Nhóm | T giao dịch |
| Kiểu SCD | Type 2 + op D (xoá logic) |
| Số dòng 09/09/2026 | 8904 |
| Khoá tự nhiên | PONo |
| Cách nguồn ghi | Upsert |
| Cột OC cho scope | OCNum (chuỗi gộp) |
| Phát hiện xoá | Op D khi khoá biến mất trong scope |
| Ba luồng | Init: land trọn, op S · Daily: land theo scope OC (−90/+180 ngày giao) · Backfill: theo scope OC của tháng giao |
| Ghi chú | PONo 8.809/8.820 duy nhất |
| Tuần làm | Tuần 1 |

**Cột (40)**

| STT | Cột nguồn | Kiểu nguồn | Null | Cột bronze | Kiểu bronze | Vai trò | Ghi chú |
|---|---|---|---|---|---|---|---|
| 1 | Id | int | NOT NULL | id | int | surrogate | Id nguồn có thể đổi khi phát hành lại; không so sánh |
| 2 | PONo | nvarchar(max) | NULL | po_no | nvarchar(max) | key |  |
| 3 | OrderRefNum | nvarchar(max) | NULL | order_ref_num | nvarchar(max) | hash |  |
| 4 | POStatus | nvarchar(max) | NULL | po_status | nvarchar(max) | hash |  |
| 5 | POCreationDate | datetime2 | NULL | po_creation_date | datetime2 | hash |  |
| 6 | LastRevisedDate | datetime2 | NULL | last_revised_date | datetime2 | hash |  |
| 7 | PurchaseOfficer | nvarchar(max) | NULL | purchase_officer | nvarchar(max) | hash |  |
| 8 | ShipmentTerm | nvarchar(max) | NULL | shipment_term | nvarchar(max) | hash |  |
| 9 | PaymentTerm | nvarchar(max) | NULL | payment_term | nvarchar(max) | hash |  |
| 10 | DeliveryTerms | nvarchar(max) | NULL | delivery_terms | nvarchar(max) | hash |  |
| 11 | OCFactory | nvarchar(max) | NULL | oc_factory | nvarchar(max) | hash |  |
| 12 | FactorySite | nvarchar(max) | NULL | factory_site | nvarchar(max) | hash |  |
| 13 | ShipToAddress | nvarchar(max) | NULL | ship_to_address | nvarchar(max) | hash |  |
| 14 | ETD | nvarchar(max) | NULL | etd | nvarchar(max) | hash |  |
| 15 | ETA | nvarchar(max) | NULL | eta | nvarchar(max) | hash |  |
| 16 | PPYDGDate | datetime2 | NULL | ppydg_date | datetime2 | hash |  |
| 17 | InHouseDate | datetime2 | NULL | in_house_date | datetime2 | hash |  |
| 18 | OrderID | nvarchar(max) | NULL | order_id | nvarchar(max) | hash |  |
| 19 | RMPOCreationYear | int | NOT NULL | rmpo_creation_year | int | hash |  |
| 20 | RMPOCreationMonth | nvarchar(max) | NULL | rmpo_creation_month | nvarchar(max) | hash |  |
| 21 | Traceable | nvarchar(max) | NULL | traceable | nvarchar(max) | hash |  |
| 22 | MemberCompanyName | nvarchar(max) | NULL | member_company_name | nvarchar(max) | hash |  |
| 23 | Supplier | nvarchar(max) | NULL | supplier | nvarchar(max) | hash |  |
| 24 | IsActive | bit | NOT NULL | is_active | bit | hash |  |
| 25 | CreatedDate | datetime | NULL | created_date | datetime | audit | → _src_created_at / _src_modified_at |
| 26 | ModifiedDate | datetime | NULL | modified_date | datetime | audit | → _src_created_at / _src_modified_at |
| 27 | CreatedUserId | uniqueidentifier | NULL | created_user_id | uniqueidentifier | audit |  |
| 28 | ModifiedUserId | uniqueidentifier | NULL | modified_user_id | uniqueidentifier | audit |  |
| 29 | Buyer | nvarchar(max) | NULL | buyer | nvarchar(max) | hash |  |
| 30 | CurrencyCode | nvarchar(max) | NULL | currency_code | nvarchar(max) | hash |  |
| 31 | OCNum | nvarchar(max) | NULL | oc_num | nvarchar(max) | hash |  |
| 32 | SupplierCompanyCode | nvarchar(max) | NULL | supplier_company_code | nvarchar(max) | hash |  |
| 1001 |  |  | NOT NULL | _hash | binary(32) | tech | HASHBYTES('SHA2_256', CONCAT_WS('\|', <cột hash>)). so sánh phiên bản |
| 1002 |  |  | NOT NULL | _op | char(1) | tech | S init · I thêm · U đổi · D biến mất |
| 1003 |  |  | NOT NULL | _valid_from | datetime2(0) | tech | thời điểm snapshot (audit.snapshot_log.started_at). partition RANGE theo tháng |
| 1004 |  |  | NULL | _valid_to | datetime2(0) | tech | NULL khi hiện hành; = _valid_from của phiên bản sau |
| 1005 |  |  | NOT NULL | _is_current | bit | tech | 1 phiên bản hiện hành (kể cả op D cho tới khi xuất hiện lại). filtered index |
| 1006 |  |  | NOT NULL | _snapshot_id | char(13) | tech | yyyyMMddHHmm + mode (D/I/B). khoá lineage |
| 1007 |  |  | NULL | _src_created_at | datetime2(0) | tech | CreatedDate của nguồn. loại khỏi hash |
| 1008 |  |  | NULL | _src_modified_at | datetime2(0) | tech | ModifiedDate của nguồn. loại khỏi hash |

## bronze.wfx_po_article
*Nguồn TCBarcode.dbo.WfxPOArticle · nhóm T · 23.935 dòng*

| Thuộc tính | Giá trị |
|---|---|
| Tầng | bronze |
| Linked server | SRC |
| Database | LoomlineDW |
| DB nguồn | TCBarcode |
| Schema | bronze |
| Schema nguồn | dbo |
| Bảng | wfx_po_article |
| Bảng nguồn | WfxPOArticle |
| Schema land | land |
| Materialization | table, partition RANGE theo tháng _valid_from; filtered index (khoá) WHERE _is_current = 1 |
| Grain | 1 dòng / (khoá tự nhiên, phiên bản) |
| Nhóm | T giao dịch |
| Kiểu SCD | Type 2 + op D (xoá logic) |
| Số dòng 09/09/2026 | 23935 |
| Khoá tự nhiên | WFXPOId, ArticleCode, ColorCode, SizeCode |
| Cách nguồn ghi | Thay theo cha |
| Cột OC cho scope | (qua WFXPOId) |
| Phát hiện xoá | Op D khi khoá biến mất trong scope |
| Ba luồng | Init: land trọn, op S · Daily: land theo scope OC (−90/+180 ngày giao) · Backfill: theo scope OC của tháng giao |
| Ghi chú | Khoá phủ 23.651/23.751 |
| Tuần làm | Tuần 1 |

**Cột (28)**

| STT | Cột nguồn | Kiểu nguồn | Null | Cột bronze | Kiểu bronze | Vai trò | Ghi chú |
|---|---|---|---|---|---|---|---|
| 1 | Id | int | NOT NULL | id | int | surrogate | Id nguồn có thể đổi khi phát hành lại; không so sánh |
| 5 | ArticleCode | nvarchar(100) | NULL | article_code | nvarchar(100) | key |  |
| 6 | ArticleName | nvarchar(500) | NULL | article_name | nvarchar(500) | hash |  |
| 10 | ColorCode | nvarchar(100) | NULL | color_code | nvarchar(100) | key |  |
| 11 | ColorName | nvarchar(500) | NULL | color_name | nvarchar(500) | hash |  |
| 12 | SizeCode | nvarchar(500) | NULL | size_code | nvarchar(500) | key |  |
| 15 | UOM | nvarchar(500) | NULL | uom | nvarchar(500) | hash |  |
| 26 | SizeName | nvarchar(500) | NULL | size_name | nvarchar(500) | hash |  |
| 27 | IsActive | bit | NOT NULL | is_active | bit | hash |  |
| 28 | CreatedDate | datetime | NULL | created_date | datetime | audit | → _src_created_at / _src_modified_at |
| 29 | ModifiedDate | datetime | NULL | modified_date | datetime | audit | → _src_created_at / _src_modified_at |
| 30 | CreatedUserId | uniqueidentifier | NULL | created_user_id | uniqueidentifier | audit |  |
| 31 | ModifiedUserId | uniqueidentifier | NULL | modified_user_id | uniqueidentifier | audit |  |
| 37 | Quantity | decimal | NULL | quantity | decimal | hash |  |
| 39 | ProductSubCat | nvarchar(500) | NULL | product_sub_cat | nvarchar(500) | hash |  |
| 44 | ProductGroup | nvarchar(100) | NULL | product_group | nvarchar(100) | hash |  |
| 45 | ReceiveQty | decimal | NULL | receive_qty | decimal | hash |  |
| 46 | RemainQty | decimal | NULL | remain_qty | decimal | hash |  |
| 47 | WFXPOId | int | NULL | wfx_po_id | int | key |  |
| 48 | StorageUOM | nvarchar(500) | NULL | storage_uom | nvarchar(500) | hash |  |
| 1001 |  |  | NOT NULL | _hash | binary(32) | tech | HASHBYTES('SHA2_256', CONCAT_WS('\|', <cột hash>)). so sánh phiên bản |
| 1002 |  |  | NOT NULL | _op | char(1) | tech | S init · I thêm · U đổi · D biến mất |
| 1003 |  |  | NOT NULL | _valid_from | datetime2(0) | tech | thời điểm snapshot (audit.snapshot_log.started_at). partition RANGE theo tháng |
| 1004 |  |  | NULL | _valid_to | datetime2(0) | tech | NULL khi hiện hành; = _valid_from của phiên bản sau |
| 1005 |  |  | NOT NULL | _is_current | bit | tech | 1 phiên bản hiện hành (kể cả op D cho tới khi xuất hiện lại). filtered index |
| 1006 |  |  | NOT NULL | _snapshot_id | char(13) | tech | yyyyMMddHHmm + mode (D/I/B). khoá lineage |
| 1007 |  |  | NULL | _src_created_at | datetime2(0) | tech | CreatedDate của nguồn. loại khỏi hash |
| 1008 |  |  | NULL | _src_modified_at | datetime2(0) | tech | ModifiedDate của nguồn. loại khỏi hash |

## bronze.import
*Nguồn TCBarcode.dbo.Import · nhóm T · 47.689 dòng*

| Thuộc tính | Giá trị |
|---|---|
| Tầng | bronze |
| Linked server | SRC |
| Database | LoomlineDW |
| DB nguồn | TCBarcode |
| Schema | bronze |
| Schema nguồn | dbo |
| Bảng | import |
| Bảng nguồn | Import |
| Schema land | land |
| Materialization | table, partition RANGE theo tháng _valid_from; filtered index (khoá) WHERE _is_current = 1 |
| Grain | 1 dòng / (khoá tự nhiên, phiên bản) |
| Nhóm | T giao dịch |
| Kiểu SCD | Type 2 + op D (xoá logic) |
| Số dòng 09/09/2026 | 47689 |
| Khoá tự nhiên | Code |
| Cách nguồn ghi | Update Status |
| Cột OC cho scope | (qua ImportArticle.OCNum) |
| Phát hiện xoá | Op D khi khoá biến mất trong scope |
| Ba luồng | Init: land trọn, op S · Daily: land theo scope OC (−90/+180 ngày giao) · Backfill: theo scope OC của tháng giao |
| Ghi chú | Type 0 ImportPO mới tính |
| Tuần làm | Tuần 1 |

**Cột (24)**

| STT | Cột nguồn | Kiểu nguồn | Null | Cột bronze | Kiểu bronze | Vai trò | Ghi chú |
|---|---|---|---|---|---|---|---|
| 1 | Id | int | NOT NULL | id | int | surrogate | Id nguồn có thể đổi khi phát hành lại; không so sánh |
| 2 | Note | nvarchar(2000) | NULL | note | nvarchar(2000) | hash |  |
| 3 | Status | tinyint | NULL | status | tinyint | hash |  |
| 4 | Type | tinyint | NULL | type | tinyint | hash |  |
| 5 | IsActive | bit | NOT NULL | is_active | bit | hash |  |
| 6 | CreatedDate | datetime | NULL | created_date | datetime | audit | → _src_created_at / _src_modified_at |
| 7 | ModifiedDate | datetime | NULL | modified_date | datetime | audit | → _src_created_at / _src_modified_at |
| 8 | CreatedUserId | uniqueidentifier | NULL | created_user_id | uniqueidentifier | audit |  |
| 9 | ModifiedUserId | uniqueidentifier | NULL | modified_user_id | uniqueidentifier | audit |  |
| 10 | Code | nvarchar(200) | NOT NULL | code | nvarchar(200) | key |  |
| 11 | Name | nvarchar(500) | NULL | name | nvarchar(500) | hash |  |
| 13 | WFXStatus | nvarchar(100) | NULL | wfx_status | nvarchar(100) | hash |  |
| 14 | SiteId | int | NULL | site_id | int | hash |  |
| 15 | WFXGRNCreatedBy | nvarchar(500) | NULL | wfx_grn_created_by | nvarchar(500) | hash |  |
| 16 | WFXGRNDate | datetime2 | NULL | wfx_grn_date | datetime2 | hash |  |
| 17 | WFXGRNNo | nvarchar(200) | NULL | wfx_grn_no | nvarchar(200) | hash |  |
| 1001 |  |  | NOT NULL | _hash | binary(32) | tech | HASHBYTES('SHA2_256', CONCAT_WS('\|', <cột hash>)). so sánh phiên bản |
| 1002 |  |  | NOT NULL | _op | char(1) | tech | S init · I thêm · U đổi · D biến mất |
| 1003 |  |  | NOT NULL | _valid_from | datetime2(0) | tech | thời điểm snapshot (audit.snapshot_log.started_at). partition RANGE theo tháng |
| 1004 |  |  | NULL | _valid_to | datetime2(0) | tech | NULL khi hiện hành; = _valid_from của phiên bản sau |
| 1005 |  |  | NOT NULL | _is_current | bit | tech | 1 phiên bản hiện hành (kể cả op D cho tới khi xuất hiện lại). filtered index |
| 1006 |  |  | NOT NULL | _snapshot_id | char(13) | tech | yyyyMMddHHmm + mode (D/I/B). khoá lineage |
| 1007 |  |  | NULL | _src_created_at | datetime2(0) | tech | CreatedDate của nguồn. loại khỏi hash |
| 1008 |  |  | NULL | _src_modified_at | datetime2(0) | tech | ModifiedDate của nguồn. loại khỏi hash |

## bronze.import_article
*Nguồn TCBarcode.dbo.ImportArticle · nhóm T · 53.296 dòng*

| Thuộc tính | Giá trị |
|---|---|
| Tầng | bronze |
| Linked server | SRC |
| Database | LoomlineDW |
| DB nguồn | TCBarcode |
| Schema | bronze |
| Schema nguồn | dbo |
| Bảng | import_article |
| Bảng nguồn | ImportArticle |
| Schema land | land |
| Materialization | table, partition RANGE theo tháng _valid_from; filtered index (khoá) WHERE _is_current = 1 |
| Grain | 1 dòng / (khoá tự nhiên, phiên bản) |
| Nhóm | T giao dịch |
| Kiểu SCD | Type 2 + op D (xoá logic) |
| Số dòng 09/09/2026 | 53296 |
| Khoá tự nhiên | Id |
| Cách nguồn ghi | RemoveRange + Add khi sửa phiếu |
| Cột OC cho scope | OCNum (chuỗi gộp) |
| Phát hiện xoá | Op D khi khoá biến mất trong scope |
| Ba luồng | Init: land trọn, op S · Daily: land theo scope OC (−90/+180 ngày giao) · Backfill: theo scope OC của tháng giao |
| Ghi chú | Id đổi khi sửa phiếu: diff thấy D + I, đúng bản chất |
| Tuần làm | Tuần 1 |

**Cột (35)**

| STT | Cột nguồn | Kiểu nguồn | Null | Cột bronze | Kiểu bronze | Vai trò | Ghi chú |
|---|---|---|---|---|---|---|---|
| 1 | Id | int | NOT NULL | id | int | key | Id làm khoá vì bảng không xoá-ghi-lại theo khoá nghiệp vụ |
| 2 | ArticleCode | nvarchar(50) | NULL | article_code | nvarchar(50) | hash |  |
| 3 | ArticleName | nvarchar(100) | NULL | article_name | nvarchar(100) | hash |  |
| 4 | PONo | nvarchar(100) | NULL | po_no | nvarchar(100) | hash |  |
| 5 | GDNNumber | nvarchar(50) | NULL | gdn_number | nvarchar(50) | hash |  |
| 6 | FromSite | nvarchar(100) | NULL | from_site | nvarchar(100) | hash |  |
| 7 | ToSite | nvarchar(100) | NULL | to_site | nvarchar(100) | hash |  |
| 8 | SupplierName | nvarchar(100) | NULL | supplier_name | nvarchar(100) | hash |  |
| 9 | OrderRefNum | nvarchar(50) | NULL | order_ref_num | nvarchar(50) | hash |  |
| 10 | ColorName | nvarchar(100) | NULL | color_name | nvarchar(100) | hash |  |
| 11 | ColorCode | nvarchar(50) | NULL | color_code | nvarchar(50) | hash |  |
| 12 | SizeCode | nvarchar(50) | NULL | size_code | nvarchar(50) | hash |  |
| 13 | UOM | nvarchar(50) | NULL | uom | nvarchar(50) | hash |  |
| 14 | Quantity | decimal | NULL | quantity | decimal | hash |  |
| 15 | OCNum | nvarchar(max) | NULL | oc_num | nvarchar(max) | hash |  |
| 16 | ImportId | int | NOT NULL | import_id | int | hash |  |
| 17 | IsActive | bit | NOT NULL | is_active | bit | hash |  |
| 18 | CreatedDate | datetime | NULL | created_date | datetime | audit | → _src_created_at / _src_modified_at |
| 19 | ModifiedDate | datetime | NULL | modified_date | datetime | audit | → _src_created_at / _src_modified_at |
| 20 | CreatedUserId | uniqueidentifier | NULL | created_user_id | uniqueidentifier | audit |  |
| 21 | ModifiedUserId | uniqueidentifier | NULL | modified_user_id | uniqueidentifier | audit |  |
| 22 | Status | tinyint | NULL | status | tinyint | hash |  |
| 23 | GDNType | nvarchar(100) | NULL | gdn_type | nvarchar(100) | hash |  |
| 24 | Warehouse | nvarchar(500) | NULL | warehouse | nvarchar(500) | hash |  |
| 25 | ProductGroup | nvarchar(250) | NULL | product_group | nvarchar(250) | hash |  |
| 26 | WfxPOArticleId | int | NULL | wfx_po_article_id | int | hash |  |
| 27 | SizeName | nvarchar(100) | NULL | size_name | nvarchar(100) | hash |  |
| 1001 |  |  | NOT NULL | _hash | binary(32) | tech | HASHBYTES('SHA2_256', CONCAT_WS('\|', <cột hash>)). so sánh phiên bản |
| 1002 |  |  | NOT NULL | _op | char(1) | tech | S init · I thêm · U đổi · D biến mất |
| 1003 |  |  | NOT NULL | _valid_from | datetime2(0) | tech | thời điểm snapshot (audit.snapshot_log.started_at). partition RANGE theo tháng |
| 1004 |  |  | NULL | _valid_to | datetime2(0) | tech | NULL khi hiện hành; = _valid_from của phiên bản sau |
| 1005 |  |  | NOT NULL | _is_current | bit | tech | 1 phiên bản hiện hành (kể cả op D cho tới khi xuất hiện lại). filtered index |
| 1006 |  |  | NOT NULL | _snapshot_id | char(13) | tech | yyyyMMddHHmm + mode (D/I/B). khoá lineage |
| 1007 |  |  | NULL | _src_created_at | datetime2(0) | tech | CreatedDate của nguồn. loại khỏi hash |
| 1008 |  |  | NULL | _src_modified_at | datetime2(0) | tech | ModifiedDate của nguồn. loại khỏi hash |

## bronze.export
*Nguồn TCBarcode.dbo.Export · nhóm T · 62.180 dòng*

| Thuộc tính | Giá trị |
|---|---|
| Tầng | bronze |
| Linked server | SRC |
| Database | LoomlineDW |
| DB nguồn | TCBarcode |
| Schema | bronze |
| Schema nguồn | dbo |
| Bảng | export |
| Bảng nguồn | Export |
| Schema land | land |
| Materialization | table, partition RANGE theo tháng _valid_from; filtered index (khoá) WHERE _is_current = 1 |
| Grain | 1 dòng / (khoá tự nhiên, phiên bản) |
| Nhóm | T giao dịch |
| Kiểu SCD | Type 2 + op D (xoá logic) |
| Số dòng 09/09/2026 | 62180 |
| Khoá tự nhiên | Code |
| Cách nguồn ghi | Update Status, SyncDateTime |
| Cột OC cho scope | (qua ExportArticle.SummaryOC) |
| Phát hiện xoá | Op D khi khoá biến mất trong scope |
| Ba luồng | Init: land trọn, op S · Daily: land theo scope OC (−90/+180 ngày giao) · Backfill: theo scope OC của tháng giao |
| Ghi chú | SyncDateTime null 30% phiếu cũ → fallback CreatedDate |
| Tuần làm | Tuần 1 |

**Cột (23)**

| STT | Cột nguồn | Kiểu nguồn | Null | Cột bronze | Kiểu bronze | Vai trò | Ghi chú |
|---|---|---|---|---|---|---|---|
| 1 | Id | int | NOT NULL | id | int | surrogate | Id nguồn có thể đổi khi phát hành lại; không so sánh |
| 2 | Note | nvarchar(1000) | NULL | note | nvarchar(1000) | hash |  |
| 3 | GDIType | tinyint | NULL | gdi_type | tinyint | hash |  |
| 4 | Status | tinyint | NULL | status | tinyint | hash |  |
| 5 | IsActive | bit | NOT NULL | is_active | bit | hash |  |
| 6 | CreatedDate | datetime | NULL | created_date | datetime | audit | → _src_created_at / _src_modified_at |
| 7 | ModifiedDate | datetime | NULL | modified_date | datetime | audit | → _src_created_at / _src_modified_at |
| 8 | CreatedUserId | uniqueidentifier | NULL | created_user_id | uniqueidentifier | audit |  |
| 9 | ModifiedUserId | uniqueidentifier | NULL | modified_user_id | uniqueidentifier | audit |  |
| 10 | Code | nvarchar(100) | NOT NULL | code | nvarchar(100) | key |  |
| 11 | Name | nvarchar(500) | NULL | name | nvarchar(500) | hash |  |
| 13 | WfxStatus | tinyint | NULL | wfx_status | tinyint | hash |  |
| 14 | WFXPLTNum | nvarchar(100) | NULL | wfx_plt_num | nvarchar(100) | hash |  |
| 15 | WFXPickListNumber | nvarchar(100) | NULL | wfx_pick_list_number | nvarchar(100) | hash |  |
| 16 | SyncDateTime | datetime2 | NULL | sync_date_time | datetime2 | hash |  |
| 1001 |  |  | NOT NULL | _hash | binary(32) | tech | HASHBYTES('SHA2_256', CONCAT_WS('\|', <cột hash>)). so sánh phiên bản |
| 1002 |  |  | NOT NULL | _op | char(1) | tech | S init · I thêm · U đổi · D biến mất |
| 1003 |  |  | NOT NULL | _valid_from | datetime2(0) | tech | thời điểm snapshot (audit.snapshot_log.started_at). partition RANGE theo tháng |
| 1004 |  |  | NULL | _valid_to | datetime2(0) | tech | NULL khi hiện hành; = _valid_from của phiên bản sau |
| 1005 |  |  | NOT NULL | _is_current | bit | tech | 1 phiên bản hiện hành (kể cả op D cho tới khi xuất hiện lại). filtered index |
| 1006 |  |  | NOT NULL | _snapshot_id | char(13) | tech | yyyyMMddHHmm + mode (D/I/B). khoá lineage |
| 1007 |  |  | NULL | _src_created_at | datetime2(0) | tech | CreatedDate của nguồn. loại khỏi hash |
| 1008 |  |  | NULL | _src_modified_at | datetime2(0) | tech | ModifiedDate của nguồn. loại khỏi hash |

## bronze.export_article
*Nguồn TCBarcode.dbo.ExportArticle · nhóm T · 102.906 dòng*

| Thuộc tính | Giá trị |
|---|---|
| Tầng | bronze |
| Linked server | SRC |
| Database | LoomlineDW |
| DB nguồn | TCBarcode |
| Schema | bronze |
| Schema nguồn | dbo |
| Bảng | export_article |
| Bảng nguồn | ExportArticle |
| Schema land | land |
| Materialization | table, partition RANGE theo tháng _valid_from; filtered index (khoá) WHERE _is_current = 1 |
| Grain | 1 dòng / (khoá tự nhiên, phiên bản) |
| Nhóm | T giao dịch |
| Kiểu SCD | Type 2 + op D (xoá logic) |
| Số dòng 09/09/2026 | 102906 |
| Khoá tự nhiên | Id |
| Cách nguồn ghi | RemoveRange + Add khi sửa phiếu |
| Cột OC cho scope | SummaryOC (chuỗi gộp) |
| Phát hiện xoá | Op D khi khoá biến mất trong scope |
| Ba luồng | Init: land trọn, op S · Daily: land theo scope OC (−90/+180 ngày giao) · Backfill: theo scope OC của tháng giao |
| Ghi chú | Article trên phiếu là mã mộc; join theo FPONum |
| Tuần làm | Tuần 1 |

**Cột (39)**

| STT | Cột nguồn | Kiểu nguồn | Null | Cột bronze | Kiểu bronze | Vai trò | Ghi chú |
|---|---|---|---|---|---|---|---|
| 1 | Id | int | NOT NULL | id | int | key | Id làm khoá vì bảng không xoá-ghi-lại theo khoá nghiệp vụ |
| 2 | ArticleId | decimal | NULL | article_id | decimal | hash |  |
| 3 | ArticleName | nvarchar(500) | NULL | article_name | nvarchar(500) | hash |  |
| 4 | ArticleCode | nvarchar(100) | NULL | article_code | nvarchar(100) | hash |  |
| 5 | ExportId | int | NOT NULL | export_id | int | hash |  |
| 6 | GDINum | nvarchar(100) | NULL | gdi_num | nvarchar(100) | hash |  |
| 7 | GDIType | nvarchar(100) | NULL | gdi_type | nvarchar(100) | hash |  |
| 8 | SizeCode | nvarchar(100) | NULL | size_code | nvarchar(100) | hash |  |
| 9 | ColorCode | nvarchar(100) | NULL | color_code | nvarchar(100) | hash |  |
| 10 | UOM | nvarchar(100) | NULL | uom | nvarchar(100) | hash |  |
| 11 | Quantity | decimal | NULL | quantity | decimal | hash |  |
| 12 | FromSite | nvarchar(500) | NULL | from_site | nvarchar(500) | hash |  |
| 13 | Buyer | nvarchar(500) | NULL | buyer | nvarchar(500) | hash |  |
| 14 | SummaryOC | nvarchar(500) | NULL | summary_oc | nvarchar(500) | hash |  |
| 15 | DeliveryOC | nvarchar(500) | NULL | delivery_oc | nvarchar(500) | hash |  |
| 16 | WareHouse | nvarchar(500) | NULL | ware_house | nvarchar(500) | hash |  |
| 17 | Note | nvarchar(1000) | NULL | note | nvarchar(1000) | hash |  |
| 18 | Status | tinyint | NULL | status | tinyint | hash |  |
| 19 | IsActive | bit | NOT NULL | is_active | bit | hash |  |
| 20 | CreatedDate | datetime | NULL | created_date | datetime | audit | → _src_created_at / _src_modified_at |
| 21 | ModifiedDate | datetime | NULL | modified_date | datetime | audit | → _src_created_at / _src_modified_at |
| 22 | CreatedUserId | uniqueidentifier | NULL | created_user_id | uniqueidentifier | audit |  |
| 23 | ModifiedUserId | uniqueidentifier | NULL | modified_user_id | uniqueidentifier | audit |  |
| 26 | LocationId | int | NULL | location_id | int | hash |  |
| 27 | OrderRefNum | nvarchar(500) | NULL | order_ref_num | nvarchar(500) | hash |  |
| 28 | Location | nvarchar(500) | NULL | location | nvarchar(500) | hash |  |
| 29 | WFXPLTNum | nvarchar(100) | NULL | wfx_plt_num | nvarchar(100) | hash |  |
| 30 | WFXPickListNumber | nvarchar(100) | NULL | wfx_pick_list_number | nvarchar(100) | hash |  |
| 31 | FPONum | nvarchar(100) | NULL | fpo_num | nvarchar(100) | hash |  |
| 32 | ColorName | nvarchar(100) | NULL | color_name | nvarchar(100) | hash |  |
| 33 | SizeName | nvarchar(100) | NULL | size_name | nvarchar(100) | hash |  |
| 1001 |  |  | NOT NULL | _hash | binary(32) | tech | HASHBYTES('SHA2_256', CONCAT_WS('\|', <cột hash>)). so sánh phiên bản |
| 1002 |  |  | NOT NULL | _op | char(1) | tech | S init · I thêm · U đổi · D biến mất |
| 1003 |  |  | NOT NULL | _valid_from | datetime2(0) | tech | thời điểm snapshot (audit.snapshot_log.started_at). partition RANGE theo tháng |
| 1004 |  |  | NULL | _valid_to | datetime2(0) | tech | NULL khi hiện hành; = _valid_from của phiên bản sau |
| 1005 |  |  | NOT NULL | _is_current | bit | tech | 1 phiên bản hiện hành (kể cả op D cho tới khi xuất hiện lại). filtered index |
| 1006 |  |  | NOT NULL | _snapshot_id | char(13) | tech | yyyyMMddHHmm + mode (D/I/B). khoá lineage |
| 1007 |  |  | NULL | _src_created_at | datetime2(0) | tech | CreatedDate của nguồn. loại khỏi hash |
| 1008 |  |  | NULL | _src_modified_at | datetime2(0) | tech | ModifiedDate của nguồn. loại khỏi hash |
