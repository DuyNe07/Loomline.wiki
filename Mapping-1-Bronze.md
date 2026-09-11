> Nguồn: `Loomline_Mapping_1_Bronze.xlsx` (cập nhật 10/09/2026) · cột công thức đếm/ghép tên của file Excel được bỏ · định danh đã mask · xem [[Home]]

# Mapping tầng Bronze (22 bảng, 585 cột)

## Quy ước
| Mục | Nội dung |
|---|---|
| Quy ước bố cục | Mỗi sheet = một bảng. Ô B4:B17 và E4:E17 là metadata tách rời (tầng, database, schema, bảng …). Ô nền xanh nhạt là công thức ghép từ các ô rời, ví dụ B8 = B6&"."&B7 cho ra bronze.factory; B9 thêm database. Đừng gõ tay vào ô công thức, sửa ô nguồn của nó. |
| Bảng cột | Bắt đầu hàng 19 (header) và hàng 20 (dữ liệu) ở mọi sheet, nên công thức tham chiếu chéo giữa các sheet dùng cùng địa chỉ. Cột nền xanh nhạt là công thức theo hàng. |
| Sheet 1_Index | Tự đếm số cột và số cột theo vai trò từ từng sheet bằng công thức tham chiếu ô B14:B16 của sheet đó; thêm bảng mới thì thêm một dòng Index trỏ sang sheet mới. |
| Thêm cột vào một bảng | Thêm một hàng dưới bảng cột, điền tên và vai trò; các ô công thức cùng hàng kéo xuống; số đếm ở B14:B16 tự cập nhật (đếm tới hàng 400). |
| Tương thích | Chỉ dùng &, IF, COUNTA, COUNTIF, SUM nên mở được bằng Google Sheets (import xlsx) lẫn Excel; Google Sheets tính lại ngay khi mở. |
| Vai trò cột | key = trong khoá tự nhiên · hash = tham gia SHA2_256 · audit = CreatedDate/ModifiedDate/…UserId, loại khỏi hash, chép sang _src_* · surrogate = Id kỹ thuật của nguồn khi không phải khoá, giữ làm cột thường · tech = 8 cột Loomline thêm |
| Cột công thức theo hàng | H Hash? và I Key? = IF theo vai trò; J DDL = "["&E&"] "&F&NULL; K Hash expr = biểu thức ISNULL(CAST(… AS nvarchar(max)),'') cho CONCAT_WS. Copy cột J thành CREATE TABLE, cột K thành HASHBYTES. |
| Khối nguồn (D4:E17) | E4 linked server, E5 DB nguồn, E6 schema nguồn, E7 bảng nguồn, E8 = tên nguồn 4 phần ghép công thức, E9 schema land, E10 = land.<bảng> ghép công thức. |
| Diff biết scope | Op D chỉ sinh trong scope của snapshot (audit.snapshot_scope). Bảng nhóm R/O land trọn nên toàn bảng là scope. |

## Danh mục bảng
|   |   |   |   |   |   |   |   |   |
|---|---|---|---|---|---|---|---|---|
| STT | Bảng | Nhóm | DB nguồn | Bảng nguồn | Dòng 09/09 | Khoá tự nhiên | Cột OC scope | Tuần |
| 1 | article | R | TCMaster | Article | 92915 | Id | — (land trọn) | Tuần 2 |
| 2 | article_base_colors | R | TCMaster | ArticleBaseColors | 226854 | Id | — (land trọn) | Tuần 2 |
| 3 | article_base_sizes | R | TCMaster | ArticleBaseSizes | 197787 | Id | — (land trọn) | Tuần 2 |
| 4 | article_flex_fields | R | TCMaster | ArticleFlexFields | 346116 | Id | — (land trọn) | Tuần 2 |
| 5 | material_compositions | R | TCMaster | MaterialCompositions | 11298 | Id | — (land trọn) | Tuần 2 |
| 6 | factory | R | TCMaster | Factory | 19 | Code | — (land trọn) | Tuần 2 |
| 7 | wfx_sales_order | O | TCMaster | WFXSalesOrder | 29786 | Delivery_OC_No | Delivery_OC_No | Tuần 1 |
| 8 | wfx_sales_order_color_size | O | TCMaster | WFXSalesOrderColorSize | 143867 | Id | (qua WFXSalesOrderId) | Tuần 1 |
| 9 | fppo | P | TCPlanning | FPPO | 458538 | StripScheduleDetailId | SummaryOCNo | Tuần 2 |
| 10 | fppo_recipe_linked | P | TCPlanning | FPPORecipeLinked | 74637 | Id | SummaryOCNo | Tuần 2 |
| 11 | strip_factory | P | TCPlanning | StripFactory | 72213 | Id | (qua PORId) | Tuần 2 |
| 12 | strip_factory_detail | P | TCPlanning | StripFactoryDetail | 546609 | Id | OCNo | Tuần 2 |
| 13 | bom_data | P | TCIED | BOMData | 63279 | Id | — (land trọn) | Tuần 2 |
| 14 | bom_process | P | TCIED | BOMProcess | 130779 | BOMDataId, ProcessId, Sequence | — (land trọn) | Tuần 2 |
| 15 | fppo_output | T | TCProduction | FPPOOutput | 431701 | WFXFPPONum, OperationId, ColorCode | OCNo | Tuần 1 |
| 16 | production_output | T | TCProduction | ProductionOutput | 556304 | Id | (qua FPPOOutputId → OCNo) | Tuần 1 |
| 17 | wfx_po | T | TCBarcode | WfxPO | 8904 | PONo | OCNum (chuỗi gộp) | Tuần 1 |
| 18 | wfx_po_article | T | TCBarcode | WfxPOArticle | 23935 | WFXPOId, ArticleCode, ColorCode, SizeCode | (qua WFXPOId) | Tuần 1 |
| 19 | import | T | TCBarcode | Import | 47689 | Code | (qua ImportArticle.OCNum) | Tuần 1 |
| 20 | import_article | T | TCBarcode | ImportArticle | 53296 | Id | OCNum (chuỗi gộp) | Tuần 1 |
| 21 | export | T | TCBarcode | Export | 62180 | Code | (qua ExportArticle.SummaryOC) | Tuần 1 |
| 22 | export_article | T | TCBarcode | ExportArticle | 102906 | Id | SummaryOC (chuỗi gộp) | Tuần 1 |

## Chi tiết theo nhóm
- [[Nhóm R · tham chiếu|Mapping-1-Bronze-R]]
- [[Nhóm O · đơn hàng|Mapping-1-Bronze-O]]
- [[Nhóm P · kế hoạch|Mapping-1-Bronze-P]]
- [[Nhóm T · giao dịch|Mapping-1-Bronze-T]]

Cột kỹ thuật chung (mọi bảng): `_hash` binary(32), `_op` char(1) S/I/U/D, `_valid_from`, `_valid_to`, `_is_current`, `_snapshot_id` char(13), `_src_created_at`, `_src_modified_at` — xem [[Ky-thuat-4-Dich-vu-du-lieu]] §4.3.

> ⚠️ Biểu thức hash trong file Excel (cột *Hash expr*) dùng `ISNULL(CAST(x AS nvarchar(max)),'')` — lệch với Tài liệu kỹ thuật §4.3 (NULL → `'∅'`). Xem [[Diem-lech-tai-lieu]] mục 7 trước khi viết `diff_template.sql.j2`.
