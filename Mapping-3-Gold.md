> Nguồn: `Loomline_Mapping_3_Gold.xlsx` (cập nhật 10/09/2026) · cột công thức đếm/ghép tên của file Excel được bỏ · định danh đã mask · xem [[Home]]

# Mapping tầng Gold (dbt)

## Quy ước
| Mục | Nội dung |
|---|---|
| Quy ước bố cục | Mỗi sheet = một bảng. Ô B4:B17 và E4:E17 là metadata tách rời (tầng, database, schema, bảng …). Ô nền xanh nhạt là công thức ghép từ các ô rời, ví dụ B8 = B6&"."&B7 cho ra bronze.factory; B9 thêm database. Đừng gõ tay vào ô công thức, sửa ô nguồn của nó. |
| Bảng cột | Bắt đầu hàng 19 (header) và hàng 20 (dữ liệu) ở mọi sheet, nên công thức tham chiếu chéo giữa các sheet dùng cùng địa chỉ. Cột nền xanh nhạt là công thức theo hàng. |
| Sheet 1_Index | Tự đếm số cột và số cột theo vai trò từ từng sheet bằng công thức tham chiếu ô B14:B16 của sheet đó; thêm bảng mới thì thêm một dòng Index trỏ sang sheet mới. |
| Thêm cột vào một bảng | Thêm một hàng dưới bảng cột, điền tên và vai trò; các ô công thức cùng hàng kéo xuống; số đếm ở B14:B16 tự cập nhật (đếm tới hàng 400). |
| Tương thích | Chỉ dùng &, IF, COUNTA, COUNTIF, SUM nên mở được bằng Google Sheets (import xlsx) lẫn Excel; Google Sheets tính lại ngay khi mở. |
| Loại cột gold | key = khoá model · attr = thuộc tính mô tả · measure = số đo / mốc thời gian · scd = cột mang lịch sử (Type 2/3/0) · tech = kỹ thuật |
| Cột công thức theo hàng | G Nguồn đầy đủ = tầng.model.cột nguồn; K Serve đầy đủ = $E$4 (schema serve) & bảng serve & cột serve, ví dụ serve.TnaOrderStep.ActualStartDate. |
| Sheet serve_* | Mỗi sheet là một bảng TCTNA sao chép sang schema serve: cột ← gold, chủ sở hữu (pipeline / người dùng / rollup) và luật MERGE. Cột người dùng không bao giờ nằm trong SET. |
| Sheet ref_step_rules | 23 bước với luật start/complete, nguồn, model silver/gold và phạm vi 4 tuần; ô E12:E15 đếm số bước theo phạm vi bằng COUNTIF. |
| Kiểu bảng fact | accumulating snapshot: 1 dòng mỗi (OC, step), mốc chỉ tiến · periodic snapshot: 1 dòng mỗi (OC, step, ngày) · transaction fact: 1 dòng mỗi chứng từ |

## Danh mục
|   |   |   |   |   |   |   |   |
|---|---|---|---|---|---|---|---|
| STT | Schema | Model / bảng | Loại | SCD | Grain | Nguồn chính | Tuần |
| 1 | gold | dim_order | dimension | Type 6 (2 + 1 + 3) | 1 dòng / (oc_no, phiên bản) | snp_sales_order | Tuần 2 |
| 2 | gold | dim_article | dimension | Type 1 | 1 dòng / article_code | stg_article | Tuần 2 |
| 3 | gold | dim_factory | dimension | Type 1 | 1 dòng / factory_code | stg_factory | Tuần 2 |
| 4 | gold | dim_step | dimension | Type 0 | 1 dòng / step_code (23) | seed tna_master_step | Tuần 2 |
| 5 | gold | dim_date | dimension | Type 0 | 1 dòng / ngày 2024–2028 | seed dim_date | Tuần 2 |
| 6 | gold | config | reference | Type 0 | 1 dòng / key | seed config | Tuần 2 |
| 7 | gold | fct_step_status | accumulating snapshot fact | — (mốc chỉ tiến, first_completed_at Type 0) | 1 dòng / (oc_no, step_code) | stg_fppo_line | Tuần 2 |
| 8 | gold | fct_step_status_daily | periodic snapshot fact | — | 1 dòng / (oc_no, step_code, snapshot_id) | fct_step_status | Tuần 2 |
| 9 | gold | fct_step_detail | transaction fact | — | 1 dòng / chứng từ (phiếu, GRN, GDI, recipe, NoOutput) | stg_output_ticket | Tuần 2 |
| 10 | gold | mart_lead_time_monthly | mart BA | — | 1 dòng / (delivery_month, unit_code, step_code) | fct_step_status | Tuần 3 |
| 11 | serve | TnaOrder | serve | — | 1 dòng / main OC | dim_order (is_current = 1) gộp theo main_oc_no | Tuần 3 |
| 12 | serve | TnaOrderUnit | serve | — | 1 dòng / (order, unit) | skeleton khi INSERT order | Tuần 3 |
| 13 | serve | TnaOrderStep | serve | — | 1 dòng / (order, step) | fct_step_status | Tuần 3 |
| 14 | serve | TnaOrderStepDetail | serve | — | 1 dòng / chứng từ | fct_step_detail | Tuần 3 |
| 15 | gold | ref_step_rules | reference | Type 0 | 1 dòng / step | seed | Tuần 2 |

## gold.dim_order
*dimension · 1 dòng / (oc_no, phiên bản) · table, rebuild mỗi run*

| Thuộc tính | Giá trị |
|---|---|
| Tầng | gold |
| Schema serve | serve |
| Database | LoomlineDW |
| Nguồn chính (silver) | snp_sales_order |
| Schema | gold |
| Model | dim_order |
| Nguồn phụ | stg_sales_order, stg_factory_assignment, stg_sales_order_color_size |
| tags dbt | orders, daily, backfill |
| Tuần làm | Tuần 2 |
| Materialization | table, rebuild mỗi run |
| Grain | 1 dòng / (oc_no, phiên bản) |
| Kiểu | dimension · Type 6 (2 + 1 + 3) |
| Khoá | order_sk; durable key oc_no |

**Cột (25)**

| STT | Cột | Kiểu | Nguồn tầng | Nguồn model | Nguồn cột / biểu thức | Loại | Bảng serve | Cột serve | Ghi chú |
|---|---|---|---|---|---|---|---|---|---|
| 1 | order_sk | nvarchar(64) | silver | snp_sales_order | dbt_scd_id | key |  |  | surrogate |
| 2 | oc_no | nvarchar(50) | silver | snp_sales_order | oc_no | key | TnaOrder | OCNo | durable key; serve gom theo main_oc_no |
| 3 | main_oc_no | nvarchar(50) | silver | stg_sales_order | main_oc_no | attr | TnaOrder | OCNo |  |
| 4 | customer_name | nvarchar(200) | silver | snp_sales_order | customer_name | attr | TnaOrder | Buyer |  |
| 5 | style_code | nvarchar(100) | silver | snp_sales_order | style_code | attr | TnaOrder | ArticleCode |  |
| 6 | style_name | nvarchar(200) | silver | stg_sales_order | style_name | attr | TnaOrder | ArticleName |  |
| 7 | product_type | nvarchar(100) | silver | stg_sales_order | product_type | attr | TnaOrder | Category |  |
| 8 | sales_group | nvarchar(10) | silver | stg_sales_order | sales_group | attr |  |  |  |
| 9 | oc_company | nvarchar(50) | silver | stg_sales_order | oc_company | attr | TnaOrder | OCCompany |  |
| 10 | order_qty | decimal(18,4) | silver | snp_sales_order | order_qty | scd | TnaOrder | Quantity | as-of (Type 2); serve Σ theo main |
| 11 | delivery_date | date | silver | snp_sales_order | delivery_date | scd | TnaOrder | DeliveryDate | as-of (Type 2); serve MAX theo main |
| 12 | status | nvarchar(50) | silver | snp_sales_order | status | scd | TnaOrder | OCStatus |  |
| 13 | valid_from | datetime2 | silver | snp_sales_order | dbt_valid_from | scd |  |  | Type 2 |
| 14 | valid_to | datetime2 | silver | snp_sales_order | dbt_valid_to | scd |  |  | NULL = hiện hành |
| 15 | is_current | bit | silver | snp_sales_order | dbt_valid_to IS NULL | scd |  |  |  |
| 16 | delivery_date_current | date | silver | stg_sales_order | delivery_date | scd |  |  | Type 1 trên mọi phiên bản |
| 17 | delivery_date_original | date | silver | stg_sales_order | delivery_date_original | scd |  |  | Type 3 |
| 18 | delivery_change_count | int | silver | stg_sales_order | delivery_change_count | scd |  |  | Type 3 |
| 19 | order_qty_original | decimal(18,4) | silver | stg_sales_order | order_qty_original | scd | TnaOrder | OriginQuantity | Type 3 |
| 20 | merchandiser | nvarchar(100) | silver | stg_sales_order | merchandiser | attr | TnaOrder | SalesName | chỉ khi INSERT |
| 21 | knitting_factory_code | nvarchar(50) | silver | stg_factory_assignment | factory_code WHERE division_code = 'KNIT' | attr | TnaOrder | KnittingFactoryCode |  |
| 22 | dyeing_factory_code | nvarchar(50) | silver | stg_factory_assignment | factory_code WHERE division_code = 'DYE' | attr | TnaOrder | DyeingFactoryCode |  |
| 23 | sewing_factory_code | nvarchar(50) | silver | stg_factory_assignment | factory_code WHERE division_code = 'SEW' | attr | TnaOrder | SewingFactoryCode |  |
| 24 | colors_json | nvarchar(max) | silver | stg_sales_order_color_size | FOR JSON PATH theo oc_no | attr | TnaOrder | ColorsJson |  |
| 25 | _built_at | datetime2 | gold |  | SYSDATETIME() | tech |  |  |  |

## gold.dim_article
*dimension · 1 dòng / article_code · table*

| Thuộc tính | Giá trị |
|---|---|
| Tầng | gold |
| Schema serve | serve |
| Database | LoomlineDW |
| Nguồn chính (silver) | stg_article |
| Schema | gold |
| Model | dim_article |
| Nguồn phụ | — |
| tags dbt | ref, daily |
| Tuần làm | Tuần 2 |
| Materialization | table |
| Grain | 1 dòng / article_code |
| Kiểu | dimension · Type 1 |
| Khoá | article_sk; article_code |

**Cột (10)**

| STT | Cột | Kiểu | Nguồn tầng | Nguồn model | Nguồn cột / biểu thức | Loại | Bảng serve | Cột serve | Ghi chú |
|---|---|---|---|---|---|---|---|---|---|
| 1 | article_sk | int | gold |  | ROW_NUMBER() / hash | key |  |  |  |
| 2 | article_code | nvarchar(100) | silver | stg_article | article_code | key | TnaOrderStepDetail | ArticleCode |  |
| 3 | article_name | nvarchar(500) | silver | stg_article | article_name | attr |  |  |  |
| 4 | category | nvarchar(100) | silver | stg_article | category | attr |  |  |  |
| 5 | product_group | nvarchar(100) | silver | stg_article | product_group | attr | TnaOrder | ProductGroup |  |
| 6 | product_sub_category | nvarchar(100) | silver | stg_article | product_sub_category | attr | TnaOrder | SubCategory |  |
| 7 | material_type | nvarchar(100) | silver | stg_article | material_type | attr |  |  |  |
| 8 | storing_uom | nvarchar(20) | silver | stg_article | storing_uom | attr | TnaOrder | UOM |  |
| 9 | is_wip_code | bit | silver | stg_article | is_wip_code | attr |  |  | bẫy 5 |
| 10 | composition | nvarchar(500) | silver | stg_article | composition | attr |  |  |  |

## gold.dim_factory
*dimension · 1 dòng / factory_code · table*

| Thuộc tính | Giá trị |
|---|---|
| Tầng | gold |
| Schema serve | serve |
| Database | LoomlineDW |
| Nguồn chính (silver) | stg_factory |
| Schema | gold |
| Model | dim_factory |
| Nguồn phụ | — |
| tags dbt | ref, daily |
| Tuần làm | Tuần 2 |
| Materialization | table |
| Grain | 1 dòng / factory_code |
| Kiểu | dimension · Type 1 |
| Khoá | factory_sk; factory_code |

**Cột (5)**

| STT | Cột | Kiểu | Nguồn tầng | Nguồn model | Nguồn cột / biểu thức | Loại | Bảng serve | Cột serve |
|---|---|---|---|---|---|---|---|---|
| 1 | factory_sk | int | gold |  | ROW_NUMBER() | key |  |  |
| 2 | factory_code | nvarchar(50) | silver | stg_factory | factory_code | key | TnaOrder | *FactoryCode |
| 3 | factory_name | nvarchar(200) | silver | stg_factory | factory_name | attr | TnaOrder | *FactoryName |
| 4 | division_code | varchar(10) | silver | stg_factory | division_code | attr |  |  |
| 5 | is_outsource | bit | silver | stg_factory | is_outsource | attr |  |  |

## gold.dim_step
*dimension · 1 dòng / step_code (23) · table*

| Thuộc tính | Giá trị |
|---|---|
| Tầng | gold |
| Schema serve | serve |
| Database | LoomlineDW |
| Nguồn chính (silver) | seed tna_master_step |
| Schema | gold |
| Model | dim_step |
| Nguồn phụ | seed tna_master_unit |
| tags dbt | ref, daily |
| Tuần làm | Tuần 2 |
| Materialization | table |
| Grain | 1 dòng / step_code (23) |
| Kiểu | dimension · Type 0 |
| Khoá | step_no; step_code |

**Cột (15)**

| STT | Cột | Kiểu | Nguồn tầng | Nguồn model | Nguồn cột / biểu thức | Loại | Bảng serve | Cột serve | Ghi chú |
|---|---|---|---|---|---|---|---|---|---|
| 1 | step_no | int | gold | seed tna_master_step | step_no | key | TnaOrderStep | StepNo |  |
| 2 | step_code | varchar(30) | gold | seed tna_master_step | step_code | key | TnaOrderStep | StepCode |  |
| 3 | step_name_en | nvarchar(100) | gold | seed tna_master_step | name_en | attr |  |  |  |
| 4 | step_name_vi | nvarchar(100) | gold | seed tna_master_step | name_vi | attr |  |  |  |
| 5 | unit_code | varchar(10) | gold | seed tna_master_unit | unit_code | attr | TnaOrderStep | UnitCode | YARN / KNIT / DYE / SEW |
| 6 | start_source | varchar(12) | gold | seed tna_master_step | start_source_service | attr |  |  | Barcode / Production / Planning / Derived / None |
| 7 | complete_source | varchar(12) | gold | seed tna_master_step | complete_source_service | attr | TnaOrderStepDetail | SourceService |  |
| 8 | target_type | varchar(12) | gold | seed tna_master_step | target_date_type | attr |  |  | Manual / LeadTime / Formula / None |
| 9 | lead_time_percent | decimal(5,2) | gold | seed tna_master_step | lead_time_percent | attr |  |  | không dùng trong 4 tuần |
| 10 | process_codes | nvarchar(100) | gold | seed tna_master_step | process_code | attr |  |  | danh sách phẩy |
| 11 | operation_code | nvarchar(20) | gold | seed tna_master_step | operation_code | attr |  |  | 96 cho FINISH |
| 12 | is_conditional_by_bom | bit | gold | seed tna_master_step | is_conditional_by_bom | attr |  |  |  |
| 13 | count_rule | varchar(20) | gold | seed tna_master_step | count_rule | attr |  |  | status_completed / wfx_transfered / max_ticket / count_docs |
| 14 | qty_model | varchar(10) | gold | seed tna_master_step | qty_model | attr |  |  | Qty / Binary |
| 15 | loomline_scope | varchar(12) | gold | seed tna_master_step | loomline_scope | attr |  |  | Tuần 2 / Tuần 4 / Phase 2 / Không port |

## gold.dim_date
*dimension · 1 dòng / ngày 2024–2028 · table*

| Thuộc tính | Giá trị |
|---|---|
| Tầng | gold |
| Schema serve | serve |
| Database | LoomlineDW |
| Nguồn chính (silver) | seed dim_date |
| Schema | gold |
| Model | dim_date |
| Nguồn phụ | — |
| tags dbt | ref |
| Tuần làm | Tuần 2 |
| Materialization | table |
| Grain | 1 dòng / ngày 2024–2028 |
| Kiểu | dimension · Type 0 |
| Khoá | date_key |

**Cột (8)**

| STT | Cột | Kiểu | Nguồn tầng | Nguồn model | Nguồn cột / biểu thức | Loại | Ghi chú |
|---|---|---|---|---|---|---|---|
| 1 | date_key | int | gold | seed dim_date | yyyyMMdd | key |  |
| 2 | full_date | date | gold | seed dim_date |  | attr |  |
| 3 | year | int | gold | seed dim_date |  | attr |  |
| 4 | month | int | gold | seed dim_date |  | attr |  |
| 5 | year_month | char(7) | gold | seed dim_date |  | attr | khớp oc_scope.delivery_month |
| 6 | iso_week | int | gold | seed dim_date |  | attr |  |
| 7 | is_weekend | bit | gold | seed dim_date |  | attr |  |
| 8 | is_vn_holiday | bit | gold | seed dim_date |  | attr | seed tay |

## gold.config
*reference · 1 dòng / key · table*

| Thuộc tính | Giá trị |
|---|---|
| Tầng | gold |
| Schema serve | serve |
| Database | LoomlineDW |
| Nguồn chính (silver) | seed config |
| Schema | gold |
| Model | config |
| Nguồn phụ | TnaSystemSettingDefaults |
| tags dbt | ref |
| Tuần làm | Tuần 2 |
| Materialization | table |
| Grain | 1 dòng / key |
| Kiểu | reference · Type 0 |
| Khoá | key |

**Cột (4)**

| STT | Cột | Kiểu | Nguồn tầng | Nguồn model | Loại | Ghi chú |
|---|---|---|---|---|---|---|
| 1 | key | nvarchar(100) | gold | seed config | key | Greige.StoreSegment, Dyeing.ReceivingSitePattern … |
| 2 | value | nvarchar(500) | gold | seed config | attr | GFWH, DF%GFWH, DF%FFWH, SF%FFWH, YRN-, Apparel,Textiles/Fabric, XKA/XKB/XKD |
| 3 | group | nvarchar(50) | gold | seed config | attr |  |
| 4 | description | nvarchar(500) | gold | seed config | attr |  |

## gold.fct_step_status
*accumulating snapshot fact · 1 dòng / (oc_no, step_code) · incremental delete+insert theo (oc_no, step_code)*

| Thuộc tính | Giá trị |
|---|---|
| Tầng | gold |
| Schema serve | serve |
| Database | LoomlineDW |
| Nguồn chính (silver) | stg_fppo_line |
| Schema | gold |
| Model | fct_step_status |
| Nguồn phụ | stg_output_ticket, stg_bom_routing, stg_gdi_dispatch, stg_recipe_link, oc_scope, dim_step, macro count_rule |
| tags dbt | daily, backfill, knitting, sewing, dyeing |
| Tuần làm | Tuần 2 |
| Materialization | incremental delete+insert theo (oc_no, step_code) |
| Grain | 1 dòng / (oc_no, step_code) |
| Kiểu | accumulating snapshot fact · — (mốc chỉ tiến, first_completed_at Type 0) |
| Khoá | oc_no, step_code |

**Cột (25)**

| STT | Cột | Kiểu | Nguồn tầng | Nguồn model | Nguồn cột / biểu thức | Loại | Bảng serve | Cột serve | Ghi chú |
|---|---|---|---|---|---|---|---|---|---|
| 1 | oc_no | nvarchar(50) | silver | oc_scope | oc_no | key | TnaOrderStep | TnaOrderId → TnaOrder.OCNo |  |
| 2 | step_code | varchar(30) | gold | dim_step | step_code | key | TnaOrderStep | StepCode |  |
| 3 | step_no | int | gold | dim_step | step_no | attr | TnaOrderStep | StepNo |  |
| 4 | unit_code | varchar(10) | gold | dim_step | unit_code | attr | TnaOrderStep | UnitCode |  |
| 5 | snapshot_id | char(13) | silver | oc_scope | snapshot_id | tech | TnaOrderStep | LastSyncRequestId | GUID = HASHBYTES(snapshot_id) |
| 6 | source_service | varchar(12) | gold | dim_step | complete_source | attr | TnaOrderStepDetail | SourceService |  |
| 7 | is_applicable | bit NULL | silver | stg_bom_routing | has_hp / has_lp / has_finishing; Đan/May: có line | attr | TnaOrderStep | IsApplicable | tri-state |
| 8 | is_applicability_inherited | bit | gold | fct_step_status | step 6, 7, 8 kế thừa từ FPO | attr | TnaOrderStep | IsApplicabilityInherited |  |
| 9 | is_chain_head | bit NULL | silver | stg_bom_routing | lp_is_chain_head | attr | TnaOrderStep | IsChainHead |  |
| 10 | is_start_derived | bit | gold | dim_step | start_source = 'Derived' | attr | TnaOrderStep | IsStartDerived |  |
| 11 | required_qty | decimal(18,4) | silver | stg_fppo_line | SUM(planned_qty) của line trong scope (Nhuộm: dòng line_role) | measure | TnaOrderStep | RequiredQty | Qty model |
| 12 | completed_qty | decimal(18,4) | silver | stg_output_ticket | SUM(made_qty) phiếu được đếm (FINISH: MAX phiếu) | measure | TnaOrderStep | CompletedQty |  |
| 13 | transferred_qty | decimal(18,4) | silver | stg_rm_import | SUM(qty) step 1 | measure | TnaOrderStep | TransferredQty |  |
| 14 | uom_code | nvarchar(20) | silver | stg_fppo_line | uom nếu đồng nhất | attr | TnaOrderStep | UomCode | null nếu lẫn UOM hoặc Binary |
| 15 | output_qty | decimal(18,4) | silver | stg_grn | SUM(qty) step đếm (FF_*) | measure | TnaOrderStep | OutputQty |  |
| 16 | output_uom_code | nvarchar(20) | silver | stg_grn | uom | attr | TnaOrderStep | OutputUomCode |  |
| 17 | percent | decimal(9,4) | gold | fct_step_status | Σmin(made,plan)/Σplan cap 1.0; Binary: line_done/line_count | measure | TnaOrderStep | Percent |  |
| 18 | actual_start_date | datetime2 | silver | stg_output_ticket | MIN(ticket_date) / derived theo dim_step.start_source | measure | TnaOrderStep | ActualStartDate |  |
| 19 | actual_completed_date | datetime2 | silver | stg_output_ticket | MAX mốc line khi ALL line done | measure | TnaOrderStep | ActualCompletedDate |  |
| 20 | first_completed_at | datetime2 | gold | fct_step_status | COALESCE(giá trị cũ, actual_completed_date) | scd |  |  | Type 0: giữ giá trị đầu tiên |
| 21 | progress_status | tinyint | gold | fct_step_status | 0 NotStarted 1 InProgress 2 Completed 3 Skipped | measure | TnaOrderStep | ProgressStatus |  |
| 22 | line_count | int | silver | stg_fppo_line | COUNT(DISTINCT line_key) | measure |  |  |  |
| 23 | line_done_count | int | silver | stg_fppo_line | COUNT(line đạt ngưỡng) | measure |  |  |  |
| 24 | lineage_mode | varchar(15) | silver | oc_scope | run_mode → observed / reconstructed / seed | tech |  |  |  |
| 25 | _built_at | datetime2 | gold |  | SYSDATETIME() | tech | TnaOrderStep | LastSyncedAt |  |

## gold.fct_step_status_daily
*periodic snapshot fact · 1 dòng / (oc_no, step_code, snapshot_id) · incremental append; partition tháng; không update*

| Thuộc tính | Giá trị |
|---|---|
| Tầng | gold |
| Schema serve | serve |
| Database | LoomlineDW |
| Nguồn chính (silver) | fct_step_status |
| Schema | gold |
| Model | fct_step_status_daily |
| Nguồn phụ | — |
| tags dbt | daily |
| Tuần làm | Tuần 2 |
| Materialization | incremental append; partition tháng; không update |
| Grain | 1 dòng / (oc_no, step_code, snapshot_id) |
| Kiểu | periodic snapshot fact · — |
| Khoá | snapshot_id, oc_no, step_code |

**Cột (10)**

| STT | Cột | Kiểu | Nguồn tầng | Nguồn model | Nguồn cột / biểu thức | Loại | Ghi chú |
|---|---|---|---|---|---|---|---|
| 1 | snapshot_id | char(13) | gold | fct_step_status | snapshot_id | key | khoá lát cắt |
| 2 | snapshot_date | date | gold | fct_step_status | CAST(LEFT(snapshot_id, 8) AS date) | key |  |
| 3 | oc_no | nvarchar(50) | gold | fct_step_status | oc_no | key |  |
| 4 | step_code | varchar(30) | gold | fct_step_status | step_code | key |  |
| 5 | progress_status | tinyint | gold | fct_step_status | progress_status | measure | không update: lịch sử lùi/tiến |
| 6 | percent | decimal(9,4) | gold | fct_step_status | percent | measure |  |
| 7 | required_qty | decimal(18,4) | gold | fct_step_status | required_qty | measure |  |
| 8 | completed_qty | decimal(18,4) | gold | fct_step_status | completed_qty | measure |  |
| 9 | actual_start_date | datetime2 | gold | fct_step_status | actual_start_date | measure |  |
| 10 | actual_completed_date | datetime2 | gold | fct_step_status | actual_completed_date | measure |  |

## gold.fct_step_detail
*transaction fact · 1 dòng / chứng từ (phiếu, GRN, GDI, recipe, NoOutput) · incremental delete+insert theo (oc_no, step_code, source_service)*

| Thuộc tính | Giá trị |
|---|---|
| Tầng | gold |
| Schema serve | serve |
| Database | LoomlineDW |
| Nguồn chính (silver) | stg_output_ticket |
| Schema | gold |
| Model | fct_step_detail |
| Nguồn phụ | stg_fppo_line, stg_gdi_dispatch, stg_recipe_link, stg_rm_import, stg_grn, hist_output_ticket_status |
| tags dbt | daily, backfill |
| Tuần làm | Tuần 2 |
| Materialization | incremental delete+insert theo (oc_no, step_code, source_service) |
| Grain | 1 dòng / chứng từ (phiếu, GRN, GDI, recipe, NoOutput) |
| Kiểu | transaction fact · — |
| Khoá | oc_no, step_code, source_service, document_type, document_id, grain_level |

**Cột (31)**

| STT | Cột | Kiểu | Nguồn tầng | Nguồn model | Nguồn cột / biểu thức | Loại | Bảng serve | Cột serve | Ghi chú |
|---|---|---|---|---|---|---|---|---|---|
| 1 | oc_no | nvarchar(50) | silver | stg_fppo_line | oc_no | key | TnaOrderStepDetail | OCNo |  |
| 2 | step_code | varchar(30) | gold | dim_step | step_code | key | TnaOrderStepDetail | StepCode |  |
| 3 | unit_code | varchar(10) | gold | dim_step | unit_code | attr | TnaOrderStepDetail | UnitCode |  |
| 4 | source_service | varchar(12) | gold | dim_step | complete_source | key | TnaOrderStepDetail | SourceService | khoá thay trọn |
| 5 | document_type | varchar(20) | gold | fct_step_detail | OutputTicket / GRN / GDN / GDI / RecipeLink / RMPO / NoOutput | key | TnaOrderStepDetail | DocumentType |  |
| 6 | document_id | int | silver | stg_output_ticket | output_id (hoặc export_article_id, recipe_link_id …) | key | TnaOrderStepDetail | DocumentId |  |
| 7 | grain_level | tinyint | gold | fct_step_detail | 1 chứng từ · 2 rollup (Article, Color) | key | TnaOrderStepDetail | GrainLevel |  |
| 8 | document_date | datetime2 | silver | stg_output_ticket | ticket_date / dispatch_date / grn_date | measure | TnaOrderStepDetail | DocumentDate |  |
| 9 | source_status | varchar(20) | silver | stg_output_ticket | Completed / Processing / NoOutput / Superseded / NotStarted / TransfertoWFX / NoRecipe / RecipeAttached / RecipeTransferred | attr | TnaOrderStepDetail | SourceStatus |  |
| 10 | wfx_fpo_num | nvarchar(50) | silver | stg_fppo_line | wfx_fpo_num | attr | TnaOrderStepDetail | WFXFPONum |  |
| 11 | wfx_fppo_num | nvarchar(50) | silver | stg_fppo_line | wfx_fppo_num | attr | TnaOrderStepDetail | WFXFPPONum |  |
| 12 | article_code | nvarchar(100) | silver | stg_fppo_line | article_code | attr | TnaOrderStepDetail | ArticleCode | đã chuẩn hoá qua BOM |
| 13 | article_code_raw | nvarchar(100) | silver | stg_fppo_line | article_code_raw | attr | TnaOrderStepDetail | ArticleCodeRaw |  |
| 14 | color | nvarchar(100) | silver | stg_fppo_line | color | attr | TnaOrderStepDetail | Color |  |
| 15 | color_raw | nvarchar(50) | silver | stg_gdi_dispatch | color_raw | attr | TnaOrderStepDetail | ColorRaw | GREIGE |
| 16 | wfx_bom_id | int | silver | stg_fppo_line | bom_id | attr | TnaOrderStepDetail | WFXBOMId |  |
| 17 | rmpo_no | nvarchar(50) | silver | stg_rmpo_line | po_no | attr | TnaOrderStepDetail | RMPONo |  |
| 18 | material | nvarchar(200) | silver | stg_recipe_link | recipe_name | attr | TnaOrderStepDetail | Material |  |
| 19 | process_code | nvarchar(20) | silver | stg_fppo_line | process_code | attr | TnaOrderStepDetail | ProcessCode |  |
| 20 | operation_code | nvarchar(20) | silver | stg_fppo_line | operation_code | attr | TnaOrderStepDetail | OperationCode |  |
| 21 | is_final_operation | bit | silver | stg_fppo_line | is_final_operation | attr | TnaOrderStepDetail | IsFinalOperation |  |
| 22 | qty | decimal(18,4) | silver | stg_output_ticket | made_qty | measure | TnaOrderStepDetail | Qty |  |
| 23 | transferred_qty | decimal(18,4) | silver | stg_rm_import | qty | measure | TnaOrderStepDetail | TransferredQty |  |
| 24 | required_qty | decimal(18,4) | silver | stg_fppo_line | planned_qty của line (lặp trên mọi dòng của line) | measure | TnaOrderStepDetail | RequiredQty |  |
| 25 | percent | decimal(9,4) | gold | fct_step_detail | min(qty, required_qty) / required_qty | measure | TnaOrderStepDetail | Percent |  |
| 26 | job_order_no | nvarchar(50) | silver | stg_fppo_line | job_order_no | attr | TnaOrderStepDetail | JobOrderNo |  |
| 27 | actual_start_date | datetime2 | gold | fct_step_detail | chỉ trên phiếu mốc | measure | TnaOrderStepDetail | ActualStartDate |  |
| 28 | actual_completed_date | datetime2 | gold | fct_step_detail | chỉ trên phiếu mốc | measure | TnaOrderStepDetail | ActualCompletedDate |  |
| 29 | observed_confirm_at | datetime2 | silver | hist_output_ticket_status | observed_from lần đầu status = 2 | scd |  |  | Type 4, cột thêm của Loomline |
| 30 | snapshot_id | char(13) | silver | oc_scope | snapshot_id | tech | TnaOrderStepDetail | SyncRequestId |  |
| 31 | _built_at | datetime2 | gold |  | SYSDATETIME() | tech | TnaOrderStepDetail | LastSyncedAt |  |

## gold.mart_lead_time_monthly
*mart BA · 1 dòng / (delivery_month, unit_code, step_code) · table*

| Thuộc tính | Giá trị |
|---|---|
| Tầng | gold |
| Schema serve | serve |
| Database | LoomlineDW |
| Nguồn chính (silver) | fct_step_status |
| Schema | gold |
| Model | mart_lead_time_monthly |
| Nguồn phụ | dim_order, dim_step |
| tags dbt | backfill |
| Tuần làm | Tuần 3 |
| Materialization | table |
| Grain | 1 dòng / (delivery_month, unit_code, step_code) |
| Kiểu | mart BA · — |
| Khoá | delivery_month, unit_code, step_code |

**Cột (9)**

| STT | Cột | Kiểu | Nguồn tầng | Nguồn model | Nguồn cột / biểu thức | Loại | Ghi chú |
|---|---|---|---|---|---|---|---|
| 1 | delivery_month | char(7) | gold | dim_order | FORMAT(delivery_date, 'yyyy-MM') | key |  |
| 2 | unit_code | varchar(10) | gold | dim_step | unit_code | key |  |
| 3 | step_code | varchar(30) | gold | fct_step_status | step_code | key |  |
| 4 | oc_count | int | gold | fct_step_status | COUNT(DISTINCT oc_no) | measure |  |
| 5 | completed_count | int | gold | fct_step_status | COUNT(progress_status = 2) | measure |  |
| 6 | avg_lead_days | decimal(9,2) | gold | fct_step_status | AVG(DATEDIFF(day, actual_start_date, actual_completed_date)) | measure |  |
| 7 | p90_lead_days | decimal(9,2) | gold | fct_step_status | PERCENTILE_CONT(0.9) | measure |  |
| 8 | late_ratio | decimal(9,4) | gold | fct_step_status | COUNT(actual_completed_date > delivery_date) / oc_count | measure |  |
| 9 | lineage_mode | varchar(15) | gold | fct_step_status | observed / reconstructed | attr | tách backfill và daily |
