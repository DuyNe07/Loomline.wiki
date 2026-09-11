> Nguồn: `Loomline_Mapping_2_Silver.xlsx` (cập nhật 10/09/2026) · cột công thức đếm/ghép tên của file Excel được bỏ · định danh đã mask · xem [[Home]]

# Mapping tầng Silver (dbt)

## Quy ước
| Mục | Nội dung |
|---|---|
| Quy ước bố cục | Mỗi sheet = một bảng. Ô B4:B17 và E4:E17 là metadata tách rời (tầng, database, schema, bảng …). Ô nền xanh nhạt là công thức ghép từ các ô rời, ví dụ B8 = B6&"."&B7 cho ra bronze.factory; B9 thêm database. Đừng gõ tay vào ô công thức, sửa ô nguồn của nó. |
| Bảng cột | Bắt đầu hàng 19 (header) và hàng 20 (dữ liệu) ở mọi sheet, nên công thức tham chiếu chéo giữa các sheet dùng cùng địa chỉ. Cột nền xanh nhạt là công thức theo hàng. |
| Sheet 1_Index | Tự đếm số cột và số cột theo vai trò từ từng sheet bằng công thức tham chiếu ô B14:B16 của sheet đó; thêm bảng mới thì thêm một dòng Index trỏ sang sheet mới. |
| Thêm cột vào một bảng | Thêm một hàng dưới bảng cột, điền tên và vai trò; các ô công thức cùng hàng kéo xuống; số đếm ở B14:B16 tự cập nhật (đếm tới hàng 400). |
| Tương thích | Chỉ dùng &, IF, COUNTA, COUNTIF, SUM nên mở được bằng Google Sheets (import xlsx) lẫn Excel; Google Sheets tính lại ngay khi mở. |
| Loại cột | key = khoá model · passthrough = lấy nguyên từ nguồn (đổi tên snake_case, ép kiểu) · derived = tính từ nguồn hiện hành · scd3 = cột original_/prev_ tính lại từ mọi phiên bản bronze · scd4 = lấy từ bảng history riêng · tech = cột kỹ thuật/dbt |
| Cột công thức theo hàng | G Nguồn đầy đủ = D&"."&E&"."&F ghép từ tầng, bảng, cột nguồn (ví dụ bronze.wfx_sales_order.delivery_oc_no). |
| Khối nguồn (D4:E17) | E4 tầng nguồn chính, E5 bảng nguồn chính, E6 = tên nguồn chính ghép công thức, E7 nguồn phụ, E8 tags dbt, E9 tuần làm, E10 bẫy, E11 gold tiêu thụ, E12 = số test dbt (đếm cột J có nội dung). |
| Materialization | view cho staging nhẹ; table khi có window function trên mọi phiên bản bronze; snapshot cho snp_sales_order; oc_scope rebuild mỗi run theo var snapshot_id. |

## Danh mục model
|   |   |   |   |   |   |   |   |
|---|---|---|---|---|---|---|---|
| STT | Model | Materialization | SCD | Grain | Nguồn chính | Gold tiêu thụ | Tuần |
| 1 | stg_sales_order | table | Type 1 + Type 3 (tính lại từ mọi phiên bản bronze) | 1 dòng / oc_no hiện hành | bronze.wfx_sales_order | dim_order, snp_sales_order, oc_scope | Tuần 2 |
| 2 | snp_sales_order | snapshot (strategy check) | Type 2 | 1 dòng / (oc_no, phiên bản dbt) | silver.stg_sales_order | dim_order | Tuần 2 |
| 3 | stg_sales_order_color_size | view | Type 1 | 1 dòng / (oc, màu, size) | bronze.wfx_sales_order_color_size | dim_order.colors_json | Tuần 2 |
| 4 | stg_article | table | Type 1 | 1 dòng / article_code | bronze.article | dim_article | Tuần 2 |
| 5 | stg_factory | view | Type 1 | 1 dòng / factory_code | bronze.factory | dim_factory | Tuần 2 |
| 6 | stg_factory_assignment | table | Type 1 | 1 dòng / (oc_no, division_code) | bronze.strip_factory_detail | dim_order 3 cặp factory | Tuần 2 |
| 7 | stg_planning_fppo | table | Type 1 + Type 3 | 1 dòng / dòng FPPO (strip_schedule_detail_id) | bronze.fppo | stg_dye_fpo, step 3 plan (phase 2) | Tuần 2 (land), dùng tuần 4 |
| 8 | stg_dye_fpo | table | Type 1 | 1 dòng / wfx_fpo_num (lệnh nhuộm) | silver.stg_planning_fppo | step 4, 5, 6 (tuần 4 / phase 2) | Tuần 4 |
| 9 | stg_recipe_link | table | Type 0 + is_deleted | 1 dòng / (wfx_fppo_num, wfx_recipe_id) | bronze.fppo_recipe_linked | step 6 LAB | Tuần 4 |
| 10 | stg_process_map | view | Type 1 | 1 dòng / process_code | bronze.fppo_output | stg_bom_routing, dim_step | Tuần 2 |
| 11 | stg_fppo_line | table | Type 1 + Type 3 | 1 dòng / dòng FPPOOutput hiện hành (line) | bronze.fppo_output | fct_step_status 2, 7–10, 15–20; fct_step_detail | Tuần 2 |
| 12 | stg_output_ticket | view | Type 1 | 1 dòng / phiếu sản lượng hiện hành | bronze.production_output | fct_step_detail; macro count_rule | Tuần 2 |
| 13 | hist_output_ticket_status | table (rebuild mỗi run) | Type 4 | 1 dòng / (ticket_id, lần đổi status) | bronze.production_output | câu hỏi BA 4; stg_output_ticket.observed_confirm_at | Tuần 2 |
| 14 | stg_bom_routing | table | Type 2 có sẵn trong nguồn | 1 dòng / (wfx_bom_id, phiên bản bom_data_id) | bronze.bom_data | stg_fppo_line, step 7–10 | Tuần 4 |
| 15 | stg_rmpo_line | table | Type 0 | 1 dòng / dòng RMPO (po, article, màu, size) | bronze.wfx_po_article | step 1, 14 | Phase 2 (tuỳ chọn tuần 4) |
| 16 | stg_rm_import | table | Type 0 + is_deleted | 1 dòng / dòng phiếu nhập | bronze.import_article | step 1 | Phase 2 |
| 17 | stg_gdi_dispatch | table | Type 0 + is_deleted | 1 dòng / dòng phiếu xuất mộc (GDI) | bronze.export_article | step 5 complete, 4 | Tuần 4 |
| 18 | stg_gdn | table | Type 0 | 1 dòng / dòng phiếu GDN | bronze.wfx_gdn (phase 2) | step 2-start, 4 | Phase 2 |
| 19 | stg_grn | table | Type 0 | 1 dòng / dòng phiếu GRN | bronze.wfx_grn_summary (phase 2) | step 3, 5-start, 11, 12, 14 | Phase 2 |
| 20 | oc_scope | table | — (bảng điều khiển) | 1 dòng / (snapshot_id, oc_no) | silver.stg_sales_order | mọi fct_* | Tuần 3 |

## Mục lục model
[Model](#silverModel) · [stg_sales_order](#silverstg_sales_order) · [snp_sales_order](#silversnp_sales_order) · [stg_sales_order_color_size](#silverstg_sales_order_color_size) · [stg_article](#silverstg_article) · [stg_factory](#silverstg_factory) · [stg_factory_assignment](#silverstg_factory_assignment) · [stg_planning_fppo](#silverstg_planning_fppo) · [stg_dye_fpo](#silverstg_dye_fpo) · [stg_recipe_link](#silverstg_recipe_link) · [stg_process_map](#silverstg_process_map) · [stg_fppo_line](#silverstg_fppo_line) · [stg_output_ticket](#silverstg_output_ticket) · [hist_output_ticket_status](#silverhist_output_ticket_status) · [stg_bom_routing](#silverstg_bom_routing) · [stg_rmpo_line](#silverstg_rmpo_line) · [stg_rm_import](#silverstg_rm_import) · [stg_gdi_dispatch](#silverstg_gdi_dispatch) · [stg_gdn](#silverstg_gdn) · [stg_grn](#silverstg_grn) · [oc_scope](#silveroc_scope)

## silver.stg_sales_order
*table · 1 dòng / oc_no hiện hành · Type 1 + Type 3 (tính lại từ mọi phiên bản bronze)*

| Thuộc tính | Giá trị |
|---|---|
| Tầng | silver |
| Tầng nguồn chính | bronze |
| Database | LoomlineDW |
| Bảng nguồn chính | wfx_sales_order |
| Schema | silver |
| Model | stg_sales_order |
| Nguồn phụ | — |
| tags dbt | orders, daily |
| Tuần làm | Tuần 2 |
| Materialization | table |
| Bẫy dữ liệu | Dedupe 130 dòng trùng; Status không tin; RevisionCode bỏ |
| Grain | 1 dòng / oc_no hiện hành |
| Gold tiêu thụ | dim_order, snp_sales_order, oc_scope |
| Kiểu SCD | Type 1 + Type 3 (tính lại từ mọi phiên bản bronze) |
| Khoá | oc_no |

**Cột (22)**

| STT | Cột | Kiểu | Nguồn tầng | Nguồn bảng | Nguồn cột | Loại | Biểu thức / xử lý | Test dbt | Ghi chú |
|---|---|---|---|---|---|---|---|---|---|
| 1 | oc_no | nvarchar(50) | bronze | wfx_sales_order | delivery_oc_no | key | delivery_oc_no WHERE _is_current = 1 AND _op <> 'D' | unique, not_null |  |
| 2 | main_oc_no | nvarchar(50) | bronze | wfx_sales_order | main_oc_no | passthrough |  | not_null | gom về TnaOrder |
| 3 | customer_account | nvarchar(100) | bronze | wfx_sales_order | customer_account | passthrough |  |  |  |
| 4 | customer_name | nvarchar(200) | bronze | wfx_sales_order | customer_name | passthrough |  |  | TnaOrder.Buyer |
| 5 | style_code | nvarchar(100) | bronze | wfx_sales_order | style_code | passthrough |  |  | không có bảng Style riêng |
| 6 | style_name | nvarchar(200) | bronze | wfx_sales_order | style_name | passthrough |  |  |  |
| 7 | product_type | nvarchar(100) | bronze | wfx_sales_order | product_type | passthrough |  | accepted_values Apparel, Textiles/Fabric (warn) | lọc theo gold.config |
| 8 | oc_company | nvarchar(50) | bronze | wfx_sales_order | oc_company | passthrough |  |  |  |
| 9 | oc_division | nvarchar(50) | bronze | wfx_sales_order | oc_division | passthrough |  |  |  |
| 10 | season | nvarchar(50) | bronze | wfx_sales_order | season | passthrough |  |  |  |
| 11 | sales_group | nvarchar(10) | bronze | wfx_sales_order | delivery_oc_no | derived | CASE LEFT(oc_no,3) WHEN 'XKA' THEN 'WGS' WHEN 'XKB' THEN 'AGS1' WHEN 'XKD' THEN 'AGS2' END |  | gold.config Order.SaleGroupMapping |
| 12 | order_qty | decimal(18,4) | bronze | wfx_sales_order | order_qty | passthrough |  | not_null |  |
| 13 | delivery_date | date | bronze | wfx_sales_order | buyer_delivery_date | passthrough | CAST(buyer_delivery_date AS date) | not_null |  |
| 14 | status | nvarchar(50) | bronze | wfx_sales_order | status | passthrough |  | accepted_values | Saved/Confirmed/Closed/Shipped/Cancelled/Part Ship/Rejected |
| 15 | merchandiser | nvarchar(100) | bronze | wfx_sales_order | merchandiser | passthrough |  |  | TnaOrder.SalesName prefill |
| 16 | fob_pcs | nvarchar(50) | bronze | wfx_sales_order | fob_pcs | passthrough |  |  |  |
| 17 | delivery_date_original | date | bronze | wfx_sales_order | buyer_delivery_date | scd3 | FIRST_VALUE(delivery_date) OVER (PARTITION BY oc_no ORDER BY _valid_from) |  | Type 3: giá trị đầu tiên |
| 18 | delivery_date_prev | date | bronze | wfx_sales_order | buyer_delivery_date | scd3 | LAG(delivery_date) của lần đổi gần nhất |  | Type 3 |
| 19 | delivery_change_count | int | bronze | wfx_sales_order | buyer_delivery_date | scd3 | COUNT(DISTINCT delivery_date) - 1 trên mọi phiên bản |  |  |
| 20 | order_qty_original | decimal(18,4) | bronze | wfx_sales_order | order_qty | scd3 | FIRST_VALUE(order_qty) OVER (PARTITION BY oc_no ORDER BY _valid_from) |  |  |
| 21 | is_completed_for_backfill | bit | silver | stg_sales_order | status, delivery_date | derived | status IN ('Closed','Shipped') OR (DATEADD(day,60,delivery_date) < GETDATE() AND status <> 'Cancelled') |  | quy tắc backfill |
| 22 | _snapshot_id | char(13) | bronze | wfx_sales_order | _snapshot_id | tech |  |  |  |

## silver.snp_sales_order
*snapshot (strategy check) · 1 dòng / (oc_no, phiên bản dbt) · Type 2*

| Thuộc tính | Giá trị |
|---|---|
| Tầng | silver |
| Tầng nguồn chính | silver |
| Database | LoomlineDW |
| Bảng nguồn chính | stg_sales_order |
| Schema | silver |
| Model | snp_sales_order |
| Nguồn phụ | — |
| tags dbt | orders |
| Tuần làm | Tuần 2 |
| Materialization | snapshot (strategy check) |
| Bẫy dữ liệu | Không dùng timestamp theo RevisionDate vì RevisionCode không đổi |
| Grain | 1 dòng / (oc_no, phiên bản dbt) |
| Gold tiêu thụ | dim_order |
| Kiểu SCD | Type 2 |
| Khoá | oc_no, dbt_valid_from |

**Cột (9)**

| STT | Cột | Kiểu | Nguồn tầng | Nguồn bảng | Nguồn cột | Loại | Biểu thức / xử lý | Test dbt | Ghi chú |
|---|---|---|---|---|---|---|---|---|---|
| 1 | oc_no | nvarchar(50) | silver | stg_sales_order | oc_no | key | unique_key |  |  |
| 2 | delivery_date | date | silver | stg_sales_order | delivery_date | passthrough | check_cols |  |  |
| 3 | order_qty | decimal(18,4) | silver | stg_sales_order | order_qty | passthrough | check_cols |  |  |
| 4 | status | nvarchar(50) | silver | stg_sales_order | status | passthrough | check_cols |  |  |
| 5 | customer_name | nvarchar(200) | silver | stg_sales_order | customer_name | passthrough |  |  |  |
| 6 | style_code | nvarchar(100) | silver | stg_sales_order | style_code | passthrough |  |  |  |
| 7 | dbt_scd_id | nvarchar(64) | silver |  |  | tech | dbt sinh | unique | order_sk |
| 8 | dbt_valid_from | datetime2 | silver |  |  | tech | dbt sinh | not_null |  |
| 9 | dbt_valid_to | datetime2 | silver |  |  | tech | dbt sinh; NULL = hiện hành |  |  |

## silver.stg_sales_order_color_size
*view · 1 dòng / (oc, màu, size) · Type 1*

| Thuộc tính | Giá trị |
|---|---|
| Tầng | silver |
| Tầng nguồn chính | bronze |
| Database | LoomlineDW |
| Bảng nguồn chính | wfx_sales_order_color_size |
| Schema | silver |
| Model | stg_sales_order_color_size |
| Nguồn phụ | bronze.wfx_sales_order |
| tags dbt | orders |
| Tuần làm | Tuần 2 |
| Materialization | view |
| Bẫy dữ liệu | — |
| Grain | 1 dòng / (oc, màu, size) |
| Gold tiêu thụ | dim_order.colors_json |
| Kiểu SCD | Type 1 |
| Khoá | color_size_id |

**Cột (8)**

| STT | Cột | Kiểu | Nguồn tầng | Nguồn bảng | Nguồn cột | Loại | Biểu thức / xử lý | Test dbt |
|---|---|---|---|---|---|---|---|---|
| 1 | color_size_id | int | bronze | wfx_sales_order_color_size | id | key |  | unique |
| 2 | oc_no | nvarchar(50) | bronze | wfx_sales_order | delivery_oc_no | derived | JOIN wfx_sales_order ON id = wfx_sales_order_id | relationships stg_sales_order |
| 3 | color_id | nvarchar(50) | bronze | wfx_sales_order_color_size | color_id | passthrough |  |  |
| 4 | color_name | nvarchar(100) | bronze | wfx_sales_order_color_size | color_name | passthrough |  |  |
| 5 | size_id | nvarchar(50) | bronze | wfx_sales_order_color_size | size_id | passthrough |  |  |
| 6 | size_name | nvarchar(50) | bronze | wfx_sales_order_color_size | size_name | passthrough |  |  |
| 7 | sku_qty | decimal(18,4) | bronze | wfx_sales_order_color_size | sku_qty | passthrough |  |  |
| 8 | kit_ratio | decimal(18,4) | bronze | wfx_sales_order_color_size | kit_ratio | passthrough |  |  |

## silver.stg_article
*table · 1 dòng / article_code · Type 1*

| Thuộc tính | Giá trị |
|---|---|
| Tầng | silver |
| Tầng nguồn chính | bronze |
| Database | LoomlineDW |
| Bảng nguồn chính | article |
| Schema | silver |
| Model | stg_article |
| Nguồn phụ | bronze.article_base_colors, article_base_sizes, material_compositions |
| tags dbt | ref, daily |
| Tuần làm | Tuần 2 |
| Materialization | table |
| Bẫy dữ liệu | Bẫy 5: mã WIP |
| Grain | 1 dòng / article_code |
| Gold tiêu thụ | dim_article |
| Kiểu SCD | Type 1 |
| Khoá | article_code |

**Cột (16)**

| STT | Cột | Kiểu | Nguồn tầng | Nguồn bảng | Nguồn cột | Loại | Biểu thức / xử lý | Test dbt | Ghi chú |
|---|---|---|---|---|---|---|---|---|---|
| 1 | article_id | int | bronze | article | id | key |  | unique |  |
| 2 | article_code | nvarchar(100) | bronze | article | article_code | key |  | not_null |  |
| 3 | article_name | nvarchar(500) | bronze | article | article_name | passthrough |  |  |  |
| 4 | wfx_article_id | decimal(18,0) | bronze | article | wfx_article_id | passthrough |  |  |  |
| 5 | category | nvarchar(100) | bronze | article | category | passthrough |  |  |  |
| 6 | product_group | nvarchar(100) | bronze | article | product_group | passthrough |  |  |  |
| 7 | product_sub_category | nvarchar(100) | bronze | article | product_sub_category | passthrough |  |  |  |
| 8 | material_type | nvarchar(100) | bronze | article | material_type | passthrough |  |  |  |
| 9 | fabric_material | nvarchar(200) | bronze | article | fabric_material | passthrough |  |  |  |
| 10 | purchase_uom | nvarchar(20) | bronze | article | purchase_uom | passthrough |  |  |  |
| 11 | storing_uom | nvarchar(20) | bronze | article | storing_uom | passthrough |  |  |  |
| 12 | is_wip_code | bit | bronze | article | article_code | derived | article_code LIKE '%HPFabric%' OR LIKE '%LPFabric%' OR LIKE '%Sewpcs%' |  | bẫy 5 |
| 13 | color_count | int | bronze | article_base_colors | id | derived | COUNT(*) GROUP BY article_id |  |  |
| 14 | size_count | int | bronze | article_base_sizes | id | derived | COUNT(*) GROUP BY article_id |  |  |
| 15 | composition | nvarchar(500) | bronze | material_compositions | fabric_content, percentage | derived | STRING_AGG(fabric_content + ' ' + percentage, '; ') |  |  |
| 16 | is_deleted | bit | bronze | article | deleted, _op | derived | deleted = 1 OR _op = 'D' |  |  |

## silver.stg_factory
*view · 1 dòng / factory_code · Type 1*

| Thuộc tính | Giá trị |
|---|---|
| Tầng | silver |
| Tầng nguồn chính | bronze |
| Database | LoomlineDW |
| Bảng nguồn chính | factory |
| Schema | silver |
| Model | stg_factory |
| Nguồn phụ | — |
| tags dbt | ref |
| Tuần làm | Tuần 2 |
| Materialization | view |
| Bẫy dữ liệu | — |
| Grain | 1 dòng / factory_code |
| Gold tiêu thụ | dim_factory |
| Kiểu SCD | Type 1 |
| Khoá | factory_code |

**Cột (7)**

| STT | Cột | Kiểu | Nguồn tầng | Nguồn bảng | Nguồn cột | Loại | Biểu thức / xử lý | Test dbt | Ghi chú |
|---|---|---|---|---|---|---|---|---|---|
| 1 | factory_code | nvarchar(50) | bronze | factory | code | key |  | unique, not_null |  |
| 2 | factory_name | nvarchar(200) | bronze | factory | name | passthrough |  |  |  |
| 3 | division_id | int | bronze | factory | division_id | passthrough |  |  | Master.Division rỗng trên mirror → seed |
| 4 | division_code | varchar(10) | silver | seed division | code | derived | seed: KNIT / DYE / SEW / YARN theo division_id |  |  |
| 5 | is_outsource | bit | bronze | factory | out_source | passthrough |  |  |  |
| 6 | is_virtual | bit | bronze | factory | virtual | passthrough |  |  |  |
| 7 | recipe_site | nvarchar(50) | bronze | factory | recipe_site | passthrough |  |  |  |

## silver.stg_factory_assignment
*table · 1 dòng / (oc_no, division_code) · Type 1*

| Thuộc tính | Giá trị |
|---|---|
| Tầng | silver |
| Tầng nguồn chính | bronze |
| Database | LoomlineDW |
| Bảng nguồn chính | strip_factory_detail |
| Schema | silver |
| Model | stg_factory_assignment |
| Nguồn phụ | bronze.strip_factory, silver.stg_factory |
| tags dbt | orders |
| Tuần làm | Tuần 2 |
| Materialization | table |
| Bẫy dữ liệu | — |
| Grain | 1 dòng / (oc_no, division_code) |
| Gold tiêu thụ | dim_order 3 cặp factory |
| Kiểu SCD | Type 1 |
| Khoá | oc_no, division_code |

**Cột (8)**

| STT | Cột | Kiểu | Nguồn tầng | Nguồn bảng | Nguồn cột | Loại | Biểu thức / xử lý | Test dbt |
|---|---|---|---|---|---|---|---|---|
| 1 | oc_no | nvarchar(50) | bronze | strip_factory_detail | oc_no | key |  | not_null |
| 2 | division_code | varchar(10) | silver | stg_factory | division_code | key | JOIN strip_factory ON strip_factory_id → factory_id → stg_factory |  |
| 3 | factory_code | nvarchar(50) | silver | stg_factory | factory_code | derived | factory có Σ quantity lớn nhất theo (oc_no, division) |  |
| 4 | factory_name | nvarchar(200) | silver | stg_factory | factory_name | derived |  |  |
| 5 | por_id | int | bronze | strip_factory | por_id | passthrough |  |  |
| 6 | assigned_qty | decimal(18,4) | bronze | strip_factory_detail | quantity | derived | SUM(quantity) |  |
| 7 | plan_start_date | date | bronze | strip_factory | start_date | derived | MIN(start_date) |  |
| 8 | plan_end_date | date | bronze | strip_factory | end_date | derived | MAX(end_date) |  |

## silver.stg_planning_fppo
*table · 1 dòng / dòng FPPO (strip_schedule_detail_id) · Type 1 + Type 3*

| Thuộc tính | Giá trị |
|---|---|
| Tầng | silver |
| Tầng nguồn chính | bronze |
| Database | LoomlineDW |
| Bảng nguồn chính | fppo |
| Schema | silver |
| Model | stg_planning_fppo |
| Nguồn phụ | — |
| tags dbt | plan |
| Tuần làm | Tuần 2 (land), dùng tuần 4 |
| Materialization | table |
| Bẫy dữ liệu | Bẫy 2: FPO nhiều dòng process |
| Grain | 1 dòng / dòng FPPO (strip_schedule_detail_id) |
| Gold tiêu thụ | stg_dye_fpo, step 3 plan (phase 2) |
| Kiểu SCD | Type 1 + Type 3 |
| Khoá | strip_schedule_detail_id |

**Cột (21)**

| STT | Cột | Kiểu | Nguồn tầng | Nguồn bảng | Nguồn cột | Loại | Biểu thức / xử lý | Test dbt | Ghi chú |
|---|---|---|---|---|---|---|---|---|---|
| 1 | strip_schedule_detail_id | int | bronze | fppo | strip_schedule_detail_id | key |  | unique | khoá tự nhiên |
| 2 | fppo_id | int | bronze | fppo | id | passthrough |  |  | surrogate |
| 3 | oc_no | nvarchar(50) | bronze | fppo | summary_oc_no | passthrough |  |  |  |
| 4 | wfx_fpo_num | nvarchar(50) | bronze | fppo | wfx_fpo_num | passthrough |  |  |  |
| 5 | wfx_fppo_num | nvarchar(50) | bronze | fppo | wfx_fppo_num | passthrough |  |  | không duy nhất |
| 6 | process_code | nvarchar(20) | bronze | fppo | process_code | passthrough |  |  |  |
| 7 | mapped_process_code | nvarchar(20) | bronze | fppo | mapped_process_code | passthrough |  |  |  |
| 8 | kind | varchar(10) | bronze | fppo | process_code | derived | CASE WHEN process_code LIKE 'KNIT%' THEN 'KNIT' WHEN LIKE 'DYEP%' THEN 'DYE' ELSE 'SEW' END |  |  |
| 9 | article_code | nvarchar(100) | bronze | fppo | article_code | passthrough |  |  |  |
| 10 | color_code | nvarchar(50) | bronze | fppo | color_code | passthrough |  |  |  |
| 11 | job_order_no | nvarchar(50) | bronze | fppo | job_order_no | passthrough |  |  |  |
| 12 | plan_qty | decimal(18,4) | bronze | fppo | qty | passthrough |  |  |  |
| 13 | uom | nvarchar(20) | bronze | fppo | uom | passthrough |  |  |  |
| 14 | plan_start_date | date | bronze | fppo | plan_start_date | passthrough |  |  |  |
| 15 | plan_end_date | date | bronze | fppo | plan_end_date | passthrough |  |  |  |
| 16 | wfx_fppo_status | nvarchar(50) | bronze | fppo | wfx_fppo_status | passthrough |  |  |  |
| 17 | wfx_synced | int | bronze | fppo | wfx_synced | passthrough |  |  |  |
| 18 | execution_factory_code | nvarchar(50) | bronze | fppo | execution_factory_code | passthrough |  |  |  |
| 19 | plan_qty_original | decimal(18,4) | bronze | fppo | qty | scd3 | FIRST_VALUE(qty) OVER (PARTITION BY strip_schedule_detail_id ORDER BY _valid_from) |  | Type 3 |
| 20 | is_active | bit | bronze | fppo | is_active | passthrough |  |  |  |
| 21 | is_deleted | bit | bronze | fppo | _op | derived | _op = 'D' |  |  |

## silver.stg_dye_fpo
*table · 1 dòng / wfx_fpo_num (lệnh nhuộm) · Type 1*

| Thuộc tính | Giá trị |
|---|---|
| Tầng | silver |
| Tầng nguồn chính | silver |
| Database | LoomlineDW |
| Bảng nguồn chính | stg_planning_fppo |
| Schema | silver |
| Model | stg_dye_fpo |
| Nguồn phụ | — |
| tags dbt | plan, dyeing |
| Tuần làm | Tuần 4 |
| Materialization | table |
| Bẫy dữ liệu | Bẫy 2 |
| Grain | 1 dòng / wfx_fpo_num (lệnh nhuộm) |
| Gold tiêu thụ | step 4, 5, 6 (tuần 4 / phase 2) |
| Kiểu SCD | Type 1 |
| Khoá | wfx_fpo_num |

**Cột (11)**

| STT | Cột | Kiểu | Nguồn tầng | Nguồn bảng | Nguồn cột | Loại | Biểu thức / xử lý | Test dbt | Ghi chú |
|---|---|---|---|---|---|---|---|---|---|
| 1 | wfx_fpo_num | nvarchar(50) | silver | stg_planning_fppo | wfx_fpo_num | key | WHERE kind = 'DYE' GROUP BY wfx_fpo_num | unique |  |
| 2 | oc_no | nvarchar(50) | silver | stg_planning_fppo | oc_no | derived | MAX(oc_no) |  |  |
| 3 | article_code_repr | nvarchar(100) | silver | stg_planning_fppo | article_code | derived | article_code của dòng Finishing (DYEP-00001/00010), fallback dòng đầu |  | thành phẩm nhuộm |
| 4 | color_repr | nvarchar(50) | silver | stg_planning_fppo | color_code | derived | màu của dòng Finishing |  |  |
| 5 | job_order_no | nvarchar(50) | silver | stg_planning_fppo | job_order_no | derived | MAX(job_order_no) |  |  |
| 6 | fppo_list | nvarchar(max) | silver | stg_planning_fppo | wfx_fppo_num | derived | STRING_AGG(wfx_fppo_num, ',') |  |  |
| 7 | has_hp | bit | silver | stg_planning_fppo | process_code | derived | MAX(CASE WHEN process_code IN ('DYEP-00002','DYEP-00009') THEN 1 END) |  |  |
| 8 | has_lp | bit | silver | stg_planning_fppo | process_code | derived | MAX(… IN ('DYEP-00003','DYEP-00008')) |  |  |
| 9 | has_finishing | bit | silver | stg_planning_fppo | process_code | derived | MAX(… IN ('DYEP-00001','DYEP-00010')) |  |  |
| 10 | plan_qty_finishing | decimal(18,4) | silver | stg_planning_fppo | plan_qty | derived | plan_qty của dòng Finishing; không SUM các dòng |  | bẫy 2 |
| 11 | line_count | int | silver | stg_planning_fppo | strip_schedule_detail_id | derived | COUNT(*) |  |  |

## silver.stg_recipe_link
*table · 1 dòng / (wfx_fppo_num, wfx_recipe_id) · Type 0 + is_deleted*

| Thuộc tính | Giá trị |
|---|---|
| Tầng | silver |
| Tầng nguồn chính | bronze |
| Database | LoomlineDW |
| Bảng nguồn chính | fppo_recipe_linked |
| Schema | silver |
| Model | stg_recipe_link |
| Nguồn phụ | — |
| tags dbt | plan, dyeing |
| Tuần làm | Tuần 4 |
| Materialization | table |
| Bẫy dữ liệu | Bẫy 9: WFXSyncedDate là UTC |
| Grain | 1 dòng / (wfx_fppo_num, wfx_recipe_id) |
| Gold tiêu thụ | step 6 LAB |
| Kiểu SCD | Type 0 + is_deleted |
| Khoá | wfx_fppo_num, wfx_recipe_id |

**Cột (13)**

| STT | Cột | Kiểu | Nguồn tầng | Nguồn bảng | Nguồn cột | Loại | Biểu thức / xử lý | Test dbt | Ghi chú |
|---|---|---|---|---|---|---|---|---|---|
| 1 | recipe_link_id | int | bronze | fppo_recipe_linked | id | key |  | unique |  |
| 2 | oc_no | nvarchar(50) | bronze | fppo_recipe_linked | summary_oc_no | passthrough |  |  |  |
| 3 | wfx_fppo_num | nvarchar(50) | bronze | fppo_recipe_linked | wfx_fppo_num | passthrough |  | not_null |  |
| 4 | wfx_fpo_num | nvarchar(50) | silver | stg_planning_fppo | wfx_fpo_num | derived | JOIN theo wfx_fppo_num |  |  |
| 5 | wfx_recipe_id | int | bronze | fppo_recipe_linked | wfx_recipe_id | passthrough |  |  |  |
| 6 | wfx_recipe_code | nvarchar(50) | bronze | fppo_recipe_linked | wfx_recipe_code | passthrough |  |  |  |
| 7 | recipe_name | nvarchar(200) | bronze | fppo_recipe_linked | recipe_name | passthrough |  |  | detail.Material |
| 8 | recipe_site | nvarchar(50) | bronze | fppo_recipe_linked | recipe_site | passthrough |  |  |  |
| 9 | wfx_synced | bit | bronze | fppo_recipe_linked | wfx_synced | passthrough |  |  |  |
| 10 | wfx_synced_at_vn | datetime2 | bronze | fppo_recipe_linked | wfx_synced_date | derived | DATEADD(hour, 7, wfx_synced_date) |  | bẫy 9 |
| 11 | recipe_state | varchar(20) | bronze | fppo_recipe_linked | wfx_synced, is_active | derived | CASE WHEN is_active = 0 THEN 'NoRecipe' WHEN wfx_synced = 1 THEN 'RecipeTransferred' ELSE 'RecipeAttached' END | accepted_values |  |
| 12 | is_active | bit | bronze | fppo_recipe_linked | is_active | passthrough |  |  |  |
| 13 | is_deleted | bit | bronze | fppo_recipe_linked | _op | derived | _op = 'D' |  |  |

## silver.stg_process_map
*view · 1 dòng / process_code · Type 1*

| Thuộc tính | Giá trị |
|---|---|
| Tầng | silver |
| Tầng nguồn chính | bronze |
| Database | LoomlineDW |
| Bảng nguồn chính | fppo_output |
| Schema | silver |
| Model | stg_process_map |
| Nguồn phụ | seed process_kind |
| tags dbt | ref |
| Tuần làm | Tuần 2 |
| Materialization | view |
| Bẫy dữ liệu | Master.Process rỗng trên mirror |
| Grain | 1 dòng / process_code |
| Gold tiêu thụ | stg_bom_routing, dim_step |
| Kiểu SCD | Type 1 |
| Khoá | process_code |

**Cột (5)**

| STT | Cột | Kiểu | Nguồn tầng | Nguồn bảng | Nguồn cột | Loại | Biểu thức / xử lý | Test dbt |
|---|---|---|---|---|---|---|---|---|
| 1 | process_id | decimal(18,0) | bronze | fppo_output | process_id | key | SELECT DISTINCT | unique |
| 2 | process_code | nvarchar(20) | bronze | fppo_output | process_code | key |  | unique |
| 3 | process_name | nvarchar(200) | bronze | fppo_output | process_name | passthrough | MAX(process_name) |  |
| 4 | kind | varchar(10) | silver | seed process_kind | kind | derived | HP / LP / FIN / KNIT / CUT / EMB / PRN / SEW / FINS / PACK / WASH theo tiền tố | accepted_values |
| 5 | workshop | varchar(10) | silver | seed process_kind | workshop | derived | KNIT / DYE / SEW |  |

## silver.stg_fppo_line
*table · 1 dòng / dòng FPPOOutput hiện hành (line) · Type 1 + Type 3*

| Thuộc tính | Giá trị |
|---|---|
| Tầng | silver |
| Tầng nguồn chính | bronze |
| Database | LoomlineDW |
| Bảng nguồn chính | fppo_output |
| Schema | silver |
| Model | stg_fppo_line |
| Nguồn phụ | silver.stg_bom_routing, stg_process_map |
| tags dbt | txn, knitting, sewing, dyeing |
| Tuần làm | Tuần 2 |
| Materialization | table |
| Bẫy dữ liệu | Bẫy 1 grain Nhuộm; 3 PORId phát hành lại; 5 mã WIP |
| Grain | 1 dòng / dòng FPPOOutput hiện hành (line) |
| Gold tiêu thụ | fct_step_status 2, 7–10, 15–20; fct_step_detail |
| Kiểu SCD | Type 1 + Type 3 |
| Khoá | fppo_output_id |

**Cột (29)**

| STT | Cột | Kiểu | Nguồn tầng | Nguồn bảng | Nguồn cột | Loại | Biểu thức / xử lý | Test dbt | Ghi chú |
|---|---|---|---|---|---|---|---|---|---|
| 1 | fppo_output_id | int | bronze | fppo_output | id | key |  | unique | surrogate nguồn, dùng join phiếu |
| 2 | line_key | nvarchar(200) | bronze | fppo_output | wfx_fppo_num, process_code, color_code | derived | CONCAT_WS('\|', wfx_fppo_num, process_code, color_code) | not_null | khoá line Đan/May |
| 3 | oc_no | nvarchar(50) | bronze | fppo_output | oc_no | passthrough |  | not_null |  |
| 4 | wfx_fpo_num | nvarchar(50) | bronze | fppo_output | wfx_fpo_num | passthrough |  |  | grain Nhuộm |
| 5 | wfx_fppo_num | nvarchar(50) | bronze | fppo_output | wfx_fppo_num | passthrough |  |  | grain Đan/May |
| 6 | por_id | int | bronze | fppo_output | por_id | passthrough |  |  |  |
| 7 | por_no | nvarchar(50) | bronze | fppo_output | por_no | passthrough |  |  |  |
| 8 | process_id | decimal(18,0) | bronze | fppo_output | process_id | passthrough |  |  |  |
| 9 | process_code | nvarchar(20) | bronze | fppo_output | process_code | passthrough |  |  | KNIT-00001, DYEP-*, CUTT-00001 … |
| 10 | operation_id | int | bronze | fppo_output | operation_id | passthrough |  |  |  |
| 11 | operation_code | nvarchar(20) | bronze | fppo_output | operation_code | passthrough |  |  | 96, 162, 235 … |
| 12 | sort_index | int | bronze | fppo_output | sort_index | passthrough |  |  |  |
| 13 | is_final_operation | bit | bronze | fppo_output | is_final_operation | passthrough |  |  | dòng scope cho step 7/8/10 |
| 14 | line_role | varchar(10) | bronze | fppo_output | operation_code, is_final_operation | derived | CASE WHEN operation_code = '96' THEN 'op96' WHEN is_final_operation = 1 THEN 'final_op' ELSE 'other' END | accepted_values | chọn một dòng plan cho Nhuộm |
| 15 | workshop | varchar(10) | silver | stg_process_map | workshop | derived | JOIN theo process_code | not_null |  |
| 16 | article_code_raw | nvarchar(100) | bronze | fppo_output | article_code | passthrough |  |  | mã thô, có thể WIP |
| 17 | article_code | nvarchar(100) | silver | stg_bom_routing | base_article_code | derived | COALESCE(bom.base_article_code, article_code_raw) |  | bẫy 5 |
| 18 | bom_id | int | bronze | fppo_output | bom_id | passthrough |  |  |  |
| 19 | planned_qty | decimal(18,4) | bronze | fppo_output | planned_qty | passthrough |  |  | plan của chính dòng; Nhuộm không SUM |
| 20 | uom | nvarchar(20) | bronze | fppo_output | uom | passthrough |  |  |  |
| 21 | color_code | nvarchar(50) | bronze | fppo_output | color_code | passthrough |  |  |  |
| 22 | color | nvarchar(100) | bronze | fppo_output | color | passthrough |  |  |  |
| 23 | job_order_no | nvarchar(50) | bronze | fppo_output | job_order_no | passthrough |  |  | mẻ nhuộm |
| 24 | execution_factory_code | nvarchar(50) | bronze | fppo_output | execution_factory_code | passthrough |  |  |  |
| 25 | is_wip | bit | bronze | fppo_output | is_wip | passthrough |  |  | PACK-00001 là IsWip = 0 |
| 26 | por_reissue_rank | int | bronze | fppo_output | por_id, _valid_from | derived | ROW_NUMBER() OVER (PARTITION BY oc_no, por_id, process_code, color_code ORDER BY _valid_from DESC) |  | bẫy 3: rank 1 là plan hiện hành |
| 27 | plan_qty_original | decimal(18,4) | bronze | fppo_output | planned_qty | scd3 | FIRST_VALUE(planned_qty) OVER (PARTITION BY khoá tự nhiên ORDER BY _valid_from) |  | Type 3 |
| 28 | first_seen_at | datetime2 | bronze | fppo_output | _valid_from | scd3 | MIN(_valid_from) theo khoá tự nhiên |  |  |
| 29 | is_deleted | bit | bronze | fppo_output | _op | derived | _op = 'D' ở phiên bản hiện hành |  |  |

## silver.stg_output_ticket
*view · 1 dòng / phiếu sản lượng hiện hành · Type 1*

| Thuộc tính | Giá trị |
|---|---|
| Tầng | silver |
| Tầng nguồn chính | bronze |
| Database | LoomlineDW |
| Bảng nguồn chính | production_output |
| Schema | silver |
| Model | stg_output_ticket |
| Nguồn phụ | silver.hist_output_ticket_status |
| tags dbt | txn, knitting, sewing, dyeing |
| Tuần làm | Tuần 2 |
| Materialization | view |
| Bẫy dữ liệu | Bẫy 4 phiếu được đếm; 9 ngày phiếu |
| Grain | 1 dòng / phiếu sản lượng hiện hành |
| Gold tiêu thụ | fct_step_detail; macro count_rule |
| Kiểu SCD | Type 1 |
| Khoá | output_id |

**Cột (21)**

| STT | Cột | Kiểu | Nguồn tầng | Nguồn bảng | Nguồn cột | Loại | Biểu thức / xử lý | Test dbt | Ghi chú |
|---|---|---|---|---|---|---|---|---|---|
| 1 | output_id | int | bronze | production_output | id | key |  | unique | dedupe theo Id |
| 2 | fppo_output_id | int | bronze | production_output | fppo_output_id | passthrough |  | relationships stg_fppo_line |  |
| 3 | code | nvarchar(100) | bronze | production_output | code | passthrough |  |  | không làm khoá (GUID rỗng trùng) |
| 4 | made_qty | decimal(18,4) | bronze | production_output | made_qty | passthrough |  | not_null |  |
| 5 | movement_uom | nvarchar(20) | bronze | production_output | movement_uom | passthrough |  |  |  |
| 6 | status | tinyint | bronze | production_output | status | passthrough |  | accepted_values 0..4 | 0 New 1 Processing 2 Completed 3 OnHold 4 Cancelled |
| 7 | wfx_export_status | tinyint | bronze | production_output | wfx_export_status | passthrough |  | accepted_values 0..2 | 0 New 1 Transfered 2 Partially |
| 8 | input_date | datetime2 | bronze | production_output | input_date | passthrough |  | not_null | không bao giờ null |
| 9 | confirm_date | datetime2 | bronze | production_output | confirm_date | passthrough |  |  | null 9% phiếu Status 2 |
| 10 | wfx_export_date | datetime2 | bronze | production_output | wfx_export_date | passthrough |  |  |  |
| 11 | wfx_grn_date | datetime2 | bronze | production_output | wfx_grn_date | passthrough |  |  |  |
| 12 | wfx_grn_no | nvarchar(50) | bronze | production_output | wfx_grn_no | passthrough |  |  |  |
| 13 | shift | int | bronze | production_output | shift | passthrough |  |  |  |
| 14 | line_name | nvarchar(100) | bronze | production_output | line_name | passthrough |  |  |  |
| 15 | machine_code | nvarchar(50) | bronze | production_output | machine_code | passthrough |  |  |  |
| 16 | ticket_date | datetime2 | bronze | production_output | input_date, confirm_date, _src_modified_at, _src_created_at | derived | COALESCE(input_date, confirm_date, _src_modified_at, _src_created_at) | not_null | bẫy 9 |
| 17 | is_completed | bit | bronze | production_output | status | derived | status = 2 |  | đếm cho step 2, 9, 10, 15–20 |
| 18 | is_cancelled | bit | bronze | production_output | status | derived | status = 4 |  |  |
| 19 | is_wfx_transfered | bit | bronze | production_output | wfx_export_status | derived | wfx_export_status = 1 |  | đếm cho step 7, 8 |
| 20 | observed_confirm_at | datetime2 | silver | hist_output_ticket_status | observed_from | scd4 | observed_from của lần đầu status = 2 |  | Type 4 dẫn xuất |
| 21 | is_deleted | bit | bronze | production_output | _op | derived | _op = 'D' |  |  |

## silver.hist_output_ticket_status
*table (rebuild mỗi run) · 1 dòng / (ticket_id, lần đổi status) · Type 4*

| Thuộc tính | Giá trị |
|---|---|
| Tầng | silver |
| Tầng nguồn chính | bronze |
| Database | LoomlineDW |
| Bảng nguồn chính | production_output |
| Schema | silver |
| Model | hist_output_ticket_status |
| Nguồn phụ | — |
| tags dbt | txn |
| Tuần làm | Tuần 2 |
| Materialization | table (rebuild mỗi run) |
| Bẫy dữ liệu | 43 K phiếu Status 2 không ConfirmDate |
| Grain | 1 dòng / (ticket_id, lần đổi status) |
| Gold tiêu thụ | câu hỏi BA 4; stg_output_ticket.observed_confirm_at |
| Kiểu SCD | Type 4 |
| Khoá | ticket_id, observed_from |

**Cột (8)**

| STT | Cột | Kiểu | Nguồn tầng | Nguồn bảng | Nguồn cột | Loại | Biểu thức / xử lý | Test dbt | Ghi chú |
|---|---|---|---|---|---|---|---|---|---|
| 1 | ticket_id | int | bronze | production_output | id | key | mọi phiên bản bronze | not_null |  |
| 2 | status | tinyint | bronze | production_output | status | passthrough |  |  |  |
| 3 | prev_status | tinyint | bronze | production_output | status | scd4 | LAG(status) OVER (PARTITION BY id ORDER BY _valid_from) |  |  |
| 4 | wfx_export_status | tinyint | bronze | production_output | wfx_export_status | passthrough |  |  |  |
| 5 | made_qty | decimal(18,4) | bronze | production_output | made_qty | passthrough |  |  | số lượng tại phiên bản |
| 6 | observed_from | datetime2 | bronze | production_output | _valid_from | scd4 | _valid_from của phiên bản có status đổi (WHERE status <> prev_status OR prev IS NULL) | not_null |  |
| 7 | observed_to | datetime2 | bronze | production_output | _valid_from | scd4 | LEAD(observed_from) OVER (PARTITION BY ticket_id ORDER BY observed_from) |  | NULL = hiện hành |
| 8 | snapshot_id | char(13) | bronze | production_output | _snapshot_id | tech |  |  |  |

## silver.stg_bom_routing
*table · 1 dòng / (wfx_bom_id, phiên bản bom_data_id) · Type 2 có sẵn trong nguồn*

| Thuộc tính | Giá trị |
|---|---|
| Tầng | silver |
| Tầng nguồn chính | bronze |
| Database | LoomlineDW |
| Bảng nguồn chính | bom_data |
| Schema | silver |
| Model | stg_bom_routing |
| Nguồn phụ | bronze.bom_process, silver.stg_process_map |
| tags dbt | plan, dyeing |
| Tuần làm | Tuần 4 |
| Materialization | table |
| Bẫy dữ liệu | Bẫy 5 mã article gốc; 8 routing không cố định |
| Grain | 1 dòng / (wfx_bom_id, phiên bản bom_data_id) |
| Gold tiêu thụ | stg_fppo_line, step 7–10 |
| Kiểu SCD | Type 2 có sẵn trong nguồn |
| Khoá | bom_data_id |

**Cột (17)**

| STT | Cột | Kiểu | Nguồn tầng | Nguồn bảng | Nguồn cột | Loại | Biểu thức / xử lý | Test dbt | Ghi chú |
|---|---|---|---|---|---|---|---|---|---|
| 1 | bom_data_id | int | bronze | bom_data | id | key |  | unique | phiên bản BOM |
| 2 | wfx_bom_id | int | bronze | bom_data | wfx_bom_id | passthrough |  | not_null |  |
| 3 | base_article_code | nvarchar(100) | bronze | bom_data | wfx_article_code | passthrough |  |  | mã gốc có dấu gạch |
| 4 | wfx_article_id | decimal(18,0) | bronze | bom_data | wfx_article_id | passthrough |  |  |  |
| 5 | bom_no | nvarchar(50) | bronze | bom_data | bom_no | passthrough |  |  |  |
| 6 | color | nvarchar(100) | bronze | bom_data | color | passthrough |  |  |  |
| 7 | is_current_bom | bit | bronze | bom_data | id | derived | ROW_NUMBER() OVER (PARTITION BY wfx_bom_id ORDER BY id DESC) = 1 |  | Type 2 có sẵn |
| 8 | has_hp | bit | bronze | bom_process | process_id | derived | MAX(kind = 'HP') qua stg_process_map |  |  |
| 9 | has_lp | bit | bronze | bom_process | process_id | derived | MAX(kind = 'LP') |  |  |
| 10 | has_finishing | bit | bronze | bom_process | process_id | derived | MAX(kind = 'FIN') |  |  |
| 11 | hp_seq | int | bronze | bom_process | sequence | derived | MIN(sequence) WHERE kind = 'HP' |  |  |
| 12 | lp_seq | int | bronze | bom_process | sequence | derived | MIN(sequence) WHERE kind = 'LP' |  |  |
| 13 | fin_seq | int | bronze | bom_process | sequence | derived | MIN(sequence) WHERE kind = 'FIN' |  |  |
| 14 | lp_is_chain_head | bit | silver | stg_bom_routing | lp_seq, hp_seq | derived | lp_seq < ISNULL(hp_seq, 9999) |  | bẫy 8 |
| 15 | finish_pred | varchar(4) | silver | stg_bom_routing | fin_seq, hp_seq, lp_seq | derived | CASE WHEN fin_seq > hp_seq AND (lp_seq IS NULL OR hp_seq > lp_seq) THEN 'HP' WHEN fin_seq > lp_seq THEN 'LP' ELSE 'NONE' END | accepted_values | công đoạn trước Finish |
| 16 | bom_resolution | varchar(20) | silver | stg_bom_routing | base_article_code | derived | resolved / missing_bom / missing_article | accepted_values | đếm được fallback |
| 17 | is_deleted | bit | bronze | bom_data | _op | derived | _op = 'D' |  |  |

## silver.stg_rmpo_line
*table · 1 dòng / dòng RMPO (po, article, màu, size) · Type 0*

| Thuộc tính | Giá trị |
|---|---|
| Tầng | silver |
| Tầng nguồn chính | bronze |
| Database | LoomlineDW |
| Bảng nguồn chính | wfx_po_article |
| Schema | silver |
| Model | stg_rmpo_line |
| Nguồn phụ | bronze.wfx_po |
| tags dbt | txn, yarn |
| Tuần làm | Phase 2 (tuỳ chọn tuần 4) |
| Materialization | table |
| Bẫy dữ liệu | Bẫy 7 OCNum chuỗi gộp |
| Grain | 1 dòng / dòng RMPO (po, article, màu, size) |
| Gold tiêu thụ | step 1, 14 |
| Kiểu SCD | Type 0 |
| Khoá | wfx_po_id, article_code, color_code, size_code |

**Cột (14)**

| STT | Cột | Kiểu | Nguồn tầng | Nguồn bảng | Nguồn cột | Loại | Biểu thức / xử lý | Test dbt | Ghi chú |
|---|---|---|---|---|---|---|---|---|---|
| 1 | po_article_id | int | bronze | wfx_po_article | id | key |  | unique |  |
| 2 | po_no | nvarchar(50) | bronze | wfx_po | po_no | passthrough | JOIN wfx_po ON id = wfx_po_id | not_null |  |
| 3 | oc_no | nvarchar(50) | bronze | wfx_po | oc_num | derived | TRIM(value) FROM STRING_SPLIT(oc_num, ',') |  | bẫy 7: một dòng PO → nhiều oc_no |
| 4 | article_code | nvarchar(100) | bronze | wfx_po_article | article_code | passthrough |  |  |  |
| 5 | color_code | nvarchar(50) | bronze | wfx_po_article | color_code | passthrough |  |  |  |
| 6 | size_code | nvarchar(50) | bronze | wfx_po_article | size_code | passthrough |  |  |  |
| 7 | uom | nvarchar(20) | bronze | wfx_po_article | uom | passthrough |  |  |  |
| 8 | po_qty | decimal(18,4) | bronze | wfx_po_article | quantity | passthrough |  |  |  |
| 9 | receive_qty | decimal(18,4) | bronze | wfx_po_article | receive_qty | passthrough |  |  |  |
| 10 | product_group | nvarchar(100) | bronze | wfx_po_article | product_group | passthrough |  |  |  |
| 11 | is_yarn | bit | bronze | wfx_po_article | article_code | derived | article_code LIKE 'YRN-%' |  | gold.config Yarn.ArticlePrefix |
| 12 | po_status | nvarchar(50) | bronze | wfx_po | po_status | passthrough |  |  |  |
| 13 | supplier | nvarchar(200) | bronze | wfx_po | supplier | passthrough |  |  |  |
| 14 | in_house_date | date | bronze | wfx_po | in_house_date | passthrough |  |  |  |

## silver.stg_rm_import
*table · 1 dòng / dòng phiếu nhập · Type 0 + is_deleted*

| Thuộc tính | Giá trị |
|---|---|
| Tầng | silver |
| Tầng nguồn chính | bronze |
| Database | LoomlineDW |
| Bảng nguồn chính | import_article |
| Schema | silver |
| Model | stg_rm_import |
| Nguồn phụ | bronze.import |
| tags dbt | txn, yarn |
| Tuần làm | Phase 2 |
| Materialization | table |
| Bẫy dữ liệu | Bẫy 7 |
| Grain | 1 dòng / dòng phiếu nhập |
| Gold tiêu thụ | step 1 |
| Kiểu SCD | Type 0 + is_deleted |
| Khoá | import_article_id |

**Cột (15)**

| STT | Cột | Kiểu | Nguồn tầng | Nguồn bảng | Nguồn cột | Loại | Biểu thức / xử lý | Test dbt | Ghi chú |
|---|---|---|---|---|---|---|---|---|---|
| 1 | import_article_id | int | bronze | import_article | id | key |  | unique |  |
| 2 | import_code | nvarchar(100) | bronze | import | code | passthrough | JOIN import ON id = import_id | not_null |  |
| 3 | import_type | tinyint | bronze | import | type | passthrough |  |  | 0 ImportPO mới tính |
| 4 | note_status | tinyint | bronze | import | status | passthrough |  |  | 2 = xong |
| 5 | grn_date | datetime2 | bronze | import | wfx_grn_date, _src_modified_at, _src_created_at | derived | COALESCE(wfx_grn_date, _src_modified_at, _src_created_at) |  |  |
| 6 | wfx_grn_no | nvarchar(50) | bronze | import | wfx_grn_no | passthrough |  |  |  |
| 7 | oc_no | nvarchar(50) | bronze | import_article | oc_num | derived | STRING_SPLIT(oc_num, ',') |  | bẫy 7 |
| 8 | po_no | nvarchar(50) | bronze | import_article | po_no | passthrough |  |  |  |
| 9 | wfx_po_article_id | int | bronze | import_article | wfx_po_article_id | passthrough |  | relationships stg_rmpo_line |  |
| 10 | article_code | nvarchar(100) | bronze | import_article | article_code | passthrough |  |  |  |
| 11 | color_code | nvarchar(50) | bronze | import_article | color_code | passthrough |  |  |  |
| 12 | size_code | nvarchar(50) | bronze | import_article | size_code | passthrough |  |  |  |
| 13 | qty | decimal(18,4) | bronze | import_article | quantity | passthrough |  |  |  |
| 14 | uom | nvarchar(20) | bronze | import_article | uom | passthrough |  |  |  |
| 15 | is_deleted | bit | bronze | import_article | _op | derived | _op = 'D' |  |  |

## silver.stg_gdi_dispatch
*table · 1 dòng / dòng phiếu xuất mộc (GDI) · Type 0 + is_deleted*

| Thuộc tính | Giá trị |
|---|---|
| Tầng | silver |
| Tầng nguồn chính | bronze |
| Database | LoomlineDW |
| Bảng nguồn chính | export_article |
| Schema | silver |
| Model | stg_gdi_dispatch |
| Nguồn phụ | bronze.export |
| tags dbt | txn, dyeing |
| Tuần làm | Tuần 4 |
| Materialization | table |
| Bẫy dữ liệu | Bẫy 6 mã mộc; 7 chuỗi OC; 9 ngày |
| Grain | 1 dòng / dòng phiếu xuất mộc (GDI) |
| Gold tiêu thụ | step 5 complete, 4 |
| Kiểu SCD | Type 0 + is_deleted |
| Khoá | export_article_id |

**Cột (16)**

| STT | Cột | Kiểu | Nguồn tầng | Nguồn bảng | Nguồn cột | Loại | Biểu thức / xử lý | Test dbt | Ghi chú |
|---|---|---|---|---|---|---|---|---|---|
| 1 | export_article_id | int | bronze | export_article | id | key |  | unique |  |
| 2 | export_id | int | bronze | export | id | passthrough | JOIN export ON id = export_id | not_null |  |
| 3 | gdi_num | nvarchar(100) | bronze | export_article | gdi_num | passthrough |  |  |  |
| 4 | gdi_type | tinyint | bronze | export | gdi_type | passthrough |  |  | 4 = ProductionProcessOrderInput |
| 5 | note_status | tinyint | bronze | export | status | passthrough |  |  | 2 = TransfertoWFX |
| 6 | dispatch_date | datetime2 | bronze | export | sync_date_time, _src_created_at | derived | COALESCE(sync_date_time, _src_created_at) | not_null | bẫy 9 |
| 7 | wfx_fpo_num | nvarchar(50) | bronze | export_article | fpo_num | passthrough |  |  | khoá join duy nhất đúng |
| 8 | oc_no | nvarchar(50) | bronze | export_article | summary_oc | derived | STRING_SPLIT(summary_oc, ',') |  | bẫy 7 |
| 9 | article_code_raw | nvarchar(100) | bronze | export_article | article_code | passthrough |  |  | mã mộc |
| 10 | color_raw | nvarchar(50) | bronze | export_article | color_code | passthrough |  |  | GREIGE |
| 11 | qty | decimal(18,4) | bronze | export_article | quantity | passthrough |  |  | fact hiển thị |
| 12 | uom | nvarchar(20) | bronze | export_article | uom | passthrough |  |  |  |
| 13 | from_site | nvarchar(50) | bronze | export_article | from_site | passthrough |  |  |  |
| 14 | warehouse | nvarchar(50) | bronze | export_article | ware_house | passthrough |  |  |  |
| 15 | is_greige_store | bit | bronze | export_article | gdi_num | derived | gdi_num LIKE '%GFWH%' |  | gold.config Greige.StoreSegment |
| 16 | is_deleted | bit | bronze | export_article | _op | derived | _op = 'D' |  |  |

## silver.stg_gdn
*table · 1 dòng / dòng phiếu GDN · Type 0*

| Thuộc tính | Giá trị |
|---|---|
| Tầng | silver |
| Tầng nguồn chính | bronze |
| Database | LoomlineDW |
| Bảng nguồn chính | wfx_gdn (phase 2) |
| Schema | silver |
| Model | stg_gdn |
| Nguồn phụ | linked server thứ hai tới WFXGateway <wfx-gateway-host> |
| tags dbt | txn, gateway |
| Tuần làm | Phase 2 |
| Materialization | table |
| Bẫy dữ liệu | Site pattern từ gold.config |
| Grain | 1 dòng / dòng phiếu GDN |
| Gold tiêu thụ | step 2-start, 4 |
| Kiểu SCD | Type 0 |
| Khoá | gdn_line_id |

**Cột (11)**

| STT | Cột | Kiểu | Nguồn tầng | Nguồn bảng | Nguồn cột | Loại | Biểu thức / xử lý | Test dbt | Ghi chú |
|---|---|---|---|---|---|---|---|---|---|
| 1 | gdn_line_id | bigint | bronze | wfx_gdn | row_key | key | HASHBYTES trên (gdn_no, line) | unique |  |
| 2 | gdn_no | nvarchar(50) | bronze | wfx_gdn | gdn_no | passthrough |  |  |  |
| 3 | gdn_type | nvarchar(50) | bronze | wfx_gdn | type | passthrough |  |  | Production Process Order Input / Transfer to Site |
| 4 | site | nvarchar(50) | bronze | wfx_gdn | site | passthrough |  |  |  |
| 5 | wfx_fpo_num | nvarchar(50) | bronze | wfx_gdn | fpo | passthrough |  |  |  |
| 6 | wfx_fppo_num | nvarchar(50) | bronze | wfx_gdn | fppo | passthrough |  |  |  |
| 7 | doc_date | datetime2 | bronze | wfx_gdn | doc_date | passthrough |  |  |  |
| 8 | created_date | datetime2 | bronze | wfx_gdn | created_date | passthrough |  |  |  |
| 9 | cancelled_date | datetime2 | bronze | wfx_gdn | cancelled_date | passthrough |  |  | loại khi có |
| 10 | qty | decimal(18,4) | bronze | wfx_gdn | qty | passthrough |  |  |  |
| 11 | is_greige_site | bit | bronze | wfx_gdn | site | derived | site LIKE '%GFWH%' |  |  |

## silver.stg_grn
*table · 1 dòng / dòng phiếu GRN · Type 0*

| Thuộc tính | Giá trị |
|---|---|
| Tầng | silver |
| Tầng nguồn chính | bronze |
| Database | LoomlineDW |
| Bảng nguồn chính | wfx_grn_summary (phase 2) |
| Schema | silver |
| Model | stg_grn |
| Nguồn phụ | linked server thứ hai tới WFXGateway |
| tags dbt | txn, gateway |
| Tuần làm | Phase 2 |
| Materialization | table |
| Bẫy dữ liệu | Site pattern |
| Grain | 1 dòng / dòng phiếu GRN |
| Gold tiêu thụ | step 3, 5-start, 11, 12, 14 |
| Kiểu SCD | Type 0 |
| Khoá | grn_line_id |

**Cột (13)**

| STT | Cột | Kiểu | Nguồn tầng | Nguồn bảng | Nguồn cột | Loại | Biểu thức / xử lý | Test dbt | Ghi chú |
|---|---|---|---|---|---|---|---|---|---|
| 1 | grn_line_id | bigint | bronze | wfx_grn_summary | row_key | key | HASHBYTES trên (grn_no, line) | unique |  |
| 2 | grn_no | nvarchar(50) | bronze | wfx_grn_summary | grn_no | passthrough |  |  |  |
| 3 | grn_type | nvarchar(50) | bronze | wfx_grn_summary | type | passthrough |  |  | Production Process Order Output / Transfer from Site / ASN from Supplier |
| 4 | site | nvarchar(50) | bronze | wfx_grn_summary | site | passthrough |  |  | DF%GFWH, DF%FFWH, SF%FFWH, STRCWH |
| 5 | wfx_fpo_num | nvarchar(50) | bronze | wfx_grn_summary | fpo | passthrough |  |  |  |
| 6 | wfx_fppo_num | nvarchar(50) | bronze | wfx_grn_summary | fppo | passthrough |  |  |  |
| 7 | rmpo_no | nvarchar(50) | bronze | wfx_grn_summary | rmpo | passthrough |  |  | step 14 |
| 8 | article_code | nvarchar(100) | bronze | wfx_grn_summary | article | passthrough |  |  |  |
| 9 | color_code | nvarchar(50) | bronze | wfx_grn_summary | color | passthrough |  |  |  |
| 10 | doc_date | datetime2 | bronze | wfx_grn_summary | doc_date | passthrough |  |  |  |
| 11 | grn_date | datetime2 | bronze | wfx_grn_summary | date | passthrough |  |  |  |
| 12 | qty | decimal(18,4) | bronze | wfx_grn_summary | qty | passthrough |  |  |  |
| 13 | uom | nvarchar(20) | bronze | wfx_grn_summary | uom | passthrough |  |  |  |

## silver.oc_scope
*table · 1 dòng / (snapshot_id, oc_no) · — (bảng điều khiển)*

| Thuộc tính | Giá trị |
|---|---|
| Tầng | silver |
| Tầng nguồn chính | silver |
| Database | LoomlineDW |
| Bảng nguồn chính | stg_sales_order |
| Schema | silver |
| Model | oc_scope |
| Nguồn phụ | audit.snapshot_scope, audit.frozen_oc |
| tags dbt | orders, daily, backfill |
| Tuần làm | Tuần 3 |
| Materialization | table |
| Bẫy dữ liệu | — |
| Grain | 1 dòng / (snapshot_id, oc_no) |
| Gold tiêu thụ | mọi fct_* |
| Kiểu SCD | — (bảng điều khiển) |
| Khoá | snapshot_id, oc_no |

**Cột (9)**

| STT | Cột | Kiểu | Nguồn tầng | Nguồn bảng | Nguồn cột | Loại | Biểu thức / xử lý | Test dbt | Ghi chú |
|---|---|---|---|---|---|---|---|---|---|
| 1 | snapshot_id | char(13) | silver | var snapshot_id |  | key | {{ var('snapshot_id') }} | not_null |  |
| 2 | oc_no | nvarchar(50) | silver | stg_sales_order | oc_no | key |  | not_null |  |
| 3 | main_oc_no | nvarchar(50) | silver | stg_sales_order | main_oc_no | passthrough |  |  |  |
| 4 | delivery_date | date | silver | stg_sales_order | delivery_date | passthrough |  |  |  |
| 5 | delivery_month | char(7) | silver | stg_sales_order | delivery_date | derived | FORMAT(delivery_date, 'yyyy-MM') |  | partition backfill |
| 6 | reason | varchar(20) | silver | audit.snapshot_scope | reason | derived | window / status / recent_closed / named / backfill_month | accepted_values |  |
| 7 | in_daily_window | bit | silver | stg_sales_order | delivery_date | derived | delivery_date BETWEEN DATEADD(day,-90,@run_date) AND DATEADD(day,180,@run_date) |  |  |
| 8 | is_frozen | bit | silver | audit.frozen_oc | oc_no | derived | EXISTS (SELECT 1 FROM audit.frozen_oc f WHERE f.oc_no = oc_no) |  | loại khỏi daily |
| 9 | run_mode | varchar(10) | silver | var run_mode |  | tech | init / daily / backfill | accepted_values |  |
