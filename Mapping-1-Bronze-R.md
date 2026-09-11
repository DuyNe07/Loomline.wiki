> Nguồn: `Loomline_Mapping_1_Bronze.xlsx` (cập nhật 10/09/2026) · cột công thức đếm/ghép tên của file Excel được bỏ · định danh đã mask · xem [[Home]]

# Bronze · nhóm R (tham chiếu)

← [[Mapping-1-Bronze]]

## bronze.article
*Nguồn TCMaster.dbo.Article · nhóm R · 92.915 dòng*

| Thuộc tính | Giá trị |
|---|---|
| Tầng | bronze |
| Linked server | SRC |
| Database | LoomlineDW |
| DB nguồn | TCMaster |
| Schema | bronze |
| Schema nguồn | dbo |
| Bảng | article |
| Bảng nguồn | Article |
| Schema land | land |
| Materialization | table, partition RANGE theo tháng _valid_from; filtered index (khoá) WHERE _is_current = 1 |
| Grain | 1 dòng / (khoá tự nhiên, phiên bản) |
| Nhóm | R tham chiếu |
| Kiểu SCD | Type 2 + op D (xoá logic) |
| Số dòng 09/09/2026 | 92915 |
| Khoá tự nhiên | Id |
| Cách nguồn ghi | Upsert từ WFX; master, không xoá-ghi-lại |
| Cột OC cho scope | — (land trọn) |
| Phát hiện xoá | Op D khi khoá biến mất trong scope |
| Ba luồng | Init: land trọn, op S · Daily: land trọn + diff · Backfill: không land lại |
| Ghi chú | Id ổn định; ArticleCode có thể trùng phiên bản |
| Tuần làm | Tuần 2 |

**Cột (65)**

| STT | Cột nguồn | Kiểu nguồn | Null | Cột bronze | Kiểu bronze | Vai trò | Ghi chú |
|---|---|---|---|---|---|---|---|
| 1 | Id | int | NOT NULL | id | int | key | Id làm khoá vì bảng không xoá-ghi-lại theo khoá nghiệp vụ |
| 2 | WFXArticleId | decimal | NOT NULL | wfx_article_id | decimal | hash |  |
| 3 | Category | nvarchar(200) | NULL | category | nvarchar(200) | hash |  |
| 4 | MaterialType | nvarchar(200) | NULL | material_type | nvarchar(200) | hash |  |
| 5 | ArticleCode | nvarchar(200) | NULL | article_code | nvarchar(200) | hash |  |
| 6 | ArticleName | nvarchar(500) | NULL | article_name | nvarchar(500) | hash |  |
| 7 | ArticleDesc | nvarchar(500) | NULL | article_desc | nvarchar(500) | hash |  |
| 8 | ProductGroup | nvarchar(200) | NULL | product_group | nvarchar(200) | hash |  |
| 9 | ProductSubCategory | nvarchar(200) | NULL | product_sub_category | nvarchar(200) | hash |  |
| 10 | FabricMaterial | nvarchar(500) | NULL | fabric_material | nvarchar(500) | hash |  |
| 11 | OurContact | nvarchar(500) | NULL | our_contact | nvarchar(500) | hash |  |
| 12 | PurchaseUOM | nvarchar(500) | NULL | purchase_uom | nvarchar(500) | hash |  |
| 13 | StoringUOM | nvarchar(500) | NULL | storing_uom | nvarchar(500) | hash |  |
| 14 | DivisionName | nvarchar(500) | NULL | division_name | nvarchar(500) | hash |  |
| 15 | ConsumptionUOM | nvarchar(500) | NULL | consumption_uom | nvarchar(500) | hash |  |
| 16 | ColorCard | nvarchar(500) | NULL | color_card | nvarchar(500) | hash |  |
| 17 | SizeWidthRange | nvarchar(500) | NULL | size_width_range | nvarchar(500) | hash |  |
| 18 | MinimumQty | decimal | NULL | minimum_qty | decimal | hash |  |
| 19 | MaximumQty | decimal | NULL | maximum_qty | decimal | hash |  |
| 20 | Buyer | nvarchar(500) | NULL | buyer | nvarchar(500) | hash |  |
| 21 | RestrictedItem | nvarchar(500) | NULL | restricted_item | nvarchar(500) | hash |  |
| 22 | Supplier | nvarchar(500) | NULL | supplier | nvarchar(500) | hash |  |
| 23 | Brand | nvarchar(500) | NULL | brand | nvarchar(500) | hash |  |
| 24 | BuyingPrice | decimal | NULL | buying_price | decimal | hash |  |
| 25 | BuyingCurrencyCode | nvarchar(500) | NULL | buying_currency_code | nvarchar(500) | hash |  |
| 26 | PricePer | nvarchar(500) | NULL | price_per | nvarchar(500) | hash |  |
| 27 | PerSizeCons | nvarchar(500) | NULL | per_size_cons | nvarchar(500) | hash |  |
| 28 | OrderQtyMultiple | decimal | NULL | order_qty_multiple | decimal | hash |  |
| 29 | Season | nvarchar(500) | NULL | season | nvarchar(500) | hash |  |
| 30 | BuyerStyleRef | nvarchar(500) | NULL | buyer_style_ref | nvarchar(500) | hash |  |
| 31 | Gender | nvarchar(100) | NULL | gender | nvarchar(100) | hash |  |
| 32 | ColorDefinition | nvarchar(500) | NULL | color_definition | nvarchar(500) | hash |  |
| 33 | SAM | decimal | NULL | sam | decimal | hash |  |
| 34 | SellingPrice | decimal | NULL | selling_price | decimal | hash |  |
| 35 | SellingPriceCurrency | nvarchar(500) | NULL | selling_price_currency | nvarchar(500) | hash |  |
| 36 | BuyerDepartmentName | nvarchar(500) | NULL | buyer_department_name | nvarchar(500) | hash |  |
| 37 | HSCode | nvarchar(500) | NULL | hs_code | nvarchar(500) | hash |  |
| 38 | StyleType | nvarchar(500) | NULL | style_type | nvarchar(500) | hash |  |
| 39 | Reference | nvarchar(500) | NULL | reference | nvarchar(500) | hash |  |
| 40 | ModelNo | nvarchar(500) | NULL | model_no | nvarchar(500) | hash |  |
| 41 | MYear | nvarchar(500) | NULL | m_year | nvarchar(500) | hash |  |
| 42 | PackingTypeName | nvarchar(500) | NULL | packing_type_name | nvarchar(500) | hash |  |
| 43 | StockTypeName | nvarchar(500) | NULL | stock_type_name | nvarchar(500) | hash |  |
| 44 | ReOrderLevel | decimal | NULL | re_order_level | decimal | hash |  |
| 45 | MinimumOrderQty | decimal | NULL | minimum_order_qty | decimal | hash |  |
| 46 | RequirementMultiple | decimal | NULL | requirement_multiple | decimal | hash |  |
| 47 | UseForIED | bit | NOT NULL | use_for_ied | bit | hash |  |
| 48 | IsActive | bit | NOT NULL | is_active | bit | hash |  |
| 49 | CreatedDate | datetime | NULL | created_date | datetime | audit | → _src_created_at / _src_modified_at |
| 50 | ModifiedDate | datetime | NULL | modified_date | datetime | audit | → _src_created_at / _src_modified_at |
| 51 | CreatedUserId | uniqueidentifier | NULL | created_user_id | uniqueidentifier | audit |  |
| 52 | ModifiedUserId | uniqueidentifier | NULL | modified_user_id | uniqueidentifier | audit |  |
| 53 | ServiceCode | nvarchar(200) | NULL | service_code | nvarchar(200) | hash |  |
| 54 | ServiceName | nvarchar(500) | NULL | service_name | nvarchar(500) | hash |  |
| 55 | WFXCreatedOn | datetime2 | NULL | wfx_created_on | datetime2 | hash |  |
| 56 | WFXModifiedOn | datetime2 | NULL | wfx_modified_on | datetime2 | hash |  |
| 57 | Deleted | bit | NOT NULL | deleted | bit | hash |  |
| 1001 |  |  | NOT NULL | _hash | binary(32) | tech | HASHBYTES('SHA2_256', CONCAT_WS('\|', <cột hash>)). so sánh phiên bản |
| 1002 |  |  | NOT NULL | _op | char(1) | tech | S init · I thêm · U đổi · D biến mất |
| 1003 |  |  | NOT NULL | _valid_from | datetime2(0) | tech | thời điểm snapshot (audit.snapshot_log.started_at). partition RANGE theo tháng |
| 1004 |  |  | NULL | _valid_to | datetime2(0) | tech | NULL khi hiện hành; = _valid_from của phiên bản sau |
| 1005 |  |  | NOT NULL | _is_current | bit | tech | 1 phiên bản hiện hành (kể cả op D cho tới khi xuất hiện lại). filtered index |
| 1006 |  |  | NOT NULL | _snapshot_id | char(13) | tech | yyyyMMddHHmm + mode (D/I/B). khoá lineage |
| 1007 |  |  | NULL | _src_created_at | datetime2(0) | tech | CreatedDate của nguồn. loại khỏi hash |
| 1008 |  |  | NULL | _src_modified_at | datetime2(0) | tech | ModifiedDate của nguồn. loại khỏi hash |

## bronze.article_base_colors
*Nguồn TCMaster.dbo.ArticleBaseColors · nhóm R · 226.854 dòng*

| Thuộc tính | Giá trị |
|---|---|
| Tầng | bronze |
| Linked server | SRC |
| Database | LoomlineDW |
| DB nguồn | TCMaster |
| Schema | bronze |
| Schema nguồn | dbo |
| Bảng | article_base_colors |
| Bảng nguồn | ArticleBaseColors |
| Schema land | land |
| Materialization | table, partition RANGE theo tháng _valid_from; filtered index (khoá) WHERE _is_current = 1 |
| Grain | 1 dòng / (khoá tự nhiên, phiên bản) |
| Nhóm | R tham chiếu |
| Kiểu SCD | Type 2 + op D (xoá logic) |
| Số dòng 09/09/2026 | 226854 |
| Khoá tự nhiên | Id |
| Cách nguồn ghi | Upsert |
| Cột OC cho scope | — (land trọn) |
| Phát hiện xoá | Op D khi khoá biến mất trong scope |
| Ba luồng | Init: land trọn, op S · Daily: land trọn + diff · Backfill: không land lại |
| Tuần làm | Tuần 2 |

**Cột (18)**

| STT | Cột nguồn | Kiểu nguồn | Null | Cột bronze | Kiểu bronze | Vai trò | Ghi chú |
|---|---|---|---|---|---|---|---|
| 1 | Id | int | NOT NULL | id | int | key | Id làm khoá vì bảng không xoá-ghi-lại theo khoá nghiệp vụ |
| 2 | ArticleId | int | NOT NULL | article_id | int | hash |  |
| 3 | WFXColorId | decimal | NULL | wfx_color_id | decimal | hash |  |
| 4 | ColorCode | nvarchar(500) | NULL | color_code | nvarchar(500) | hash |  |
| 5 | ColorName | nvarchar(500) | NULL | color_name | nvarchar(500) | hash |  |
| 6 | IsActive | bit | NOT NULL | is_active | bit | hash |  |
| 7 | CreatedDate | datetime2 | NULL | created_date | datetime2 | audit | → _src_created_at / _src_modified_at |
| 8 | ModifiedDate | datetime2 | NULL | modified_date | datetime2 | audit | → _src_created_at / _src_modified_at |
| 9 | CreatedUserId | uniqueidentifier | NULL | created_user_id | uniqueidentifier | audit |  |
| 10 | ModifiedUserId | uniqueidentifier | NULL | modified_user_id | uniqueidentifier | audit |  |
| 1001 |  |  | NOT NULL | _hash | binary(32) | tech | HASHBYTES('SHA2_256', CONCAT_WS('\|', <cột hash>)). so sánh phiên bản |
| 1002 |  |  | NOT NULL | _op | char(1) | tech | S init · I thêm · U đổi · D biến mất |
| 1003 |  |  | NOT NULL | _valid_from | datetime2(0) | tech | thời điểm snapshot (audit.snapshot_log.started_at). partition RANGE theo tháng |
| 1004 |  |  | NULL | _valid_to | datetime2(0) | tech | NULL khi hiện hành; = _valid_from của phiên bản sau |
| 1005 |  |  | NOT NULL | _is_current | bit | tech | 1 phiên bản hiện hành (kể cả op D cho tới khi xuất hiện lại). filtered index |
| 1006 |  |  | NOT NULL | _snapshot_id | char(13) | tech | yyyyMMddHHmm + mode (D/I/B). khoá lineage |
| 1007 |  |  | NULL | _src_created_at | datetime2(0) | tech | CreatedDate của nguồn. loại khỏi hash |
| 1008 |  |  | NULL | _src_modified_at | datetime2(0) | tech | ModifiedDate của nguồn. loại khỏi hash |

## bronze.article_base_sizes
*Nguồn TCMaster.dbo.ArticleBaseSizes · nhóm R · 197.787 dòng*

| Thuộc tính | Giá trị |
|---|---|
| Tầng | bronze |
| Linked server | SRC |
| Database | LoomlineDW |
| DB nguồn | TCMaster |
| Schema | bronze |
| Schema nguồn | dbo |
| Bảng | article_base_sizes |
| Bảng nguồn | ArticleBaseSizes |
| Schema land | land |
| Materialization | table, partition RANGE theo tháng _valid_from; filtered index (khoá) WHERE _is_current = 1 |
| Grain | 1 dòng / (khoá tự nhiên, phiên bản) |
| Nhóm | R tham chiếu |
| Kiểu SCD | Type 2 + op D (xoá logic) |
| Số dòng 09/09/2026 | 197787 |
| Khoá tự nhiên | Id |
| Cách nguồn ghi | Upsert |
| Cột OC cho scope | — (land trọn) |
| Phát hiện xoá | Op D khi khoá biến mất trong scope |
| Ba luồng | Init: land trọn, op S · Daily: land trọn + diff · Backfill: không land lại |
| Tuần làm | Tuần 2 |

**Cột (17)**

| STT | Cột nguồn | Kiểu nguồn | Null | Cột bronze | Kiểu bronze | Vai trò | Ghi chú |
|---|---|---|---|---|---|---|---|
| 1 | Id | int | NOT NULL | id | int | key | Id làm khoá vì bảng không xoá-ghi-lại theo khoá nghiệp vụ |
| 2 | ArticleId | int | NOT NULL | article_id | int | hash |  |
| 3 | SizeCode | nvarchar(500) | NULL | size_code | nvarchar(500) | hash |  |
| 4 | SizeName | nvarchar(500) | NULL | size_name | nvarchar(500) | hash |  |
| 5 | IsActive | bit | NOT NULL | is_active | bit | hash |  |
| 6 | CreatedDate | datetime2 | NULL | created_date | datetime2 | audit | → _src_created_at / _src_modified_at |
| 7 | ModifiedDate | datetime2 | NULL | modified_date | datetime2 | audit | → _src_created_at / _src_modified_at |
| 8 | CreatedUserId | uniqueidentifier | NULL | created_user_id | uniqueidentifier | audit |  |
| 9 | ModifiedUserId | uniqueidentifier | NULL | modified_user_id | uniqueidentifier | audit |  |
| 1001 |  |  | NOT NULL | _hash | binary(32) | tech | HASHBYTES('SHA2_256', CONCAT_WS('\|', <cột hash>)). so sánh phiên bản |
| 1002 |  |  | NOT NULL | _op | char(1) | tech | S init · I thêm · U đổi · D biến mất |
| 1003 |  |  | NOT NULL | _valid_from | datetime2(0) | tech | thời điểm snapshot (audit.snapshot_log.started_at). partition RANGE theo tháng |
| 1004 |  |  | NULL | _valid_to | datetime2(0) | tech | NULL khi hiện hành; = _valid_from của phiên bản sau |
| 1005 |  |  | NOT NULL | _is_current | bit | tech | 1 phiên bản hiện hành (kể cả op D cho tới khi xuất hiện lại). filtered index |
| 1006 |  |  | NOT NULL | _snapshot_id | char(13) | tech | yyyyMMddHHmm + mode (D/I/B). khoá lineage |
| 1007 |  |  | NULL | _src_created_at | datetime2(0) | tech | CreatedDate của nguồn. loại khỏi hash |
| 1008 |  |  | NULL | _src_modified_at | datetime2(0) | tech | ModifiedDate của nguồn. loại khỏi hash |

## bronze.article_flex_fields
*Nguồn TCMaster.dbo.ArticleFlexFields · nhóm R · 346.116 dòng*

| Thuộc tính | Giá trị |
|---|---|
| Tầng | bronze |
| Linked server | SRC |
| Database | LoomlineDW |
| DB nguồn | TCMaster |
| Schema | bronze |
| Schema nguồn | dbo |
| Bảng | article_flex_fields |
| Bảng nguồn | ArticleFlexFields |
| Schema land | land |
| Materialization | table, partition RANGE theo tháng _valid_from; filtered index (khoá) WHERE _is_current = 1 |
| Grain | 1 dòng / (khoá tự nhiên, phiên bản) |
| Nhóm | R tham chiếu |
| Kiểu SCD | Type 2 + op D (xoá logic) |
| Số dòng 09/09/2026 | 346116 |
| Khoá tự nhiên | Id |
| Cách nguồn ghi | Upsert |
| Cột OC cho scope | — (land trọn) |
| Phát hiện xoá | Op D khi khoá biến mất trong scope |
| Ba luồng | Init: land trọn, op S · Daily: land trọn + diff · Backfill: không land lại |
| Ghi chú | Lớn nhất nhóm R nhưng đổi hiếm |
| Tuần làm | Tuần 2 |

**Cột (17)**

| STT | Cột nguồn | Kiểu nguồn | Null | Cột bronze | Kiểu bronze | Vai trò | Ghi chú |
|---|---|---|---|---|---|---|---|
| 1 | Id | int | NOT NULL | id | int | key | Id làm khoá vì bảng không xoá-ghi-lại theo khoá nghiệp vụ |
| 2 | ArticleId | int | NOT NULL | article_id | int | hash |  |
| 3 | AttributeName | nvarchar(max) | NULL | attribute_name | nvarchar(max) | hash |  |
| 4 | AttributeValue | nvarchar(max) | NULL | attribute_value | nvarchar(max) | hash |  |
| 5 | IsActive | bit | NOT NULL | is_active | bit | hash |  |
| 6 | CreatedDate | datetime2 | NULL | created_date | datetime2 | audit | → _src_created_at / _src_modified_at |
| 7 | ModifiedDate | datetime2 | NULL | modified_date | datetime2 | audit | → _src_created_at / _src_modified_at |
| 8 | CreatedUserId | uniqueidentifier | NULL | created_user_id | uniqueidentifier | audit |  |
| 9 | ModifiedUserId | uniqueidentifier | NULL | modified_user_id | uniqueidentifier | audit |  |
| 1001 |  |  | NOT NULL | _hash | binary(32) | tech | HASHBYTES('SHA2_256', CONCAT_WS('\|', <cột hash>)). so sánh phiên bản |
| 1002 |  |  | NOT NULL | _op | char(1) | tech | S init · I thêm · U đổi · D biến mất |
| 1003 |  |  | NOT NULL | _valid_from | datetime2(0) | tech | thời điểm snapshot (audit.snapshot_log.started_at). partition RANGE theo tháng |
| 1004 |  |  | NULL | _valid_to | datetime2(0) | tech | NULL khi hiện hành; = _valid_from của phiên bản sau |
| 1005 |  |  | NOT NULL | _is_current | bit | tech | 1 phiên bản hiện hành (kể cả op D cho tới khi xuất hiện lại). filtered index |
| 1006 |  |  | NOT NULL | _snapshot_id | char(13) | tech | yyyyMMddHHmm + mode (D/I/B). khoá lineage |
| 1007 |  |  | NULL | _src_created_at | datetime2(0) | tech | CreatedDate của nguồn. loại khỏi hash |
| 1008 |  |  | NULL | _src_modified_at | datetime2(0) | tech | ModifiedDate của nguồn. loại khỏi hash |

## bronze.material_compositions
*Nguồn TCMaster.dbo.MaterialCompositions · nhóm R · 11.298 dòng*

| Thuộc tính | Giá trị |
|---|---|
| Tầng | bronze |
| Linked server | SRC |
| Database | LoomlineDW |
| DB nguồn | TCMaster |
| Schema | bronze |
| Schema nguồn | dbo |
| Bảng | material_compositions |
| Bảng nguồn | MaterialCompositions |
| Schema land | land |
| Materialization | table, partition RANGE theo tháng _valid_from; filtered index (khoá) WHERE _is_current = 1 |
| Grain | 1 dòng / (khoá tự nhiên, phiên bản) |
| Nhóm | R tham chiếu |
| Kiểu SCD | Type 2 + op D (xoá logic) |
| Số dòng 09/09/2026 | 11298 |
| Khoá tự nhiên | Id |
| Cách nguồn ghi | Upsert |
| Cột OC cho scope | — (land trọn) |
| Phát hiện xoá | Op D khi khoá biến mất trong scope |
| Ba luồng | Init: land trọn, op S · Daily: land trọn + diff · Backfill: không land lại |
| Tuần làm | Tuần 2 |

**Cột (17)**

| STT | Cột nguồn | Kiểu nguồn | Null | Cột bronze | Kiểu bronze | Vai trò | Ghi chú |
|---|---|---|---|---|---|---|---|
| 1 | Id | int | NOT NULL | id | int | key | Id làm khoá vì bảng không xoá-ghi-lại theo khoá nghiệp vụ |
| 2 | ArticleId | int | NOT NULL | article_id | int | hash |  |
| 3 | FabricContent | nvarchar(max) | NULL | fabric_content | nvarchar(max) | hash |  |
| 4 | Percentage | nvarchar(max) | NULL | percentage | nvarchar(max) | hash |  |
| 5 | IsActive | bit | NOT NULL | is_active | bit | hash |  |
| 6 | CreatedDate | datetime2 | NULL | created_date | datetime2 | audit | → _src_created_at / _src_modified_at |
| 7 | ModifiedDate | datetime2 | NULL | modified_date | datetime2 | audit | → _src_created_at / _src_modified_at |
| 8 | CreatedUserId | uniqueidentifier | NULL | created_user_id | uniqueidentifier | audit |  |
| 9 | ModifiedUserId | uniqueidentifier | NULL | modified_user_id | uniqueidentifier | audit |  |
| 1001 |  |  | NOT NULL | _hash | binary(32) | tech | HASHBYTES('SHA2_256', CONCAT_WS('\|', <cột hash>)). so sánh phiên bản |
| 1002 |  |  | NOT NULL | _op | char(1) | tech | S init · I thêm · U đổi · D biến mất |
| 1003 |  |  | NOT NULL | _valid_from | datetime2(0) | tech | thời điểm snapshot (audit.snapshot_log.started_at). partition RANGE theo tháng |
| 1004 |  |  | NULL | _valid_to | datetime2(0) | tech | NULL khi hiện hành; = _valid_from của phiên bản sau |
| 1005 |  |  | NOT NULL | _is_current | bit | tech | 1 phiên bản hiện hành (kể cả op D cho tới khi xuất hiện lại). filtered index |
| 1006 |  |  | NOT NULL | _snapshot_id | char(13) | tech | yyyyMMddHHmm + mode (D/I/B). khoá lineage |
| 1007 |  |  | NULL | _src_created_at | datetime2(0) | tech | CreatedDate của nguồn. loại khỏi hash |
| 1008 |  |  | NULL | _src_modified_at | datetime2(0) | tech | ModifiedDate của nguồn. loại khỏi hash |

## bronze.factory
*Nguồn TCMaster.dbo.Factory · nhóm R · 19 dòng*

| Thuộc tính | Giá trị |
|---|---|
| Tầng | bronze |
| Linked server | SRC |
| Database | LoomlineDW |
| DB nguồn | TCMaster |
| Schema | bronze |
| Schema nguồn | dbo |
| Bảng | factory |
| Bảng nguồn | Factory |
| Schema land | land |
| Materialization | table, partition RANGE theo tháng _valid_from; filtered index (khoá) WHERE _is_current = 1 |
| Grain | 1 dòng / (khoá tự nhiên, phiên bản) |
| Nhóm | R tham chiếu |
| Kiểu SCD | Type 2 + op D (xoá logic) |
| Số dòng 09/09/2026 | 19 |
| Khoá tự nhiên | Code |
| Cách nguồn ghi | Tay |
| Cột OC cho scope | — (land trọn) |
| Phát hiện xoá | Op D khi khoá biến mất trong scope |
| Ba luồng | Init: land trọn, op S · Daily: land trọn + diff · Backfill: không land lại |
| Tuần làm | Tuần 2 |

**Cột (23)**

| STT | Cột nguồn | Kiểu nguồn | Null | Cột bronze | Kiểu bronze | Vai trò | Ghi chú |
|---|---|---|---|---|---|---|---|
| 1 | Id | int | NOT NULL | id | int | surrogate | Id nguồn có thể đổi khi phát hành lại; không so sánh |
| 2 | DivisionId | int | NULL | division_id | int | hash |  |
| 3 | IsActive | bit | NOT NULL | is_active | bit | hash |  |
| 4 | CreatedDate | datetime | NULL | created_date | datetime | audit | → _src_created_at / _src_modified_at |
| 5 | ModifiedDate | datetime | NULL | modified_date | datetime | audit | → _src_created_at / _src_modified_at |
| 6 | CreatedUserId | uniqueidentifier | NULL | created_user_id | uniqueidentifier | audit |  |
| 7 | ModifiedUserId | uniqueidentifier | NULL | modified_user_id | uniqueidentifier | audit |  |
| 8 | Code | nvarchar(200) | NULL | code | nvarchar(200) | key |  |
| 9 | Name | nvarchar(500) | NULL | name | nvarchar(500) | hash |  |
| 10 | OutSource | bit | NULL | out_source | bit | hash |  |
| 11 | SupplierId | int | NULL | supplier_id | int | hash |  |
| 12 | CompanyId | int | NULL | company_id | int | hash |  |
| 13 | Virtual | bit | NULL | virtual | bit | hash |  |
| 14 | RecipeSite | nvarchar(500) | NULL | recipe_site | nvarchar(500) | hash |  |
| 15 | AuthorizePath | nvarchar(max) | NULL | authorize_path | nvarchar(max) | hash |  |
| 1001 |  |  | NOT NULL | _hash | binary(32) | tech | HASHBYTES('SHA2_256', CONCAT_WS('\|', <cột hash>)). so sánh phiên bản |
| 1002 |  |  | NOT NULL | _op | char(1) | tech | S init · I thêm · U đổi · D biến mất |
| 1003 |  |  | NOT NULL | _valid_from | datetime2(0) | tech | thời điểm snapshot (audit.snapshot_log.started_at). partition RANGE theo tháng |
| 1004 |  |  | NULL | _valid_to | datetime2(0) | tech | NULL khi hiện hành; = _valid_from của phiên bản sau |
| 1005 |  |  | NOT NULL | _is_current | bit | tech | 1 phiên bản hiện hành (kể cả op D cho tới khi xuất hiện lại). filtered index |
| 1006 |  |  | NOT NULL | _snapshot_id | char(13) | tech | yyyyMMddHHmm + mode (D/I/B). khoá lineage |
| 1007 |  |  | NULL | _src_created_at | datetime2(0) | tech | CreatedDate của nguồn. loại khỏi hash |
| 1008 |  |  | NULL | _src_modified_at | datetime2(0) | tech | ModifiedDate của nguồn. loại khỏi hash |
