> Nguồn: `Loomline_Mapping_1_Bronze.xlsx` (cập nhật 10/09/2026) · cột công thức đếm/ghép tên của file Excel được bỏ · định danh đã mask · xem [[Home]]

# Bronze · nhóm P (kế hoạch)

← [[Mapping-1-Bronze]]

## bronze.fppo
*Nguồn TCPlanning.dbo.FPPO · nhóm P · 458.538 dòng*

| Thuộc tính | Giá trị |
|---|---|
| Tầng | bronze |
| Linked server | SRC |
| Database | LoomlineDW |
| DB nguồn | TCPlanning |
| Schema | bronze |
| Schema nguồn | dbo |
| Bảng | fppo |
| Bảng nguồn | FPPO |
| Schema land | land |
| Materialization | table, partition RANGE theo tháng _valid_from; filtered index (khoá) WHERE _is_current = 1 |
| Grain | 1 dòng / (khoá tự nhiên, phiên bản) |
| Nhóm | P kế hoạch |
| Kiểu SCD | Type 2 + op D (xoá logic) |
| Số dòng 09/09/2026 | 458538 |
| Khoá tự nhiên | StripScheduleDetailId |
| Cách nguồn ghi | Update tại chỗ; DeleteRange khi huỷ |
| Cột OC cho scope | SummaryOCNo |
| Phát hiện xoá | Op D khi khoá biến mất trong scope |
| Ba luồng | Init: land trọn, op S · Daily: land theo scope OC (−90/+180 ngày giao) · Backfill: theo scope OC của tháng giao |
| Ghi chú | WFXFPPONum không duy nhất (173 K distinct / 459 K dòng) |
| Tuần làm | Tuần 2 |

**Cột (60)**

| STT | Cột nguồn | Kiểu nguồn | Null | Cột bronze | Kiểu bronze | Vai trò | Ghi chú |
|---|---|---|---|---|---|---|---|
| 1 | Id | int | NOT NULL | id | int | surrogate | Id nguồn có thể đổi khi phát hành lại; không so sánh |
| 2 | StripScheduleId | int | NOT NULL | strip_schedule_id | int | hash |  |
| 5 | StripScheduleDetailId | int | NOT NULL | strip_schedule_detail_id | int | key |  |
| 6 | MachineNo | nvarchar(100) | NULL | machine_no | nvarchar(100) | hash |  |
| 7 | BatchNo | nvarchar(250) | NULL | batch_no | nvarchar(250) | hash |  |
| 8 | JobOrderNo | nvarchar(250) | NULL | job_order_no | nvarchar(250) | hash |  |
| 12 | BOMId | int | NULL | bom_id | int | hash |  |
| 13 | ProcessCode | nvarchar(100) | NULL | process_code | nvarchar(100) | hash |  |
| 14 | SummaryOCNo | nvarchar(100) | NULL | summary_oc_no | nvarchar(100) | hash |  |
| 15 | WFXSyncDate | datetime2 | NULL | wfx_sync_date | datetime2 | hash |  |
| 17 | FPPONumber | nvarchar(max) | NULL | fppo_number | nvarchar(max) | hash |  |
| 19 | MappedProcessCode | nvarchar(250) | NULL | mapped_process_code | nvarchar(250) | hash |  |
| 20 | WFXSynced | int | NOT NULL | wfx_synced | int | hash |  |
| 21 | IsActive | bit | NOT NULL | is_active | bit | hash |  |
| 22 | CreatedDate | datetime | NULL | created_date | datetime | audit | → _src_created_at / _src_modified_at |
| 23 | ModifiedDate | datetime | NULL | modified_date | datetime | audit | → _src_created_at / _src_modified_at |
| 24 | CreatedUserId | uniqueidentifier | NULL | created_user_id | uniqueidentifier | audit |  |
| 25 | ModifiedUserId | uniqueidentifier | NULL | modified_user_id | uniqueidentifier | audit |  |
| 27 | Supplier | nvarchar(500) | NULL | supplier | nvarchar(500) | hash |  |
| 28 | SizeCode | nvarchar(250) | NULL | size_code | nvarchar(250) | hash |  |
| 30 | ProductionOrderNumber | nvarchar(200) | NULL | production_order_number | nvarchar(200) | hash |  |
| 32 | WipDispatchSite | nvarchar(250) | NULL | wip_dispatch_site | nvarchar(250) | hash |  |
| 33 | WipReceivingSite | nvarchar(250) | NULL | wip_receiving_site | nvarchar(250) | hash |  |
| 34 | ColorCode | nvarchar(250) | NULL | color_code | nvarchar(250) | hash |  |
| 35 | ColorName | nvarchar(250) | NULL | color_name | nvarchar(250) | hash |  |
| 36 | ExecutionFactoryCode | nvarchar(250) | NULL | execution_factory_code | nvarchar(250) | hash |  |
| 37 | Line | nvarchar(250) | NULL | line | nvarchar(250) | hash |  |
| 38 | MainFactoryCode | nvarchar(250) | NULL | main_factory_code | nvarchar(250) | hash |  |
| 39 | PlanEndDate | datetime2 | NOT NULL | plan_end_date | datetime2 | hash |  |
| 40 | PlanStartDate | datetime2 | NOT NULL | plan_start_date | datetime2 | hash |  |
| 41 | Qty | decimal | NOT NULL | qty | decimal | hash |  |
| 42 | WFXFPPOStatus | nvarchar(max) | NULL | wfx_fppo_status | nvarchar(max) | hash |  |
| 43 | WFXSyncMessage | nvarchar(4000) | NULL | wfx_sync_message | nvarchar(4000) | hash |  |
| 44 | ArticleCode | nvarchar(100) | NULL | article_code | nvarchar(100) | hash |  |
| 45 | ArticleName | nvarchar(500) | NULL | article_name | nvarchar(500) | hash |  |
| 46 | Buyer | nvarchar(500) | NULL | buyer | nvarchar(500) | hash |  |
| 47 | UOM | nvarchar(100) | NULL | uom | nvarchar(100) | hash |  |
| 48 | WFXArticleId | decimal | NULL | wfx_article_id | decimal | hash |  |
| 49 | PPOSynced | bit | NOT NULL | ppo_synced | bit | hash |  |
| 50 | WFXFPONum | nvarchar(max) | NULL | wfx_fpo_num | nvarchar(max) | hash |  |
| 51 | WFXFPPONum | nvarchar(max) | NULL | wfx_fppo_num | nvarchar(max) | hash |  |
| 52 | WFXProcessId | decimal | NULL | wfx_process_id | decimal | hash |  |
| 53 | Remark | nvarchar(max) | NULL | remark | nvarchar(max) | hash |  |
| 54 | FPPOType | tinyint | NOT NULL | fppo_type | tinyint | hash |  |
| 55 | WfxFPPOId | decimal | NULL | wfx_fppo_id | decimal | hash |  |
| 56 | InputConsumption | decimal | NULL | input_consumption | decimal | hash |  |
| 57 | RevertConversionFactor | decimal | NULL | revert_conversion_factor | decimal | hash |  |
| 58 | DyeingLot | nvarchar(250) | NULL | dyeing_lot | nvarchar(250) | hash |  |
| 59 | SyncWithoutMainProcess | bit | NULL | sync_without_main_process | bit | hash |  |
| 60 | ReProcessType | nvarchar(20) | NOT NULL | re_process_type | nvarchar(20) | hash |  |
| 61 | ShadeDepth | nvarchar(250) | NULL | shade_depth | nvarchar(250) | hash |  |
| 62 | Status | nvarchar(250) | NULL | status | nvarchar(250) | hash |  |
| 1001 |  |  | NOT NULL | _hash | binary(32) | tech | HASHBYTES('SHA2_256', CONCAT_WS('\|', <cột hash>)). so sánh phiên bản |
| 1002 |  |  | NOT NULL | _op | char(1) | tech | S init · I thêm · U đổi · D biến mất |
| 1003 |  |  | NOT NULL | _valid_from | datetime2(0) | tech | thời điểm snapshot (audit.snapshot_log.started_at). partition RANGE theo tháng |
| 1004 |  |  | NULL | _valid_to | datetime2(0) | tech | NULL khi hiện hành; = _valid_from của phiên bản sau |
| 1005 |  |  | NOT NULL | _is_current | bit | tech | 1 phiên bản hiện hành (kể cả op D cho tới khi xuất hiện lại). filtered index |
| 1006 |  |  | NOT NULL | _snapshot_id | char(13) | tech | yyyyMMddHHmm + mode (D/I/B). khoá lineage |
| 1007 |  |  | NULL | _src_created_at | datetime2(0) | tech | CreatedDate của nguồn. loại khỏi hash |
| 1008 |  |  | NULL | _src_modified_at | datetime2(0) | tech | ModifiedDate của nguồn. loại khỏi hash |

## bronze.fppo_recipe_linked
*Nguồn TCPlanning.dbo.FPPORecipeLinked · nhóm P · 74.637 dòng*

| Thuộc tính | Giá trị |
|---|---|
| Tầng | bronze |
| Linked server | SRC |
| Database | LoomlineDW |
| DB nguồn | TCPlanning |
| Schema | bronze |
| Schema nguồn | dbo |
| Bảng | fppo_recipe_linked |
| Bảng nguồn | FPPORecipeLinked |
| Schema land | land |
| Materialization | table, partition RANGE theo tháng _valid_from; filtered index (khoá) WHERE _is_current = 1 |
| Grain | 1 dòng / (khoá tự nhiên, phiên bản) |
| Nhóm | P kế hoạch |
| Kiểu SCD | Type 2 + op D (xoá logic) |
| Số dòng 09/09/2026 | 74637 |
| Khoá tự nhiên | Id |
| Cách nguồn ghi | Insert; IsActive = 0 khi gắn nhầm |
| Cột OC cho scope | SummaryOCNo |
| Phát hiện xoá | Op D khi khoá biến mất trong scope |
| Ba luồng | Init: land trọn, op S · Daily: land theo scope OC (−90/+180 ngày giao) · Backfill: theo scope OC của tháng giao |
| Ghi chú | WFXSyncedDate là UTC (+7h) |
| Tuần làm | Tuần 2 |

**Cột (32)**

| STT | Cột nguồn | Kiểu nguồn | Null | Cột bronze | Kiểu bronze | Vai trò | Ghi chú |
|---|---|---|---|---|---|---|---|
| 1 | Id | int | NOT NULL | id | int | key | Id làm khoá vì bảng không xoá-ghi-lại theo khoá nghiệp vụ |
| 2 | SummaryOCNo | nvarchar(100) | NULL | summary_oc_no | nvarchar(100) | hash |  |
| 3 | WFXFPPONum | nvarchar(max) | NULL | wfx_fppo_num | nvarchar(max) | hash |  |
| 4 | DyeingLot | nvarchar(250) | NULL | dyeing_lot | nvarchar(250) | hash |  |
| 5 | JobOrderNo | nvarchar(250) | NULL | job_order_no | nvarchar(250) | hash |  |
| 6 | BatchNo | nvarchar(250) | NULL | batch_no | nvarchar(250) | hash |  |
| 7 | MachineNo | nvarchar(100) | NULL | machine_no | nvarchar(100) | hash |  |
| 8 | ArticleCode | nvarchar(100) | NULL | article_code | nvarchar(100) | hash |  |
| 9 | ArticleName | nvarchar(500) | NULL | article_name | nvarchar(500) | hash |  |
| 10 | UOM | nvarchar(100) | NULL | uom | nvarchar(100) | hash |  |
| 11 | ColorCode | nvarchar(250) | NULL | color_code | nvarchar(250) | hash |  |
| 12 | ColorName | nvarchar(250) | NULL | color_name | nvarchar(250) | hash |  |
| 13 | SizeCode | nvarchar(250) | NULL | size_code | nvarchar(250) | hash |  |
| 14 | WFXRecipeCode | nvarchar(500) | NULL | wfx_recipe_code | nvarchar(500) | hash |  |
| 15 | IsActive | bit | NOT NULL | is_active | bit | hash |  |
| 16 | CreatedDate | datetime | NULL | created_date | datetime | audit | → _src_created_at / _src_modified_at |
| 17 | ModifiedDate | datetime | NULL | modified_date | datetime | audit | → _src_created_at / _src_modified_at |
| 18 | CreatedUserId | uniqueidentifier | NULL | created_user_id | uniqueidentifier | audit |  |
| 19 | ModifiedUserId | uniqueidentifier | NULL | modified_user_id | uniqueidentifier | audit |  |
| 20 | RecipeSite | nvarchar(500) | NULL | recipe_site | nvarchar(500) | hash |  |
| 21 | WFXRecipeId | int | NOT NULL | wfx_recipe_id | int | hash |  |
| 22 | WFXSynced | bit | NULL | wfx_synced | bit | hash |  |
| 23 | WFXSyncedDate | datetime2 | NULL | wfx_synced_date | datetime2 | hash |  |
| 24 | RecipeName | nvarchar(500) | NULL | recipe_name | nvarchar(500) | hash |  |
| 1001 |  |  | NOT NULL | _hash | binary(32) | tech | HASHBYTES('SHA2_256', CONCAT_WS('\|', <cột hash>)). so sánh phiên bản |
| 1002 |  |  | NOT NULL | _op | char(1) | tech | S init · I thêm · U đổi · D biến mất |
| 1003 |  |  | NOT NULL | _valid_from | datetime2(0) | tech | thời điểm snapshot (audit.snapshot_log.started_at). partition RANGE theo tháng |
| 1004 |  |  | NULL | _valid_to | datetime2(0) | tech | NULL khi hiện hành; = _valid_from của phiên bản sau |
| 1005 |  |  | NOT NULL | _is_current | bit | tech | 1 phiên bản hiện hành (kể cả op D cho tới khi xuất hiện lại). filtered index |
| 1006 |  |  | NOT NULL | _snapshot_id | char(13) | tech | yyyyMMddHHmm + mode (D/I/B). khoá lineage |
| 1007 |  |  | NULL | _src_created_at | datetime2(0) | tech | CreatedDate của nguồn. loại khỏi hash |
| 1008 |  |  | NULL | _src_modified_at | datetime2(0) | tech | ModifiedDate của nguồn. loại khỏi hash |

## bronze.strip_factory
*Nguồn TCPlanning.dbo.StripFactory · nhóm P · 72.213 dòng*

| Thuộc tính | Giá trị |
|---|---|
| Tầng | bronze |
| Linked server | SRC |
| Database | LoomlineDW |
| DB nguồn | TCPlanning |
| Schema | bronze |
| Schema nguồn | dbo |
| Bảng | strip_factory |
| Bảng nguồn | StripFactory |
| Schema land | land |
| Materialization | table, partition RANGE theo tháng _valid_from; filtered index (khoá) WHERE _is_current = 1 |
| Grain | 1 dòng / (khoá tự nhiên, phiên bản) |
| Nhóm | P kế hoạch |
| Kiểu SCD | Type 2 + op D (xoá logic) |
| Số dòng 09/09/2026 | 72213 |
| Khoá tự nhiên | Id |
| Cách nguồn ghi | Update |
| Cột OC cho scope | (qua PORId) |
| Phát hiện xoá | Op D khi khoá biến mất trong scope |
| Ba luồng | Init: land trọn, op S · Daily: land theo scope OC (−90/+180 ngày giao) · Backfill: theo scope OC của tháng giao |
| Tuần làm | Tuần 2 |

**Cột (27)**

| STT | Cột nguồn | Kiểu nguồn | Null | Cột bronze | Kiểu bronze | Vai trò | Ghi chú |
|---|---|---|---|---|---|---|---|
| 1 | Id | int | NOT NULL | id | int | key | Id làm khoá vì bảng không xoá-ghi-lại theo khoá nghiệp vụ |
| 2 | PlanningGroupFactoryId | int | NOT NULL | planning_group_factory_id | int | hash |  |
| 3 | PORId | int | NOT NULL | por_id | int | hash |  |
| 4 | Quantity | decimal | NOT NULL | quantity | decimal | hash |  |
| 5 | StartDate | datetime | NULL | start_date | datetime | hash |  |
| 6 | EndDate | datetime | NULL | end_date | datetime | hash |  |
| 7 | IsPlanning | bit | NOT NULL | is_planning | bit | hash |  |
| 8 | IsAllocated | bit | NOT NULL | is_allocated | bit | hash |  |
| 10 | IsActive | bit | NOT NULL | is_active | bit | hash |  |
| 11 | CreatedDate | datetime | NULL | created_date | datetime | audit | → _src_created_at / _src_modified_at |
| 12 | ModifiedDate | datetime | NULL | modified_date | datetime | audit | → _src_created_at / _src_modified_at |
| 13 | CreatedUserId | uniqueidentifier | NULL | created_user_id | uniqueidentifier | audit |  |
| 14 | ModifiedUserId | uniqueidentifier | NULL | modified_user_id | uniqueidentifier | audit |  |
| 15 | IsSplitBatch | bit | NOT NULL | is_split_batch | bit | hash |  |
| 16 | RemainingQuantity | decimal | NOT NULL | remaining_quantity | decimal | hash |  |
| 17 | OriginQuantity | decimal | NOT NULL | origin_quantity | decimal | hash |  |
| 18 | FactoryId | int | NULL | factory_id | int | hash |  |
| 19 | PlanningGroupId | int | NULL | planning_group_id | int | hash |  |
| 20 | FixedOriginQuantity | decimal | NOT NULL | fixed_origin_quantity | decimal | hash |  |
| 1001 |  |  | NOT NULL | _hash | binary(32) | tech | HASHBYTES('SHA2_256', CONCAT_WS('\|', <cột hash>)). so sánh phiên bản |
| 1002 |  |  | NOT NULL | _op | char(1) | tech | S init · I thêm · U đổi · D biến mất |
| 1003 |  |  | NOT NULL | _valid_from | datetime2(0) | tech | thời điểm snapshot (audit.snapshot_log.started_at). partition RANGE theo tháng |
| 1004 |  |  | NULL | _valid_to | datetime2(0) | tech | NULL khi hiện hành; = _valid_from của phiên bản sau |
| 1005 |  |  | NOT NULL | _is_current | bit | tech | 1 phiên bản hiện hành (kể cả op D cho tới khi xuất hiện lại). filtered index |
| 1006 |  |  | NOT NULL | _snapshot_id | char(13) | tech | yyyyMMddHHmm + mode (D/I/B). khoá lineage |
| 1007 |  |  | NULL | _src_created_at | datetime2(0) | tech | CreatedDate của nguồn. loại khỏi hash |
| 1008 |  |  | NULL | _src_modified_at | datetime2(0) | tech | ModifiedDate của nguồn. loại khỏi hash |

## bronze.strip_factory_detail
*Nguồn TCPlanning.dbo.StripFactoryDetail · nhóm P · 546.609 dòng*

| Thuộc tính | Giá trị |
|---|---|
| Tầng | bronze |
| Linked server | SRC |
| Database | LoomlineDW |
| DB nguồn | TCPlanning |
| Schema | bronze |
| Schema nguồn | dbo |
| Bảng | strip_factory_detail |
| Bảng nguồn | StripFactoryDetail |
| Schema land | land |
| Materialization | table, partition RANGE theo tháng _valid_from; filtered index (khoá) WHERE _is_current = 1 |
| Grain | 1 dòng / (khoá tự nhiên, phiên bản) |
| Nhóm | P kế hoạch |
| Kiểu SCD | Type 2 + op D (xoá logic) |
| Số dòng 09/09/2026 | 546609 |
| Khoá tự nhiên | Id |
| Cách nguồn ghi | Update |
| Cột OC cho scope | OCNo |
| Phát hiện xoá | Op D khi khoá biến mất trong scope |
| Ba luồng | Init: land trọn, op S · Daily: land theo scope OC (−90/+180 ngày giao) · Backfill: theo scope OC của tháng giao |
| Tuần làm | Tuần 2 |

**Cột (37)**

| STT | Cột nguồn | Kiểu nguồn | Null | Cột bronze | Kiểu bronze | Vai trò | Ghi chú |
|---|---|---|---|---|---|---|---|
| 1 | Id | int | NOT NULL | id | int | key | Id làm khoá vì bảng không xoá-ghi-lại theo khoá nghiệp vụ |
| 2 | PorDetailId | int | NOT NULL | por_detail_id | int | hash |  |
| 3 | Color | nvarchar(200) | NULL | color | nvarchar(200) | hash |  |
| 4 | UOM | nvarchar(200) | NULL | uom | nvarchar(200) | hash |  |
| 5 | RemainingQuantity | decimal | NOT NULL | remaining_quantity | decimal | hash |  |
| 10 | StripFactoryId | int | NOT NULL | strip_factory_id | int | hash |  |
| 11 | IsActive | bit | NOT NULL | is_active | bit | hash |  |
| 12 | CreatedDate | datetime | NULL | created_date | datetime | audit | → _src_created_at / _src_modified_at |
| 13 | ModifiedDate | datetime | NULL | modified_date | datetime | audit | → _src_created_at / _src_modified_at |
| 14 | CreatedUserId | uniqueidentifier | NULL | created_user_id | uniqueidentifier | audit |  |
| 15 | ModifiedUserId | uniqueidentifier | NULL | modified_user_id | uniqueidentifier | audit |  |
| 16 | Quantity | decimal | NOT NULL | quantity | decimal | hash |  |
| 17 | Size | nvarchar(200) | NULL | size | nvarchar(200) | hash |  |
| 18 | TypePORDetail | tinyint | NULL | type_por_detail | tinyint | hash |  |
| 19 | ArticleCode | nvarchar(200) | NULL | article_code | nvarchar(200) | hash |  |
| 20 | ArticleName | nvarchar(200) | NULL | article_name | nvarchar(200) | hash |  |
| 21 | ColorCode | nvarchar(200) | NULL | color_code | nvarchar(200) | hash |  |
| 22 | ConversionUOM | decimal | NULL | conversion_uom | decimal | hash |  |
| 24 | OCNo | nvarchar(200) | NULL | oc_no | nvarchar(200) | hash |  |
| 25 | ConversionTime | decimal | NULL | conversion_time | decimal | hash |  |
| 26 | PORNo | nvarchar(200) | NULL | por_no | nvarchar(200) | hash |  |
| 27 | SecondaryUOM | nvarchar(200) | NULL | secondary_uom | nvarchar(200) | hash |  |
| 28 | OriginQuantity | decimal | NOT NULL | origin_quantity | decimal | hash |  |
| 29 | BOMId | int | NULL | bom_id | int | hash |  |
| 31 | DyeingLot | nvarchar(200) | NULL | dyeing_lot | nvarchar(200) | hash |  |
| 32 | DyeingLotId | int | NULL | dyeing_lot_id | int | hash |  |
| 33 | DeliveryDate | datetime | NULL | delivery_date | datetime | hash |  |
| 34 | RootStripFactoryDetailId | int | NULL | root_strip_factory_detail_id | int | hash |  |
| 35 | FixedOriginQuantity | decimal | NOT NULL | fixed_origin_quantity | decimal | hash |  |
| 1001 |  |  | NOT NULL | _hash | binary(32) | tech | HASHBYTES('SHA2_256', CONCAT_WS('\|', <cột hash>)). so sánh phiên bản |
| 1002 |  |  | NOT NULL | _op | char(1) | tech | S init · I thêm · U đổi · D biến mất |
| 1003 |  |  | NOT NULL | _valid_from | datetime2(0) | tech | thời điểm snapshot (audit.snapshot_log.started_at). partition RANGE theo tháng |
| 1004 |  |  | NULL | _valid_to | datetime2(0) | tech | NULL khi hiện hành; = _valid_from của phiên bản sau |
| 1005 |  |  | NOT NULL | _is_current | bit | tech | 1 phiên bản hiện hành (kể cả op D cho tới khi xuất hiện lại). filtered index |
| 1006 |  |  | NOT NULL | _snapshot_id | char(13) | tech | yyyyMMddHHmm + mode (D/I/B). khoá lineage |
| 1007 |  |  | NULL | _src_created_at | datetime2(0) | tech | CreatedDate của nguồn. loại khỏi hash |
| 1008 |  |  | NULL | _src_modified_at | datetime2(0) | tech | ModifiedDate của nguồn. loại khỏi hash |

## bronze.bom_data
*Nguồn TCIED.dbo.BOMData · nhóm P · 63.279 dòng*

| Thuộc tính | Giá trị |
|---|---|
| Tầng | bronze |
| Linked server | SRC |
| Database | LoomlineDW |
| DB nguồn | TCIED |
| Schema | bronze |
| Schema nguồn | dbo |
| Bảng | bom_data |
| Bảng nguồn | BOMData |
| Schema land | land |
| Materialization | table, partition RANGE theo tháng _valid_from; filtered index (khoá) WHERE _is_current = 1 |
| Grain | 1 dòng / (khoá tự nhiên, phiên bản) |
| Nhóm | P kế hoạch |
| Kiểu SCD | Type 2 + op D (xoá logic) |
| Số dòng 09/09/2026 | 63279 |
| Khoá tự nhiên | Id |
| Cách nguồn ghi | Xoá + AddRange mỗi sync BOM |
| Cột OC cho scope | — (land trọn) |
| Phát hiện xoá | Op D khi khoá biến mất trong scope |
| Ba luồng | Init: land trọn, op S · Daily: land theo scope OC (−90/+180 ngày giao) · Backfill: theo scope OC của tháng giao |
| Ghi chú | WFXBOMId không duy nhất: nhiều phiên bản BOM |
| Tuần làm | Tuần 2 |

**Cột (38)**

| STT | Cột nguồn | Kiểu nguồn | Null | Cột bronze | Kiểu bronze | Vai trò | Ghi chú |
|---|---|---|---|---|---|---|---|
| 1 | Id | int | NOT NULL | id | int | key | Id làm khoá vì bảng không xoá-ghi-lại theo khoá nghiệp vụ |
| 2 | RequestId | int | NULL | request_id | int | hash |  |
| 3 | WFXArticleId | decimal | NULL | wfx_article_id | decimal | hash |  |
| 4 | WFXArticleCode | nvarchar(max) | NULL | wfx_article_code | nvarchar(max) | hash |  |
| 5 | WFXArticleName | nvarchar(max) | NULL | wfx_article_name | nvarchar(max) | hash |  |
| 6 | AsonDate | datetime2 | NULL | ason_date | datetime2 | hash |  |
| 7 | IEDId | int | NULL | ied_id | int | hash |  |
| 8 | IEDType | varchar(10) | NULL | ied_type | varchar(10) | hash |  |
| 9 | WFXBOMId | int | NULL | wfx_bom_id | int | hash |  |
| 10 | IsActive | bit | NOT NULL | is_active | bit | hash |  |
| 11 | CreatedDate | datetime | NULL | created_date | datetime | audit | → _src_created_at / _src_modified_at |
| 12 | ModifiedDate | datetime | NULL | modified_date | datetime | audit | → _src_created_at / _src_modified_at |
| 13 | CreatedUserId | uniqueidentifier | NULL | created_user_id | uniqueidentifier | audit |  |
| 14 | ModifiedUserId | uniqueidentifier | NULL | modified_user_id | uniqueidentifier | audit |  |
| 15 | RequestArticleOutputId | int | NULL | request_article_output_id | int | hash |  |
| 16 | Status | int | NULL | status | int | hash |  |
| 17 | TransferDate | datetime2 | NULL | transfer_date | datetime2 | hash |  |
| 18 | TransferMessage | nvarchar(4000) | NULL | transfer_message | nvarchar(4000) | hash |  |
| 19 | RecipeInternalId | int | NULL | recipe_internal_id | int | hash |  |
| 20 | RecipeWFXColorId | decimal | NULL | recipe_wfx_color_id | decimal | hash |  |
| 21 | RecipeWFXId | int | NULL | recipe_wfx_id | int | hash |  |
| 22 | LinkedBOMId | int | NULL | linked_bom_id | int | hash |  |
| 23 | BOMDescription | nvarchar(4000) | NULL | bom_description | nvarchar(4000) | hash |  |
| 24 | BOMNo | nvarchar(250) | NULL | bom_no | nvarchar(250) | hash |  |
| 25 | Currency_Code | nvarchar(100) | NULL | currency_code | nvarchar(100) | hash |  |
| 26 | ExpectedOrderProductColor_Id | decimal | NULL | expectedorderproductcolor_id | decimal | hash |  |
| 27 | ExpectedOrderQty | decimal | NULL | expected_order_qty | decimal | hash |  |
| 28 | Color | nvarchar(200) | NULL | color | nvarchar(200) | hash |  |
| 29 | WFXColorId | decimal | NULL | wfx_color_id | decimal | hash |  |
| 30 | ColorTone | nvarchar(250) | NULL | color_tone | nvarchar(250) | hash |  |
| 1001 |  |  | NOT NULL | _hash | binary(32) | tech | HASHBYTES('SHA2_256', CONCAT_WS('\|', <cột hash>)). so sánh phiên bản |
| 1002 |  |  | NOT NULL | _op | char(1) | tech | S init · I thêm · U đổi · D biến mất |
| 1003 |  |  | NOT NULL | _valid_from | datetime2(0) | tech | thời điểm snapshot (audit.snapshot_log.started_at). partition RANGE theo tháng |
| 1004 |  |  | NULL | _valid_to | datetime2(0) | tech | NULL khi hiện hành; = _valid_from của phiên bản sau |
| 1005 |  |  | NOT NULL | _is_current | bit | tech | 1 phiên bản hiện hành (kể cả op D cho tới khi xuất hiện lại). filtered index |
| 1006 |  |  | NOT NULL | _snapshot_id | char(13) | tech | yyyyMMddHHmm + mode (D/I/B). khoá lineage |
| 1007 |  |  | NULL | _src_created_at | datetime2(0) | tech | CreatedDate của nguồn. loại khỏi hash |
| 1008 |  |  | NULL | _src_modified_at | datetime2(0) | tech | ModifiedDate của nguồn. loại khỏi hash |

## bronze.bom_process
*Nguồn TCIED.dbo.BOMProcess · nhóm P · 130.779 dòng*

| Thuộc tính | Giá trị |
|---|---|
| Tầng | bronze |
| Linked server | SRC |
| Database | LoomlineDW |
| DB nguồn | TCIED |
| Schema | bronze |
| Schema nguồn | dbo |
| Bảng | bom_process |
| Bảng nguồn | BOMProcess |
| Schema land | land |
| Materialization | table, partition RANGE theo tháng _valid_from; filtered index (khoá) WHERE _is_current = 1 |
| Grain | 1 dòng / (khoá tự nhiên, phiên bản) |
| Nhóm | P kế hoạch |
| Kiểu SCD | Type 2 + op D (xoá logic) |
| Số dòng 09/09/2026 | 130779 |
| Khoá tự nhiên | BOMDataId, ProcessId, Sequence |
| Cách nguồn ghi | Xoá + AddRange |
| Cột OC cho scope | — (land trọn) |
| Phát hiện xoá | Op D khi khoá biến mất trong scope |
| Ba luồng | Init: land trọn, op S · Daily: land theo scope OC (−90/+180 ngày giao) · Backfill: theo scope OC của tháng giao |
| Tuần làm | Tuần 2 |

**Cột (19)**

| STT | Cột nguồn | Kiểu nguồn | Null | Cột bronze | Kiểu bronze | Vai trò | Ghi chú |
|---|---|---|---|---|---|---|---|
| 1 | Id | int | NOT NULL | id | int | surrogate | Id nguồn có thể đổi khi phát hành lại; không so sánh |
| 2 | BOMDataId | int | NOT NULL | bom_data_id | int | key |  |
| 3 | ProcessId | decimal | NOT NULL | process_id | decimal | key |  |
| 4 | Sequence | int | NOT NULL | sequence | int | key |  |
| 5 | Ouputitem | nvarchar(250) | NULL | ouputitem | nvarchar(250) | hash |  |
| 6 | AfterProcessId | decimal | NULL | after_process_id | decimal | hash |  |
| 7 | IsActive | bit | NOT NULL | is_active | bit | hash |  |
| 8 | CreatedDate | datetime | NULL | created_date | datetime | audit | → _src_created_at / _src_modified_at |
| 9 | ModifiedDate | datetime | NULL | modified_date | datetime | audit | → _src_created_at / _src_modified_at |
| 10 | CreatedUserId | uniqueidentifier | NULL | created_user_id | uniqueidentifier | audit |  |
| 11 | ModifiedUserId | uniqueidentifier | NULL | modified_user_id | uniqueidentifier | audit |  |
| 1001 |  |  | NOT NULL | _hash | binary(32) | tech | HASHBYTES('SHA2_256', CONCAT_WS('\|', <cột hash>)). so sánh phiên bản |
| 1002 |  |  | NOT NULL | _op | char(1) | tech | S init · I thêm · U đổi · D biến mất |
| 1003 |  |  | NOT NULL | _valid_from | datetime2(0) | tech | thời điểm snapshot (audit.snapshot_log.started_at). partition RANGE theo tháng |
| 1004 |  |  | NULL | _valid_to | datetime2(0) | tech | NULL khi hiện hành; = _valid_from của phiên bản sau |
| 1005 |  |  | NOT NULL | _is_current | bit | tech | 1 phiên bản hiện hành (kể cả op D cho tới khi xuất hiện lại). filtered index |
| 1006 |  |  | NOT NULL | _snapshot_id | char(13) | tech | yyyyMMddHHmm + mode (D/I/B). khoá lineage |
| 1007 |  |  | NULL | _src_created_at | datetime2(0) | tech | CreatedDate của nguồn. loại khỏi hash |
| 1008 |  |  | NULL | _src_modified_at | datetime2(0) | tech | ModifiedDate của nguồn. loại khỏi hash |
