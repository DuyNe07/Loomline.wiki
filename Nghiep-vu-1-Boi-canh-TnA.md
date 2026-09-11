> Nguồn: `Loomline_Tai_lieu_nghiep_vu.docx` v1.0 (10/09/2026) · định danh khách/OC/IP đã được mask · xem [[Home]]

# 1. Bối cảnh nghiệp vụ TnA

## 1.1. TnA theo dõi gì

TnA (Time and Action) theo dõi tiến độ một đơn hàng (OC) đi qua chuỗi **Sợi → Đan → Nhuộm → May** trên một master flow cố định **23 bước** thuộc **4 xưởng** (Yarn, Knitting, Dyeing, Sewing; seed còn có nhóm phụ Phụ liệu). Mỗi bước có bốn mốc thời gian: Target (hạn), Planned (kế hoạch), Actual Start, Actual Completed; hai mốc actual do hệ thống suy từ chứng từ ở các service nguồn, hai mốc còn lại do Sales/PPC nhập hoặc công thức sinh.

Hôm nay việc suy mốc actual nằm trong 18 builder C# (Application/Services/Workshops) chạy theo round: kéo dữ liệu thô từ Master, Planning, Production, Barcode qua RabbitMQ, IED và WFXGateway qua kênh riêng, dựng detail rồi merge vào TnaOrderStep. Loomline port đúng những luật đó sang SQL trong dbt, nhưng đặt chúng lên một nền dữ liệu có lịch sử.

## 1.2. Danh mục 23 bước và nguồn hiện hành (seed TnaMasterStep, 09/2026)

| **#** | **Xưởng** | **Code** | **Tên** | **Start ← service** | **Complete ← service** | **Target** | **ProcessCode / Op** |
| --- | --- | --- | --- | --- | --- | --- | --- |
| 1 | Sợi | YARN_INBOUND | Nhập Sợi | Barcode | Barcode | Manual | RMPO YRN-% |
| 2 | Đan | GREIGE_PRODUCTION | Sản xuất Mộc | Production (GDN, fallback phiếu đầu) | Production | Formula T3−1d | KNIT-00001 |
| 3 | Đan | GREIGE_INBOUND | Nhập kho Mộc | Planning (GRN view) | Planning | Manual T3 | KNIT-00001 |
| 4 | Nhuộm | GREIGE_OUTBOUND | Xuất kho Mộc | Planning (GDN view) | Planning | Không có | FPO nhuộm |
| 5 | Nhuộm | GREIGE_PREPARE | Chuẩn bị Mộc | Planning (GRN view) | Barcode (GDI) | LeadTime 12% | DYEP-% |
| 6 | Nhuộm | LAB | Phòng Lab | Derived (← #5) | Planning (recipe) | LeadTime 8% | DYEP-% |
| 7 | Nhuộm | HP_DYEING | Nhuộm Cao áp | Derived | Production | LeadTime 16/48% | DYEP-00002, 00009 |
| 8 | Nhuộm | LP_DYEING | Nhuộm Thấp áp | Derived | Production | LeadTime 32/48% | DYEP-00003, 00008 |
| 9 | Nhuộm | FINISH | Finish | Production | Production | LeadTime 15/63% | DYEP-00001, 00010 · op 96 |
| 10 | Nhuộm | DYEING_QC | Kiểm phẩm Nhuộm | Production | Production | LeadTime 12% | op 162 / 235 |
| 11 | Nhuộm | FF_INBOUND | Nhập kho vải TP | Production (GRN view) | Production | Manual T11 | DF%FFWH |
| 12 | Nhuộm | FF_OUTBOUND | Xuất kho vải TP | Planning (GRN view) | Planning | LeadTime | SF%FFWH |
| 13 | May | PP_APPROVAL | Duyệt PP | Nhập tay (Sales) | — | LeadTime | — |
| 14 | Phụ liệu | ACCESSORIES | Phụ liệu | Barcode (view RMPO + GRN) | Barcode | Manual | STRCWH |
| 15 | May | CUTTING | Cắt | Production | Production | LeadTime | CUTT-00001 |
| 16 | May | FG | In/Thêu | Production | Production | LeadTime | EMBR-00001, PRNT-00001 |
| 17 | May | SEWING | May | Production | Production | LeadTime | SEWP-00001 |
| 18 | May | IRONING | Ủi | Production | Production | LeadTime | FINS-00001 |
| 19 | May | PACKING | Đóng gói | Production | Production | Manual | PACK-00001 |
| 20 | May | WASH | Giặt | Production | Production | Không có | WASH-00001 |
| 21 | May | PRE_FINAL_INSPECTION | Kiểm Pre-final | Nhập tay (QA) | — | LeadTime | — |
| 22 | May | QC_3RD_PARTY | Kiểm đơn vị T3 | Nhập tay (Sales) | — | LeadTime | — |
| 23 | May | SHIPMENT | Giao hàng | — | — | Manual (ngày giao OC) | — |

## 1.3. Bốn mốc thời gian, mốc neo và phân bổ leadtime

| **Mốc** | **Ai điền** | **Ý nghĩa** |
| --- | --- | --- |
| Target Date | Sales nhập tay ở các mốc neo (T1 Yarn Inbound, T3 Greige Inbound, T11 FF Inbound, T14 Accessories, T23 = ngày giao OC); mốc trung gian do hệ thống tính | Deadline của bước |
| Planned Completion | Xưởng/PPC nhập hoặc công thức #n ± k ngày (ví dụ Planned #4 = Target #5 − 1 ngày) | Ngày kế hoạch hoàn thành |
| Actual Start | Hệ thống suy từ chứng từ đầu tiên (MIN) hoặc derived từ bước thượng nguồn | Bước thực sự bắt đầu |
| Actual Completed | Hệ thống suy khi mọi line/FPO đủ điều kiện, mốc MAX; ba bước May nhập tay | Bước hoàn thành |

Tổng leadtime ngành Nhuộm L_dye = T11 − T3. Phần trăm leadtime chia cho từng công đoạn thay đổi theo kịch bản BOM (có cả HP và LP, chỉ HP, chỉ LP, chỉ Finishing):

| **Kịch bản BOM** | **#5 Prepare** | **#6 Lab** | **#7 HP** | **#8 LP** | **#9 Finish** | **#10 QC** | **#11 FFI** |
| --- | --- | --- | --- | --- | --- | --- | --- |
| Có cả HP + LP | 12% | 8% | 16% | 32% | 15% | 12% | 5% |
| Chỉ HP | 12% | 8% | 48% | — | 15% | 12% | 5% |
| Chỉ LP | 12% | 8% | — | 48% | 15% | 12% | 5% |
| Chỉ Finishing | 12% | 8% | — | — | 63% | 12% | 5% |

Kịch bản được nhận diện từ **routing IED** (BOMProcess.ProcessId → Master.Process.Code) bằng cặp mã kép: HP = DYEP-00002 ∪ DYEP-00009 (meter), LP = DYEP-00003 ∪ DYEP-00008, Finishing = DYEP-00001 ∪ DYEP-00010. Thiếu BOM thì kết luận là NULL (chưa biết), không phải 'không có'. Trong Loomline, target và leadtime không được port trong 4 tuần; chỉ mốc actual, sản lượng và trạng thái.

## 1.4. Mô hình dữ liệu TnA (đích parity)

| **Bảng** | **Grain** | **Cột quan trọng** | **Ai ghi** |
| --- | --- | --- | --- |
| TnaOrder | 1 dòng / Main_OC_No | OCNo, Buyer, ArticleCode/Name (style), Quantity, DeliveryDate, OCStatus, ColorsJson, SalesName, 3 cặp FactoryCode/Name, Overall* (cache rollup) | Flow A (Master) + rollup |
| TnaOrderUnit | OC × 4 xưởng | TargetDate, EtaDate, ActualStart/Completed, Percent, ProgressStatus | Rollup; Sales/xưởng nhập target/ETA |
| TnaOrderStep | OC × 23 bước | TargetDate, PlannedCompletionDate, ActualStartDate, ActualCompletedDate, RequiredQty, CompletedQty, TransferredQty, UomCode, OutputQty, Percent, ProgressStatus, IsApplicable, IsChainHead, IsStartDerived, IsSyncCompleted | Flow B (builder) cột dataset; người dùng cột target |
| TnaOrderStepDetail | 1 dòng / chứng từ gốc của bước | DocumentType, DocumentId, DocumentDate, SourceStatus, WFXFPONum, WFXFPPONum, ArticleCode, ArticleCodeRaw, Color, RMPONo, Material, ProcessCode, OperationCode, IsFinalOperation, Qty, RequiredQty, Percent, GrainLevel, JobOrderNo, ActualStart/CompletedDate, SourceService | Flow B, thay trọn theo (step, source) mỗi round |

## 1.5. Quy tắc chung xuyên suốt

**Grain:** ngành Nhuộm gom theo **FPO** (WFXFPONum, lệnh sản xuất WFX = một lô nhuộm × article × màu); ngành Đan và May giữ **FPPO** và line = (FPPO, ProcessCode, màu) vì một dòng FPPOOutput chính là một line.

**Start = MIN, Complete = ALL + MAX:** bước bắt đầu khi chứng từ đầu tiên xuất hiện; hoàn thành khi mọi line/FPO đủ điều kiện, mốc là line cuối.

**Phần trăm cap 1,0** cho các bước đo sản lượng; các bước đếm chứng từ (LAB, Greige Outbound, FF Inbound, Accessories) có QtyModel = Binary, API ẩn hai cột đếm chỉ trả %.

**% được tính lại lúc đọc** bởi ProcessOutputGroupRules từ detail, nên detail phải đúng đến từng cột (RequiredQty lặp trên mọi dòng của line, SourceStatus Completed/Processing/NoOutput/Superseded).

**Merge advance-only:** COALESCE giá trị mới lên cũ, trạng thái không hạ cấp; step đã IsSyncCompleted thì cron không kéo lại. Force là reset-then-merge. Loomline thay bằng rebuild trọn scope + guard hồi quy.

**Derived start:** LAB, HP, LP (khi đứng đầu chuỗi), FINISH lấy ngày bắt đầu từ mốc hoàn thành của bước trước theo routing BOM; chỉ ghi khi start thật đang null.

**IsApplicable tri-state:** 1/0/NULL. Sản phẩm không đi qua HP thì bước HP là Skipped và % leadtime lật sang 48%.


---
[[Nghiep-vu-2-He-thong-nguon]] →
