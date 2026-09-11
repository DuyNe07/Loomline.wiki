> Nguồn: `Loomline_Tai_lieu_nghiep_vu.docx` v1.0 (10/09/2026) · định danh khách/OC/IP đã được mask · xem [[Home]]

# 4. Ánh xạ vào TnA

## 4.1. Flow A: WFXSalesOrder → TnaOrder

| **TnaOrder** | **Nguồn** | **Quy tắc** |
| --- | --- | --- |
| OCNo | Main_OC_No | Grain: một dòng mỗi Main_OC_No |
| Buyer | Customer_Name | Giá trị của dòng mới nhất |
| ArticleCode, ArticleName | Style_Code, Style_Name |  |
| Category, SubCategory, ProductGroup | Product_Type + Article master | Lọc Apparel, Textiles/Fabric |
| Quantity, OriginQuantity | Σ Order_Qty theo Main_OC_No | Σ các Delivery_OC_No |
| DeliveryDate | MAX(Buyer_Delivery_Date) | Target #23 |
| OCStatus | Status | Chuỗi WFX |
| ColorsJson | ColorSize gộp | JSON màu/size/qty |
| WFXFPONumsJson, WFXFPPONumsJson | Không còn từ Flow A | Flow B tự resolve theo OCNo |
| SalesName, SalesUserId | Merchandiser (prefill), Keycloak | Người dùng sửa được |
| OCCompany | OC_Company |  |
| SewingFactoryCode/Name, KnittingFactory*, DyeingFactory* | Planning StripFactory + Master.Factory theo DivisionName sewing/knitting/dyeing | Dataset Planning.*Factory |
| OrderValue, Currency, PricedLineCount, TotalLineCount | Fob_Pcs, … | Giá trị đơn |
| Skeleton | — | OC mới tạo đủ 4 TnaOrderUnit × 23 TnaOrderStep, mọi cột tiến độ null |

## 4.2. Flow B: 23 bước, nguồn và luật hoàn tất

| **#** | **Step** | **Actual Start** | **Actual Completed** | **Plan / sản lượng / %** | **Detail (DocumentType, grain)** | **Loomline** |
| --- | --- | --- | --- | --- | --- | --- |
| 1 | YARN_INBOUND | Import đầu tiên Type ImportPO, Status 2; mốc WFXGRNDate | Từng dòng WfxPOArticle (YRN-%) có Σ ImportArticle.Quantity ≥ Quantity; mốc MAX | Required = Σ RMPO, Completed = Σ nhận, cap 1,0 | RMPO/GRN per dòng RMPO, RMPONo, Material | Mirror đủ; tuần 2 tuỳ chọn |
| 2 | GREIGE_PRODUCTION | GDN 'Production Process Order Input' đầu tiên theo FPPO (view), fallback phiếu sản lượng đầu | Mỗi line (FPPO KNIT-00001, màu) có Σ MadeQty (Status 2, dedupe Id) ≥ PlannedQty của dòng; mốc phiếu vượt ngưỡng; OC = ALL line, MAX | Σ plan (Kgs), Σ made, % = Σmin(made,plan)/Σplan | OutputTicket 1 dòng/phiếu; line không phiếu = NoOutput | Tuần 2 (start fallback; GDN phase 2) |
| 3 | GREIGE_INBOUND | GRN 'Production Process Order Output' đầu tiên theo FPPO (view GRNSummary) | Mọi FPPO có Σ GRN Qty ≥ plan Planning.FPPO; Article đủ khi mọi FPPO đủ; OC khi mọi Article đủ | % cuốn chiếu FPPO → Article → OC, cùng UOM; lẫn UOM thì trung bình % | GRN grain 1, ArticleRollup grain 2 | Phase 2 (gateway) |
| 4 | GREIGE_OUTBOUND | GDN 'Transfer to Site' theo FPO @ %GFWH, CreatedDate phiếu đầu | = start per FPO (binary); OC = ALL FPO, MAX | Đếm FPO đã xuất / tổng FPO | GDN grain 1, ArticleRollup | Phase 2 (gateway) |
| 5 | GREIGE_PREPARE | GRN 'Transfer from Site' @ DF%GFWH theo FPO, Date đầu (Planning) | Export GDI Status 2, GDIType 4, GDINum chứa GFWH; per FPO có ≥1 GDI; OC = ALL FPO (Barcode) | Đếm FPO dispatch / FPO có GRN; reconciler ghép 2 nguồn; GDI đổi article về mã nhuộm từ dòng GRN cùng FPO | GRN + GDI grain 1 cùng WFXFPONum, ArticleRollup | Complete từ mirror; start phase 2 |
| 6 | LAB | Derived = Completed #5 | Mọi FPO có FPPORecipeLinked IsActive=1, WFXSynced=1; mốc MAX(MIN WFXSyncedDate per FPO) + 7h | Đếm FPO Transferred / tổng FPO | RecipeLink (NoRecipe/RecipeAttached/RecipeTransferred), ArticleRollup | Mirror đủ nếu #5 có; tuần 4 |
| 7 | HP_DYEING | Derived (GDI đầu của #5) | Line (FPPO, DYEP-00002∪00009, màu) dòng IsFinalOperation; Σ MadeQty phiếu WFXExportStatus = 1 ≥ PlannedQty; OC = ALL line | % = Σmin(made,plan)/Σplan cap 1,0; IsApplicable từ BOM | OutputTicket 1 dòng/phiếu, ArticleCodeRaw | Tuần 4 |
| 8 | LP_DYEING | Chain head: derived từ #5; sau HP: MIN phiếu HP Transfered | Như #7 trên DYEP-00003∪00008 | Như #7; IsChainHead từ Sequence | OutputTicket | Tuần 4 |
| 9 | FINISH | Derived từ bước nhuộm ngay trước theo routing; chỉ Finishing thì từ #5 | Line lấy dòng OperationCode = 96 (Physical Test); phiếu Status 2; không cộng dồn, lấy phiếu nặng nhất; OC = ALL | Completed = phiếu lớn nhất; phiếu khác Superseded | OutputTicket | Tuần 4 |
| 10 | DYEING_QC | Phiếu đầu trên op 162/235 bất kể status | Σ MadeQty (Status 2) ≥ PlannedQty per line; OC = ALL | % = Σmin(made,plan)/Σplan | OutputTicket | Tuần 4 |
| 11 | FF_INBOUND | GRN 'Production Process Order Output' @ DF%FFWH theo FPO, MIN Date | Mọi FPO nhuộm có ≥1 GRN; MAX | Đếm FPO; T11 nhập tay | GRN grain 1 | Phase 2 (gateway) |
| 12 | FF_OUTBOUND | Per cặp (Article, màu) vải TP: MIN DocDate GRN 'Transfer from Site' @ SF%FFWH | Mọi cặp có GRN; MAX Date | Đếm cặp | GRN per cặp | Phase 2 (gateway) |
| 13 | PP_APPROVAL | Nhập tay (Sales) | Nhập tay | — | — | Không port |
| 14 | ACCESSORIES | GRN 'ASN from Supplier' @ STRCWH theo RMPO, MIN Date | Per line (RMPO, Article) Σ GRN ≥ POQty toàn RMPO (view vwModelRMPOArticleColorSizeIndentBuyerOrder, ArticleCategory Trims); OC = ALL | Đếm line đủ / tổng | GRN per line | Phase 2 (gateway + view <WFX-LIVE-DB>) |
| 15 | CUTTING | Phiếu đầu bất kể status | Line (FPPO, CUTT-00001, màu): Σ MadeQty Status 2 ≥ PlannedQty; OC = ALL, MAX | Σmin(made,plan)/Σplan | OutputTicket, NoOutput | Tuần 2 |
| 16 | FG | Phiếu đầu | Như 15 trên EMBR-00001 ∪ PRNT-00001 | Như 15 | OutputTicket | Tuần 2 |
| 17 | SEWING | Phiếu đầu | Như 15 trên SEWP-00001 (bỏ SEWP-00002); article chuẩn hoá WIP '…Sewpcs' qua BOM, không gate | Như 15 | OutputTicket | Tuần 2 |
| 18 | IRONING | Phiếu đầu | Như 15 trên FINS-00001 | Như 15 | OutputTicket | Tuần 2 |
| 19 | PACKING | Phiếu đầu | Như 15 trên PACK-00001 (IsWip = 0, mã áo chuẩn) | Như 15 | OutputTicket | Tuần 2 |
| 20 | WASH | Phiếu đầu | Như 15 trên WASH-00001 (5 loại giặt qua OperationCode 193/194/195/218/281); dữ liệu mỏng 221 dòng | Như 15 | OutputTicket | Tuần 2 |
| 21 | PRE_FINAL_INSPECTION | Nhập tay (QA) | Nhập tay | — | — | Không port |
| 22 | QC_3RD_PARTY | Nhập tay (Sales) | Nhập tay | — | — | Không port |
| 23 | SHIPMENT | Chưa chốt | Chưa chốt | Target = ngày giao OC | — | Không port |

## 4.3. Ngữ nghĩa TnaOrderStepDetail

| **Cột** | **Giá trị / nghĩa** |
| --- | --- |
| DocumentType | OutputTicket (phiếu sản lượng), GRN, GDN, GDI, RecipeLink, ArticleRollup (grain 2), NoOutput (line chưa có phiếu), RMPO |
| DocumentId, DocumentDate | Id nguồn của chứng từ (ProductionOutput.Id, Export.Id, …) và ngày phiếu; DocumentNo đã bỏ |
| SourceStatus | OutputTicket: Completed, Processing, NoOutput, Superseded; step 5: NotStarted, GreigeReceived, TransfertoWFX; step 6: NoRecipe, RecipeAttached, RecipeTransferred |
| GrainLevel | 1 = chứng từ / FPO / FPPO; 2 = rollup theo (Article, Color) |
| WFXFPONum, WFXFPPONum | Khoá join; Nhuộm gom FPO, WFXFPPONum join phẩy nếu > 1 |
| ArticleCode, ArticleCodeRaw, Color, ColorRaw | ArticleCode là mã gốc đã chuẩn hoá; Raw giữ mã thô (WIP hoặc mã mộc); Raw khác Code nghĩa là đã normalize |
| RequiredQty, Qty, TransferredQty, Percent | Required lặp trên mọi dòng của line; Qty là sản lượng phiếu; Percent per line cap 1,0 hoặc binary null/1 |
| ProcessCode, OperationCode, IsFinalOperation, JobOrderNo | Ngữ cảnh công đoạn |
| RMPONo, Material | Step 1 và 14: RMPO và tên vật tư/công thức (LAB: RecipeName) |
| ActualStartDate, ActualCompletedDate | Chỉ đóng dấu trên phiếu mốc (phiếu làm luỹ kế đủ) |
| SourceService | 1 Production, 2 Barcode, 3 Planning, 4 Derived; khoá thay trọn theo (step, source) |

## 4.4. Tính % lúc đọc và hai mô hình số lượng

ProcessOutputGroupRules gộp detail theo line (FPPO, process, màu), tính % line = min(made, plan)/plan, % step = Σmin/Σplan; vì thế sửa builder mà không sửa tầng đọc là vô hiệu. Loomline giữ cùng luật trong fct_step_detail và model fct_step_status.

QtyModel = Binary cho các bước đếm chứng từ: API ẩn RequiredQty/CompletedQty, chỉ trả Percent. Bước đếm để số kg ở OutputQty (FF_INBOUND, FF_OUTBOUND).

Percent tại step 5 và 6 là null khi chưa xong và 1 khi xong ở cấp detail; cấp step là số FPO đủ / tổng FPO.

## 4.5. Từ merge advance-only sang rebuild có guard

| **Hôm nay (.NET)** | **Loomline** | **Vì sao** |
| --- | --- | --- |
| MergeActualAsync: ExecuteUpdate COALESCE từng cột, ProgressStatus/IsSyncCompleted advance-only | Model tính trọn trạng thái cho scope, MERGE ghi đè cột dataset | Không còn hai writer song song; lịch sử đã ở bronze |
| Detail thay trọn theo (stepId, SourceService) | fct_step_detail delete+insert theo (oc_no, step_code, source_service); publish thay trọn | Giữ đúng ca step 5 hai nguồn cùng sống |
| IsSyncCompleted latch để cron bỏ qua step xong | Không có latch; scope theo cửa sổ; cột vẫn ghi để API tương thích | Step đã xong vẫn được tính lại, hồi quy bị guard bắt |
| Force = reset-then-merge, công tắc Sync.ForceSyncEnabled | Tham số allow_regression trên DAG publish, diff lưu audit | Hồi quy có chủ đích và có vết |
| Derived start ghi khi null, un-derive khi routing lật | Model tính start theo routing mỗi run từ đầu | Không cần cơ chế un-derive |
| Reconciler step 5 ghép GRN và GDI, đổi article GDI | Cùng join trong model step 5 (silver stg_gdi_dispatch join stg_grn theo FPO) | Set-based, một chỗ |


---
← [[Nghiep-vu-3-Phan-tich-tung-nguon]] · [[Nghiep-vu-5-Chin-bay-du-lieu]] →
