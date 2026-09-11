> Nguồn: `Loomline_Mapping_3_Gold.xlsx` (cập nhật 10/09/2026) · cột công thức đếm/ghép tên của file Excel được bỏ · định danh đã mask · xem [[Home]]

# Mapping tầng Serve (DDL sao chép TCTNA)

Chủ cột: **pipeline** = ghi đè mỗi daily · **người dùng** = không bao giờ nằm trong SET · **rollup** = không ghi trong 4 tuần.

Tổng quan xuyên tầng: [[Mapping-0-Xuyen-tang]] mục 5.

## serve.TnaOrder
*1 dòng / main OC · MERGE theo OCNo; OC mới thì INSERT + skeleton 4 unit × 23 step*

| Thuộc tính | Giá trị |
|---|---|
| Tầng | serve |
| Bảng TCTNA gốc | TnaOrder |
| Database | LoomlineDW |
| Nguồn gold | dim_order (is_current = 1) gộp theo main_oc_no |
| Schema | serve |
| Bảng | TnaOrder |
| Luật MERGE | MERGE theo OCNo; OC mới thì INSERT + skeleton 4 unit × 23 step |
| Materialization | table (DDL sao chép TCTNA) |
| Grain | 1 dòng / main OC |
| Kiểu | serve · MERGE mỗi daily |
| Khoá | OCNo |

**Cột (24)**

| STT | Cột TCTNA | Kiểu | Nguồn tầng | Nguồn model | Nguồn cột / biểu thức | Chủ | Luật MERGE | Ghi chú |
|---|---|---|---|---|---|---|---|---|
| 1 | OCNo | nvarchar(50) | gold | dim_order | main_oc_no | pipeline | khoá MERGE |  |
| 2 | Buyer | nvarchar(200) | gold | dim_order | customer_name | pipeline | SET |  |
| 3 | ArticleCode | nvarchar(100) | gold | dim_order | style_code | pipeline | SET |  |
| 4 | ArticleName | nvarchar(200) | gold | dim_order | style_name | pipeline | SET |  |
| 5 | Category | nvarchar(100) | gold | dim_order | product_type | pipeline | SET |  |
| 6 | SubCategory | nvarchar(100) | gold | dim_article | product_sub_category | pipeline | SET |  |
| 7 | ProductGroup | nvarchar(100) | gold | dim_article | product_group | pipeline | SET |  |
| 8 | UOM | nvarchar(20) | gold | dim_article | storing_uom | pipeline | SET |  |
| 9 | OCCompany | nvarchar(50) | gold | dim_order | oc_company | pipeline | SET |  |
| 10 | Quantity | decimal(18,4) | gold | dim_order | SUM(order_qty) theo main_oc_no | pipeline | SET |  |
| 11 | OriginQuantity | decimal(18,4) | gold | dim_order | SUM(order_qty_original) | pipeline | SET | Type 3 |
| 12 | DeliveryDate | datetime2 | gold | dim_order | MAX(delivery_date) | pipeline | SET |  |
| 13 | OCStatus | nvarchar(50) | gold | dim_order | status | pipeline | SET |  |
| 14 | ColorsJson | nvarchar(max) | gold | dim_order | colors_json | pipeline | SET |  |
| 15 | WFXFPONumsJson / WFXFPPONumsJson | nvarchar(max) | silver | stg_fppo_line | JSON DISTINCT theo oc | pipeline | SET |  |
| 16 | KnittingFactoryCode / Name | nvarchar | gold | dim_order + dim_factory | knitting_factory_code | pipeline | SET |  |
| 17 | DyeingFactoryCode / Name | nvarchar | gold | dim_order + dim_factory | dyeing_factory_code | pipeline | SET |  |
| 18 | SewingFactoryCode / Name | nvarchar | gold | dim_order + dim_factory | sewing_factory_code | pipeline | SET |  |
| 19 | SalesName | nvarchar(100) | gold | dim_order | merchandiser | người dùng | chỉ khi INSERT | không UPDATE |
| 20 | SalesUserId | uniqueidentifier | gold |  |  | người dùng | không chạm |  |
| 21 | PORNo / WfxPORId / JobOrderNo / BOMId | nvarchar | silver | stg_fppo_line | MAX theo oc | pipeline | SET | cột hiển thị |
| 22 | OverallProgressStatus / OverallTargetStatus / OverallPercent |  | gold |  |  | rollup | không ghi trong 4 tuần | phase 2 P2-04 |
| 23 | CurrentUnitCode / WarningStatus / WarningUnitCode / MissingTargetStepCount |  | gold |  |  | rollup | không ghi trong 4 tuần |  |
| 24 | OrderSyncStatus / LastOrderSyncedAt / LastOrderSyncRequestId |  | gold | fct_step_status | 2 / _built_at / GUID(snapshot_id) | pipeline | SET | tương thích API |

## serve.TnaOrderUnit
*1 dòng / (order, unit) · INSERT skeleton 4 unit; không UPDATE*

| Thuộc tính | Giá trị |
|---|---|
| Tầng | serve |
| Bảng TCTNA gốc | TnaOrderUnit |
| Database | LoomlineDW |
| Nguồn gold | skeleton khi INSERT order |
| Schema | serve |
| Bảng | TnaOrderUnit |
| Luật MERGE | INSERT skeleton 4 unit; không UPDATE |
| Materialization | table (DDL sao chép TCTNA) |
| Grain | 1 dòng / (order, unit) |
| Kiểu | serve · MERGE mỗi daily |
| Khoá | TnaOrderId, UnitCode |

**Cột (6)**

| STT | Cột TCTNA | Kiểu | Nguồn tầng | Nguồn model | Nguồn cột / biểu thức | Chủ | Luật MERGE | Ghi chú |
|---|---|---|---|---|---|---|---|---|
| 1 | TnaOrderId | int | gold | serve_tna_order | Id | pipeline | INSERT skeleton |  |
| 2 | UnitCode | varchar(10) | gold | dim_step | unit_code DISTINCT | pipeline | INSERT skeleton | YARN / KNIT / DYE / SEW |
| 3 | TnaMasterUnitId | int | gold | seed tna_master_unit | id | pipeline | INSERT skeleton |  |
| 4 | TargetDate / OriginDate / EtaDate / LeadTimeDays | datetime2 / int | gold |  |  | người dùng | không chạm |  |
| 5 | ActualStartDate / ActualCompletedDate / Percent / ProgressStatus |  | gold |  |  | rollup | không ghi trong 4 tuần | phase 2 |
| 6 | TargetStatus / MissingTargetStepCount |  | gold |  |  | rollup | không ghi trong 4 tuần |  |

## serve.TnaOrderStep
*1 dòng / (order, step) · UPDATE theo (TnaOrderId, StepCode); skeleton 23 step khi INSERT order*

| Thuộc tính | Giá trị |
|---|---|
| Tầng | serve |
| Bảng TCTNA gốc | TnaOrderStep |
| Database | LoomlineDW |
| Nguồn gold | fct_step_status |
| Schema | serve |
| Bảng | TnaOrderStep |
| Luật MERGE | UPDATE theo (TnaOrderId, StepCode); skeleton 23 step khi INSERT order |
| Materialization | table (DDL sao chép TCTNA) |
| Grain | 1 dòng / (order, step) |
| Kiểu | serve · MERGE mỗi daily |
| Khoá | TnaOrderId, StepCode |

**Cột (16)**

| STT | Cột TCTNA | Kiểu | Nguồn tầng | Nguồn model | Nguồn cột / biểu thức | Chủ | Luật MERGE | Ghi chú |
|---|---|---|---|---|---|---|---|---|
| 1 | TnaOrderId | int | gold | serve_tna_order | Id | pipeline | khoá |  |
| 2 | TnaMasterStepId / StepNo / StepCode / UnitCode |  | gold | dim_step | step_no, step_code, unit_code | pipeline | INSERT skeleton |  |
| 3 | ActualStartDate | datetime2 | gold | fct_step_status | actual_start_date | pipeline | SET trực tiếp (không COALESCE) |  |
| 4 | ActualCompletedDate | datetime2 | gold | fct_step_status | actual_completed_date | pipeline | SET trực tiếp |  |
| 5 | IsStartDerived | bit | gold | fct_step_status | is_start_derived | pipeline | SET |  |
| 6 | RequiredQty | decimal(18,4) | gold | fct_step_status | required_qty | pipeline | SET |  |
| 7 | CompletedQty | decimal(18,4) | gold | fct_step_status | completed_qty | pipeline | SET |  |
| 8 | TransferredQty | decimal(18,4) | gold | fct_step_status | transferred_qty | pipeline | SET |  |
| 9 | UomCode | nvarchar(20) | gold | fct_step_status | uom_code | pipeline | SET |  |
| 10 | OutputQty / OutputUomCode |  | gold | fct_step_status | output_qty, output_uom_code | pipeline | SET |  |
| 11 | Percent | decimal(9,4) | gold | fct_step_status | percent | pipeline | SET |  |
| 12 | ProgressStatus | tinyint | gold | fct_step_status | progress_status | pipeline | SET |  |
| 13 | IsApplicable / IsApplicabilityInherited / IsChainHead | bit | gold | fct_step_status | is_applicable, is_applicability_inherited, is_chain_head | pipeline | SET |  |
| 14 | SyncStatus / IsSyncCompleted |  | gold | fct_step_status | 2 / progress_status IN (2,3) | pipeline | SET | tương thích API |
| 15 | LastSyncedAt / LastSyncRequestId |  | gold | fct_step_status | _built_at / GUID(snapshot_id) | pipeline | SET |  |
| 16 | TargetDate / PlannedCompletionDate / IsTracked |  | gold |  |  | người dùng | không bao giờ trong SET |  |

## serve.TnaOrderStepDetail
*1 dòng / chứng từ · DELETE theo (TnaOrderStepId, SourceService) rồi INSERT; IsActive = 1, CreatedBy = 'loomline'*

| Thuộc tính | Giá trị |
|---|---|
| Tầng | serve |
| Bảng TCTNA gốc | TnaOrderStepDetail |
| Database | LoomlineDW |
| Nguồn gold | fct_step_detail |
| Schema | serve |
| Bảng | TnaOrderStepDetail |
| Luật MERGE | DELETE theo (TnaOrderStepId, SourceService) rồi INSERT; IsActive = 1, CreatedBy = 'loomline' |
| Materialization | table (DDL sao chép TCTNA) |
| Grain | 1 dòng / chứng từ |
| Kiểu | serve · MERGE mỗi daily |
| Khoá | TnaOrderStepId, SourceService, DocumentType, DocumentId, GrainLevel |

**Cột (13)**

| STT | Cột TCTNA | Kiểu | Nguồn tầng | Nguồn model | Nguồn cột / biểu thức | Chủ | Luật MERGE | Ghi chú |
|---|---|---|---|---|---|---|---|---|
| 1 | TnaOrderStepId | int | gold | serve_tna_order_step | Id | pipeline | khoá thay trọn |  |
| 2 | OCNo / StepCode / UnitCode |  | gold | fct_step_detail | oc_no, step_code, unit_code | pipeline | INSERT |  |
| 3 | SourceService | tinyint | gold | fct_step_detail | source_service (enum số) | pipeline | khoá thay trọn | enum request nhận số |
| 4 | DocumentType / DocumentId / DocumentDate |  | gold | fct_step_detail | document_type, document_id, document_date | pipeline | INSERT |  |
| 5 | SourceStatus | nvarchar(20) | gold | fct_step_detail | source_status | pipeline | INSERT |  |
| 6 | WFXFPONum / WFXFPPONum | nvarchar(50) | gold | fct_step_detail | wfx_fpo_num, wfx_fppo_num | pipeline | INSERT |  |
| 7 | ArticleCode / ArticleCodeRaw / Color / ColorRaw / WFXBOMId |  | gold | fct_step_detail | article_code, article_code_raw, color, color_raw, wfx_bom_id | pipeline | INSERT |  |
| 8 | RMPONo / Material | nvarchar | gold | fct_step_detail | rmpo_no, material | pipeline | INSERT |  |
| 9 | ProcessCode / OperationCode / IsFinalOperation |  | gold | fct_step_detail | process_code, operation_code, is_final_operation | pipeline | INSERT |  |
| 10 | Qty / TransferredQty / RequiredQty / Percent | decimal | gold | fct_step_detail | qty, transferred_qty, required_qty, percent | pipeline | INSERT | RequiredQty lặp trên mọi dòng của line |
| 11 | GrainLevel / JobOrderNo |  | gold | fct_step_detail | grain_level, job_order_no | pipeline | INSERT |  |
| 12 | ActualStartDate / ActualCompletedDate | datetime2 | gold | fct_step_detail | actual_start_date, actual_completed_date | pipeline | INSERT | chỉ phiếu mốc |
| 13 | SyncRequestId / LastSyncedAt |  | gold | fct_step_detail | GUID(snapshot_id) / _built_at | pipeline | INSERT |  |
