> Nguồn: `Loomline_Tai_lieu_nghiep_vu.docx` v1.0 (10/09/2026) · định danh khách/OC/IP đã được mask · xem [[Home]]

# Phụ lục A. Enum và mã

| **Enum / mã** | **Giá trị** |
| --- | --- |
| ProductionOutput.Status (SaveStatus) | 0 New, 1 Processing, 2 Completed, 3 OnHold, 4 Cancelled |
| ProductionOutput.WFXExportStatus | 0 New, 1 Transfered, 2 PartiallyTransfered |
| Barcode NoteStatus (Import.Status, Export.Status) | 0 Processing, 1 Completed, 2 TransfertoWFX, 3 Cancel |
| Barcode Import.Type (ImportType) | 0 ImportPO, 1 ImportTransferToSite, 2 ImportTransferNSM |
| Barcode Export.GDIType | 4 ProductionProcessOrderInput (phiếu dispatch vào sản xuất) |
| TnA StepProgressStatus | 0 NotStarted, 1 InProgress, 2 Completed, 3 Skipped |
| TnA SourceService | 0 None, 1 Production, 2 Barcode, 3 Planning, 4 Derived |
| TnA TargetDateType | Manual, LeadTime, Formula, DeliveryOC, None |
| Process nhuộm | DYEP-00001 Finishing, 00002 HP, 00003 LP, 00004/5 Pre-treatment, 00006 Inspection (chết, 13 dòng), 00007 Printing, 00008 LP meter, 00009 HP meter, 00010 Finishing meter, 00011 Laminating |
| Operation nhuộm | 96 Physical Test (mốc FINISH), 162 Dyeing Inspection (QC, DYEP-00001), 235 Inspection Packing (QC, DYEP-00010), 299 QC2, 236 Tenter, 237 Shearing |
| Process Đan / May | KNIT-00001; CUTT-00001; EMBR-00001, PRNT-00001; SEWP-00001; FINS-00001; PACK-00001; WASH-00001 (op 193/194/195/218/281) |
| Site (tiền tố / hậu tố) | KF* Knitting, DF* Dyeing, SF* Sewing, SPF* Spinning, WF* Weaving, YRN* kho sợi trung tâm; YWH sợi, GFWH mộc, FFWH vải TP, TRWH phụ liệu, FGWH thành phẩm, STRCWH trims trung tâm |
| Tiền tố OC | XKA (WGS), XKB (AGS1), XKD (AGS2); SX-EX = đơn xuất vải; SHT, KDV loại |

# Phụ lục B. Thuật ngữ nhà máy

```bash
| **Thuật ngữ** | **Nghĩa** |
| --- | --- |
| OC | Order Confirmation: đơn hàng; Main_OC_No gộp nhiều Delivery_OC_No |
| POR | Production Order Request: yêu cầu sản xuất, phát hành thành FPO/FPPO |
| FPO | Factory Production Order (WFX): lệnh sản xuất, ở Nhuộm đại diện một lô × article × màu |
| FPPO | Factory Production Process Order: phiếu kỹ thuật theo process; Đan/May 1:1 với line |
| RMPO | Raw Material Purchase Order: đơn mua sợi (YRN-%) hoặc phụ liệu (TRM-*) |
| GRN / GDN / GDI | Goods Receipt Note (nhập kho) / Goods Dispatch Note (xuất kho) / Goods Dispatch Issue (phiếu xuất vào sản xuất, pick list) |
| Greige / mộc | Vải sau đan chưa nhuộm (mã KG*), kho GFWH |
| Finished fabric / vải TP | Vải sau nhuộm hoàn tất (mã KF*), kho FFWH |
| BOM | Bill of Materials của IED: vật tư và routing process cho một article |
| WIP article | Mã bán thành phẩm WFX sinh cho từng process (…HPFabric, …LPFabric, …Sewpcs) |
| Chain head | Bước nhuộm đứng đầu chuỗi theo routing BOM; lấy start từ GDI của bước 5 |
| Recipe | Công thức nhuộm gắn vào FPPO, phải Send sang WFX (WFXSynced) mới tính LAB xong |
```


---
← [[Nghiep-vu-6-Anh-xa-sang-Loomline]]
