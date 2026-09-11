> Nguồn: `Loomline_Tai_lieu_nghiep_vu.docx` v1.0 (10/09/2026) · định danh khách/OC/IP đã được mask · xem [[Home]]

# 5. Chín bẫy dữ liệu và nơi xử lý trong Loomline

| **#** | **Bẫy** | **Mô tả** | **Ví dụ thật** | **Xử lý ở silver** |
| --- | --- | --- | --- | --- |
| 1 | Grain FPPOOutput Nhuộm vs May | Nhuộm một dòng mỗi operation với PlannedQty lặp; May/Đan một dòng = một line | 106.791 nhóm nhuộm, chỉ 4 lệch; FPPO <FPPO-E> plan 8,6 kg ghi 14,3 kg hai lần | stg_fppo_line: cột line_role chọn dòng IsFinalOperation / op 96; plan không SUM cho DYEP |
| 2 | Một FPO nhiều dòng process | Cùng lô nhuộm đi HP rồi Finishing thành 2 dòng, article khác nhau | <FPO-B>: <ART-B>HPFabric và <ART-B> cùng 212,477 kg | stg_dye_fpo: GROUP BY WFXFPONum, article đại diện từ dòng Finishing |
| 3 | PORId phát hành lại | FPPO KNIT/SEW cùng PORId là một plan lặp lại | OC <OC-A> article <ART-A>: 3 FPPO cùng plan 650,18 kg | stg_fppo_line: gộp theo PORId, giữ dòng mới nhất |
| 4 | Phiếu được đếm khác nhau theo step | 7/8 đếm WFXExportStatus = 1; 2, 9, 10, 15–20 đếm Status = 2; FINISH không cộng dồn | 3.329 phiếu Đan mở mang 132 tấn; FINISH 2 phiếu = 1,83 plan | stg_output_ticket: cột is_counted_by_status, is_counted_by_wfx; macro is_counted(step) |
| 5 | Article WIP | HP/LP/Sewing mang mã WIP do WFX sinh; mã gốc chỉ có qua BOM | <ART-C>HPFabric → <ART-C>; <ART-D>LPmFabric | stg_bom_routing.base_article_code; join theo BOMId; giữ raw |
| 6 | Article trên phiếu kho là mã mộc | GRN/GDI ghi KG* trong khi plan ghi KF* | <GREIGE-B> (GRN/GDI) vs <ART-B> (FPPO) cùng FPO | Join theo FPO, không theo article; GDI lấy article từ dòng GRN cùng FPO |
| 7 | OCNum chuỗi gộp | Barcode ghi <oc1>,<oc2> ở WfxPO/ExportArticle.SummaryOC | OcNumMatch helper trong .NET | stg_rmpo_line, stg_gdi_dispatch: STRING_SPLIT rồi TRIM |
| 8 | Routing không cố định | Thứ tự HP/LP thay đổi theo BOM; Finish có công đoạn trước khác nhau | 1.234 BOM LP→HP→FIN | stg_bom_routing: has_hp, has_lp, has_finishing, lp_is_chain_head, finish_pred; tri-state |
| 9 | Giờ và ngày phiếu | WFXSyncedDate UTC; ConfirmDate null 9%; InputDate không null | OC <OC-F>/<OC-G> LAB kẹt vì SyncDateTime null | +7h cho recipe; ticket_date = COALESCE(InputDate, ConfirmDate, …); SyncDateTime fallback CreatedDate |


---
← [[Nghiep-vu-4-Anh-xa-TnA]] · [[Nghiep-vu-6-Anh-xa-sang-Loomline]] →
