> Nguồn: `Loomline_Tai_lieu_nghiep_vu.docx` v1.0 (10/09/2026) · định danh khách/OC/IP đã được mask · xem [[Home]]

# 3. Phân tích từng nguồn

## 3.1. TCMaster: đầu đơn và danh mục

### WFXSalesOrder và WFXSalesOrderColorSize

| **Cột** | **Nghĩa** | **Dùng ở TnA** |
| --- | --- | --- |
| Delivery_OC_No | Mã OC giao hàng (dòng), có hậu tố .1/.2 | Khoá tự nhiên; chi tiết theo lần giao |
| Main_OC_No | Mã OC chính; nhiều Delivery_OC_No gộp về một Main_OC_No | Grain TnaOrder (gộp Σ qty, max ngày giao) |
| Customer_Name, Customer_Account | Khách hàng | TnaOrder.Buyer |
| Style_Code, Style_Name | Style; không có bảng Style riêng, giá trị nằm phẳng | TnaOrder.ArticleCode/ArticleName |
| Product_Type | Apparel, Textiles/Fabric, … | Lọc scope (Order.ArticleCategories) |
| Order_Qty, Fob_Pcs | Số lượng và giá | TnaOrder.Quantity, OrderValue |
| Buyer_Delivery_Date | Ngày giao | TnaOrder.DeliveryDate = MAX; Target #23 |
| Status | Saved, Confirmed, Closed, Shipped, Cancelled, Part Ship, Rejected | OCStatus; không tin để kết luận hoàn thành |
| Merchandiser | Người bán | TnaOrder.SalesName prefill |
| RevisionCode, RevisionDate | Phiên bản WFX; đo thấy không đổi | Không dùng làm timestamp SCD |
| OC_Company, OC_Division | Công ty, ngành | TnaOrder.OCCompany |
| ColorSize: ColorID, ColorName, SizeName, SkuQty, KitRatio | Ma trận màu-size | TnaOrder.ColorsJson |

Quy tắc vào scope TnA: tiền tố OC thuộc XKA, XKB, XKD (map nhóm bán WGS, AGS1, AGS2) và Product_Type thuộc Apparel hoặc Textiles/Fabric; loại SHT và KDV.

Sync là upsert theo Delivery_OC_No, so 39 thuộc tính rồi mới ghi; vẫn có 130 dòng trùng do hai lần sync chồng nhau, silver khử trùng theo ModifiedDate mới nhất.

OC xuất vải (SX-EX) không có phụ liệu và không đi qua xưởng May; bước May của các OC đó rỗng là đúng, không phải lỗi.

### Article và các bảng phụ

Article là master 92.915 dòng gồm cả sợi, vải mộc (KG*), vải nhuộm (KF*), vải dệt (WFPL-*), phụ liệu (TRIMS) và **article WIP** do WFX sinh cho từng process nhuộm (<ART-C>HPFabric, …LPFabric, …HPmFabric), không có cột trỏ về mã gốc.

Mã gốc chỉ suy được qua BOM: FPPOOutput.BOMId → BOMData.WFXBOMId → BOMData.WFXArticleCode. Đây là bẫy số 5.

ArticleBaseColors, ArticleBaseSizes, ArticleFlexFields, MaterialCompositions là thuộc tính mở rộng; dim_article chỉ lấy Code, Name, Category, ProductGroup, UOM.

Process, OperationLibrary, Site, Buyer, Calendar **rỗng trên mirror** vì script sync của team chỉ chép 19 bảng; process code nhuộm lấy từ chính FPPOOutput (cặp ProcessId → ProcessCode), lịch làm việc seed CSV.

## 3.2. TCPlanning: kế hoạch, công thức, phân xưởng

### FPPO

Bảng kế hoạch theo **process**: một FPO (lô vật lý) được ghi thành một dòng cho từng công đoạn nó đi qua, mỗi dòng có thể tách theo màu hoặc mẻ. Cột chính: SummaryOCNo, WFXFPONum, WFXFPPONum, ProcessCode, ArticleCode, ColorCode, Qty, UOM, JobOrderNo (mẻ nhuộm), BOMId, IsActive, StripScheduleDetailId (khoá duy nhất), PORId.

Ngành Đan: ProcessCode = 'KNIT-00001'; plan theo FPPO = SUM(Qty) GROUP BY WFXFPPONum; một FPPO ↔ một article (verify 0/14.531 FPPO đa article).

Ngành Nhuộm: ProcessCode LIKE 'DYEP-%'; cùng một FPO nằm ở nhiều dòng process (HP + Finishing) nên phải GROUP BY WFXFPONum, article đại diện lấy từ dòng Finishing (DYEP-00001/00010). Bẫy số 2.

Phát hành lại: FPPO KNIT/SEW cùng PORId là cùng một plan lặp lại; gộp theo PORId chứ không theo FPO. Bẫy số 3.

Một OC có thể có article KNIT khác UOM (vải Kgs và bo cổ Pcs); không cộng chéo đơn vị, % lấy trung bình theo article.

### FPPORecipeLinked

Không có cột Status: 'công thức đã Transferred' = IsActive = 1 AND WFXSynced = 1; WFXSynced NULL là đã gắn chưa Send; 19.680 dòng IsActive = 0 là gắn nhầm.

WFXSyncedDate lưu **UTC**, mọi mốc khác giờ Việt Nam; silver cộng 7 giờ.

Chuỗi join đúng: OC → FPPO dye → WFXFPONum → FPPORecipeLinked (WFXFPPONum); không join thẳng SummaryOCNo (4/53.830 dòng lệch).

### StripFactory và StripFactoryDetail

Phân bổ POR cho xưởng (FactoryId, PORId, Quantity, StartDate, EndDate) và chi tiết theo OC/màu/size. TnaOrder lấy ba cặp FactoryCode/Name (Đan, Nhuộm, May) qua DivisionName của POR. Trong Loomline: dim_factory từ Master.Factory, stg_factory_assignment từ StripFactoryDetail.

## 3.3. TCProduction: line kế hoạch và phiếu sản lượng

### FPPOOutput

| **Cột** | **Nghĩa** | **Bẫy / quy tắc** |
| --- | --- | --- |
| WFXFPONum, WFXFPPONum | Lệnh WFX và phiếu kỹ thuật | Nhuộm gom theo FPO; Đan/May theo FPPO |
| ProcessCode, ProcessId (decimal), OperationCode, OperationId, SortIndex, IsFinalOperation | Công đoạn và bước con | Nhuộm: một dòng mỗi operation, PlannedQty lặp y hệt trên mọi dòng (106.791 nhóm, 4 lệch) → cấm SUM, chỉ lấy một dòng: IsFinalOperation cho 7/8/10, OperationCode 96 cho 9 |
| ProcessCode theo xưởng | KNIT-00001; DYEP-00001..00011; CUTT-00001; EMBR-00001, PRNT-00001; SEWP-00001; FINS-00001; PACK-00001; WASH-00001 | Khớp chính xác master TnaMasterStep.ProcessCode |
| PlannedQty, UOM | Kế hoạch của dòng | Đan/May: plan = PlannedQty của chính dòng (FPPO, process, màu); dòng trùng 0,3% lấy MAX |
| ArticleCode, BOMId, IsWip, ColorCode | Article đầu ra của process | HP/LP mang mã WIP; PACK-00001 là dòng duy nhất IsWip = 0 mang mã áo chuẩn; chuẩn hoá qua BOM |
| PORId | POR phát hành | Phát hành lại: xoá dòng cũ ghi dòng mới; Id không ổn định |
| JobOrderNo, DyeingLot, ShadeDepth | Mẻ nhuộm | Detail hiển thị |

### ProductionOutput

| **Cột** | **Giá trị** | **Quy tắc** |
| --- | --- | --- |
| Status (SaveStatus) | 0 New, 1 Processing, 2 Completed, 3 OnHold, 4 Cancelled | Đan step 2, Nhuộm 9/10, May 15–20 chỉ đếm Status = 2; đo thấy 3.329 phiếu Đan đang mở mang 132 tấn từng bị cộng nhầm |
| WFXExportStatus | 0 New, 1 Transfered, 2 PartiallyTransfered | Nhuộm 7/8 đếm theo Transfered, không đọc Status |
| MadeQty | Sản lượng cân thật tại công đoạn | Cộng dồn ≥ PlannedQty của line thì line done; FINISH không cộng dồn, lấy phiếu nặng nhất (cân lại cả lô) |
| InputDate, ConfirmDate, WFXExportDate, WFXGRNDate | Các mốc phiếu | Ngày phiếu = InputDate trước (không bao giờ null), ConfirmDate sau; 9% phiếu Status 2 không có ConfirmDate |
| Id, Code | Khoá | Dedupe theo Id, không theo Code (GUID rỗng chung cho nhiều lần cân thật) |
| FPPOOutputId | Join line | Phiếu theo line; cascade delete khi line bị xoá |

Sản lượng thực ở HP/LP cao hơn plan 18 tới 35% vì plan là số thành phẩm cuối chuỗi còn cân giữa chuỗi chưa qua hao hụt; đây là lý do cap 100%. FINISH: line một phiếu made/plan = 0,98 nhưng cộng dồn hai phiếu = 1,83 vì cân lại cả lô, nên lấy phiếu lớn nhất và đánh dấu phiếu còn lại Superseded.

## 3.4. TCBarcode: RMPO, phiếu nhập, phiếu xuất

| **Bảng** | **Cột chính** | **Quy tắc nghiệp vụ** |
| --- | --- | --- |
| WfxPO | PONo (RMPO), OCNum, OrderRefNum, POCreationDate, InHouseDate, Supplier | OCNum có thể là chuỗi gộp <oc>,<oc>; tách chuỗi trước khi join. Sợi: PONo LIKE 'YRN-%' |
| WfxPOArticle | WFXPOId, ArticleCode, ColorCode, SizeCode, Quantity, ReceiveQty, RemainQty, UOM, ProductGroup | Step 1: so TỪNG dòng Quantity > 0 với Σ ImportArticle.Quantity; không so tổng gộp |
| Import | Code, Type (0 ImportPO, 1 TransferToSite, 2 TransferNSM), Status (NoteStatus 0 Processing, 1 Completed, 2 TransfertoWFX, 3 Cancel), WFXGRNNo, WFXGRNDate | Step 1: Type = ImportPO và Status = 2; mốc WFXGRNDate, fallback Modified/Created |
| ImportArticle | ImportId, PONo, OCNum, ArticleCode, Quantity, WfxPOArticleId | Dòng con thay trọn khi sửa phiếu; join ưu tiên WfxPOArticleId, fallback (PONo, ArticleCode) |
| Export | Code, Status, SyncDateTime, CreatedDate, GDIType (4 = ProductionProcessOrderInput), WFXPickListNumber | Step 5 complete: Status = 2 và GDIType = 4; mốc SyncDateTime, fallback CreatedDate vì 30% phiếu cũ null |
| ExportArticle | ExportId, GDINum, FPONum, SummaryOC, DeliveryOC, ArticleCode, Quantity | Scope kho mộc: GDINum chứa 'GFWH' (bỏ tiền tố site); FPONum phủ 99,9%; article trên phiếu là MÃ MỘC, join theo FPO không theo article |

## 3.5. TCIED: BOM và routing nhuộm

BOMData: WFXBOMId, WFXArticleCode (mã gốc có dấu gạch), IEDId; **WFXBOMId không duy nhất** (56.329 trên 62.841) vì BOM có nhiều phiên bản; mỗi lần sync xoá và ghi lại.

BOMProcess: BOMDataId, ProcessId (decimal), Sequence, AfterProcessId. Kịch bản routing đo trên 19.219 BOM có Finishing: chỉ FIN 1.271, HP→FIN 7.177, LP→FIN 3.801, HP→LP→FIN 5.736, **LP→HP→FIN 1.234** (công đoạn trước Finish là HP, thứ tự tĩnh sẽ sai).

Chain head: LP đứng đầu chuỗi khi không có HP hoặc Sequence LP < HP (12% BOM có LP; 1.233 routing LP→HP). Bước đứng đầu lấy start từ GDI của bước 5; bước sau lấy từ phiếu bước trước.

Thiếu BOM hoặc IED không trả WFXArticleCode: giữ mã thô, IsApplicable NULL, resync sau tự lành. Hồi quy 2026-07-30 (commit revert xoá một dòng map) cho thấy fallback im lặng che lỗi; Loomline ghi cột bom_resolution = resolved / missing_bom / missing_article để đếm được.

## 3.6. WFXGateway: phiếu kho WFX (phase 2)

| **View** | **Cột chính** | **Type thực tế** | **Nuôi step** |
| --- | --- | --- | --- |
| dbo.GDN (xuất) | Site, GDNNo, GDINo, PickListNo, Type, SummaryOC, FPO, FPPO, Status, ArticleCode, UOM, PickListQty, DispatchedQty, CreatedDate, CancelledDate | Production Process Order Input (100% có FPPO), Transfer to Site (FPO), Buyer Order Dispatch, … | 2 start (Input theo FPPO), 4 (Transfer to Site theo FPO @ %GFWH) |
| dbo.GRNSummary (nhận) | Site, GRNNo, Type, Source, DocNo, DocDate, Date, CancelledDate, ArticleCode, Qty, UOM, ASN, RMPO, FPPO, FPO, GDNNo | ASN from Supplier - Against PO/ASN, Production Process Order Output, Transfer from Site - Internal, … | 3 (Output theo FPPO), 5 start (Transfer from Site @ DF%GFWH theo FPO), 11 (Output @ DF%FFWH), 12 (Transfer @ SF%FFWH), 14 (ASN @ STRCWH theo RMPO) |

Mã site đọc theo tiền tố ngành và hậu tố kho: KF* Knitting, DF* Dyeing, SF* Sewing, SPF* Spinning, WF* Weaving; YWH sợi, GFWH mộc, FFWH vải thành phẩm, TRWH phụ liệu, FGWH thành phẩm. Server <wfx-gateway-host> là ERP prod; Lab chỉ được đọc hai view này khi có login riêng, nên toàn bộ step phụ thuộc gateway để phase 2.


---
← [[Nghiep-vu-2-He-thong-nguon]] · [[Nghiep-vu-4-Anh-xa-TnA]] →
