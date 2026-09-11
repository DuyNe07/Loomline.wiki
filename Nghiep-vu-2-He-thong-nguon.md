> Nguồn: `Loomline_Tai_lieu_nghiep_vu.docx` v1.0 (10/09/2026) · định danh khách/OC/IP đã được mask · xem [[Home]]

# 2. Bức tranh hệ thống nguồn

## 2.1. Các hệ thống liên quan

| **Hệ thống** | **DB / kênh** | **Chứa gì cho TnA** | **Loomline đọc thế nào** |
| --- | --- | --- | --- |
| WFX ERP | Qua Ambassador (gateway) → các service | Đơn hàng, FPO/FPPO, BOM, kho | Không đọc trực tiếp |
| Master service | TCMaster | WFXSalesOrder (đầu đơn), Article master, Factory | Mirror, linked server |
| Planning service | TCPlanning | FPPO (kế hoạch theo process), FPPORecipeLinked (công thức nhuộm), StripFactory (phân xưởng) | Mirror |
| Production service | TCProduction | FPPOOutput (line kế hoạch theo operation), ProductionOutput (phiếu sản lượng) | Mirror |
| Barcode service | TCBarcode | WfxPO/WfxPOArticle (RMPO), Import/ImportArticle (GRN sợi), Export/ExportArticle (GDI xuất mộc) | Mirror |
| IED service | TCIED | BOMData, BOMProcess (routing nhuộm, mã article gốc) | Mirror |
| WFXGateway | Server <wfx-gateway-host>, view dbo.GDN, dbo.GRNSummary (prod ERP, read-only) | Phiếu xuất/nhập kho WFX: GDN, GRN theo FPO/FPPO/site | Phase 2: linked server thứ hai; không có trong mirror |
| Report | DB Report (chỉ prod) | Bản copy lag của WFXGRNSummary; SP TnA_GDN/GRN chưa tồn tại | Không dùng |

## 2.2. Mười ba dataset .NET đang kéo và cột của chúng

Danh sách này là hợp đồng ngầm giữa TnA và các service nguồn (TnaDataSets + DTO row trong Shopfloor.EventBus). Cột của DTO chính là tập cột tối thiểu mà silver của Loomline phải có.

| **Dataset** | **Producer** | **Bảng nguồn** | **Cột DTO (chuẩn hoá thành cột silver)** |
| --- | --- | --- | --- |
| Master.SalesOrders | Master | WFXSalesOrder + ColorSize | Id, MainOCNo, DeliveryOCNo, CustomerName, StyleCode, StyleName, ProductType, OCDivision, OCCompany, OrderQty, BuyerDeliveryDate, Status, Merchandiser, FobPcs, RevisionDate, ColorSizes[ColorID, ColorName, SizeName, SkuQty] |
| Planning.Fppos | Planning | FPPO (IsActive, SummaryOCNo) | Id, SummaryOCNo, WFXFPONum, WFXFPPONum, ProcessCode, ArticleCode, ColorCode, ColorName, UOM, Qty, JobOrderNo, BOMId |
| Planning.RecipeLinks | Planning | FPPORecipeLinked (IsActive) | WFXFPPONum, WFXSynced, WFXSyncedDate (UTC), WFXRecipeCode, RecipeName |
| Planning.SewingFactory / KnittingFactory / DyeingFactory | Planning | StripFactory + StripFactoryDetail + Master.Factory (theo DivisionName) | OCNo, FactoryCode, FactoryName |
| Production.Fppos | Production | FPPOOutput | Id, OCNo, WFXFPONum, WFXFPPONum, ProcessCode, OperationCode, ProductGroup, ArticleCode, BOMId, PlannedQty, IsFinalOperation, SortIndex, ColorCode, Color, JobOrderNo, UOM, PORId, IsActive |
| Production.Outputs | Production | ProductionOutput | Id, FPPOOutputId, MadeQty, IsActive, IsCancelled, IsCompleted, IsProcessing, IsWfxTransferred, InputDate, ConfirmDate, WFXExportDate, WFXGRNDate, ModifiedDate, CreatedDate |
| Production.DyeProcessIdMap | Production | FPPOOutput distinct | ProcessId (decimal), ProcessCode |
| Barcode.RmpoLines | Barcode | WfxPO + WfxPOArticle | LineId, OCNum, OrderRefNum, PONo, POStatus, POCreationDate, ArticleCode, ArticleName, ColorCode, ColorName, SizeCode, Quantity, UOM |
| Barcode.RmImports | Barcode | Import + ImportArticle | OCNum, OrderRefNum, ArticleCode, ArticleName, ColorCode, ColorName, SizeCode, PONo, Quantity, UOM, WfxPOArticleId, WFXGRNDate, ModifiedDate, CreatedDate |
| Barcode.RmpoOcPresence | Barcode | WfxPO | OCNo |
| Barcode.GreigeGdiDispatches | Barcode | Export + ExportArticle | OCNo, WFXFPONum, GDINum, ArticleCode, ColorRaw, Qty, SyncDateTime, CreatedDate |
| IED (qua request riêng) | IED | BOMData + BOMProcess | WFXBOMId, WFXArticleCode, BOMProcesses[ProcessId, Sequence] |
| WFXGateway (qua Shopfloor.Core) | Production/Planning/Barcode | view GDN, GRNSummary | Site, GDNNo/GRNNo, Type, FPO, FPPO, SummaryOC, ArticleCode, Qty, CreatedDate/Date/DocDate, CancelledDate |

## 2.3. Hai mươi hai bảng mirror dùng cho Loomline (đo 09/09/2026)

| **Nhóm** | **DB.Bảng** | **Dòng** | **Khoá tự nhiên** | **Cách nguồn ghi** | **Nuôi step** |
| --- | --- | --- | --- | --- | --- |
| R | TCMaster.Article | 92.915 | Id (master, không xoá-ghi-lại); Code | Upsert từ WFX | dim_article; chuẩn hoá WIP |
| R | TCMaster.ArticleBaseColors | 226.854 | (ArticleId, ColorCode) | Upsert | dim_article màu |
| R | TCMaster.ArticleBaseSizes | 197.787 | (ArticleId, SizeCode) | Upsert | dim_article size |
| R | TCMaster.ArticleFlexFields | 346.116 | (ArticleId, FieldName) | Upsert | thuộc tính mở rộng |
| R | TCMaster.MaterialCompositions | 11.298 | (ArticleId, seq) | Upsert | dim_article |
| R | TCMaster.Factory | 19 | Code | Tay | dim_factory |
| O | TCMaster.WFXSalesOrder | 29.786 | Delivery_OC_No (130 dòng trùng do sync chồng) | Upsert so 39 thuộc tính; ghi đè | TnaOrder, dim_order, oc_scope |
| O | TCMaster.WFXSalesOrderColorSize | 143.867 | (WFXSalesOrderId, ColorID, SizeID) | Thay theo cha | ColorsJson |
| P | TCPlanning.FPPO | 458.538 | StripScheduleDetailId (unique); WFXFPPONum không duy nhất | Update tại chỗ; DeleteRange khi huỷ | 3, 4, 5, 6, FPO universe |
| P | TCPlanning.FPPORecipeLinked | 74.637 | (WFXFPPONum, WFXRecipeCode) | Insert; IsActive=0 khi gắn nhầm | 6 LAB |
| P | TCPlanning.StripFactory | 72.213 | Id | Update | factory theo POR |
| P | TCPlanning.StripFactoryDetail | 546.609 | Id | Update | factory theo OC |
| P | TCIED.BOMData | 63.279 | Id; WFXBOMId có nhiều phiên bản | Xoá + AddRange mỗi sync BOM | routing, mã gốc |
| P | TCIED.BOMProcess | 130.779 | (BOMDataId, ProcessId, Sequence) | Xoá + AddRange | kịch bản HP/LP/FIN |
| T | TCProduction.FPPOOutput | 431.701 | (WFXFPPONum, OperationId, ColorCode) | Phát hành lại = xoá dòng cũ, ghi dòng mới (≈738 K Id trống) | 2, 7–10, 15–20 |
| T | TCProduction.ProductionOutput | 556.304 | Id (Code trùng 5,3 K, GUID rỗng) | Update tại chỗ Status 0→1→2, WFXExportStatus; ExecuteDelete cascade | 2, 7–10, 15–20 |
| T | TCBarcode.WfxPO | 8.904 | PONo | Upsert | 1, 14 |
| T | TCBarcode.WfxPOArticle | 23.935 | (WFXPOId, ArticleCode, ColorCode, SizeCode) | Thay theo cha | 1, 14 |
| T | TCBarcode.Import | 47.689 | Code (unique) | Update Status | 1 |
| T | TCBarcode.ImportArticle | 53.296 | Id (con thay trọn khi sửa phiếu) | RemoveRange + Add | 1 |
| T | TCBarcode.Export | 62.180 | Code (unique) | Update Status, SyncDateTime | 5 complete, 4 |
| T | TCBarcode.ExportArticle | 102.906 | Id (con thay trọn khi sửa phiếu) | RemoveRange + Add | 5 complete |

## 2.4. Cách .NET ghi và hệ quả cho việc bắt thay đổi

| **Phát hiện (đo 04/09/2026)** | **Bằng chứng** | **Hệ quả** |
| --- | --- | --- |
| Update tại chỗ là chủ đạo | ProductionOutput 325.715/547.429 dòng có ModifiedDate > CreatedDate; FPPOOutput 265 K/424 K; FPPO 257 K/452 K; BOMData 87% | Lịch sử trạng thái mất ở nguồn; chỉ snapshot định kỳ mới giữ được |
| Xoá cứng phổ biến | FPPOOutput Id tới 1,16 M trên 424 K dòng; Planning.FPPO 44 K khoảng trống; Barcode xoá dòng con rồi thêm lại; IED xoá BOMProcess mỗi sync | Dòng vắng ở snapshot phải thành sự kiện D; Id không dùng làm khoá |
| ModifiedDate không tin tuyệt đối | ExecuteUpdateAsync ở Production 15 chỗ, Planning 35, IED 60 không chạm ModifiedDate | Watermark theo ModifiedDate bỏ sót; phải diff hash |
| Không CDC, Change Tracking, rowversion | Kiểm 6 DB TC* trên SQL Server 2022 | Không có đường tắt; snapshot + diff là cách đúng duy nhất |
| WFXSalesOrder RevisionCode không bao giờ > 1 | 29.786 dòng: 24.943 rev ≤ 1, 4.843 không có | Ngày giao cũ mất ở nguồn; Type 3/6 phải dựng từ bronze |
| Status đơn hàng không được bảo trì | 4.125 main OC giao năm 2025 vẫn Confirmed; chỉ 546 Closed, 14 Shipped | 'Đơn hoàn thành' phải dùng thêm ngày giao + 60 ngày |
| Phiếu Status 2 không có ConfirmDate | 43.329 trên 482.041 phiếu Status 2 | Thời điểm xác nhận thật chỉ còn trong chuỗi snapshot (Type 4) |


---
← [[Nghiep-vu-1-Boi-canh-TnA]] · [[Nghiep-vu-3-Phan-tich-tung-nguon]] →
