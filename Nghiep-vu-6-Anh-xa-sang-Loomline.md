> Nguồn: `Loomline_Tai_lieu_nghiep_vu.docx` v1.0 (10/09/2026) · định danh khách/OC/IP đã được mask · xem [[Home]]

# 6. Ánh xạ nghiệp vụ sang Loomline

## 6.1. Từ dataset .NET tới model silver và gold

| **Dataset / nguồn** | **Silver** | **Kiểu SCD ở silver** | **Gold dùng** |
| --- | --- | --- | --- |
| Master.SalesOrders | stg_sales_order (+ snp_sales_order) | Type 1 + Type 3 tính lại; snapshot Type 2 | dim_order Type 6; oc_scope |
| Master Article, Factory | stg_article, stg_factory | Type 1 | dim_article, dim_factory |
| Planning.Fppos | stg_planning_fppo, stg_dye_fpo | Type 1 + Type 3 (plan qty gốc) | fct_step_status 3, 4, 5, 6 |
| Planning.RecipeLinks | stg_recipe_link (+7h) | Type 0 (sự kiện) | fct_step_status 6 |
| Planning.*Factory | stg_factory_assignment | Type 1 | dim_order (3 cặp factory) |
| Production.Fppos | stg_fppo_line | Type 1 + Type 3 (plan_qty_original, plan dates) | fct_step_status 2, 7–10, 15–20 |
| Production.Outputs | stg_output_ticket + hist_output_ticket_status | Type 1 + Type 4 | fct_step_detail; mốc phiếu |
| Production.DyeProcessIdMap | stg_process_map | Type 1 | stg_bom_routing |
| Barcode.RmpoLines, RmImports | stg_rmpo_line, stg_rm_import | Type 0 | fct_step_status 1, 14 |
| Barcode.GreigeGdiDispatches | stg_gdi_dispatch | Type 0 + is_deleted | fct_step_status 4, 5 |
| IED BOM | stg_bom_routing | Type 2 có sẵn (phiên bản BOM) | IsApplicable, chain head, base article |
| WFXGateway GDN, GRNSummary | stg_gdn, stg_grn (phase 2) | Type 0 | fct_step_status 2 start, 3, 4, 5 start, 11, 12, 14 |

## 6.2. SCD chọn theo thuộc tính, lý do nghiệp vụ

| **Thuộc tính** | **Kiểu** | **Câu hỏi nghiệp vụ** | **Cách làm** |
| --- | --- | --- | --- |
| Ngày giao, số lượng đơn (WFXSalesOrder) | Type 3 ở silver, Type 6 ở dim_order | Đơn dời giao mấy lần, từ ngày nào; đo trễ theo ngày giao lúc bước chạy | delivery_date_original, _prev, _change_count từ phiên bản bronze; dim_order rebuild mỗi run |
| Trạng thái phiếu sản lượng (Status, WFXExportStatus) | Type 4 | Phiếu thật sự được xác nhận khi nào; hàng đợi WFX dài bao lâu | hist_output_ticket_status: chuỗi chuyển trạng thái quan sát từ snapshot |
| Plan dates của FPPO | Type 3 | Plan bị phát hành lại lùi bao nhiêu ngày | plan_start_original, plan_end_original từ phiên bản đầu |
| Phiên bản BOM | Type 2 có sẵn | Sản phẩm đổi routing giữa chừng không | is_current_bom, không tạo lịch sử mới |
| Chứng từ GDI, GRN, RMPO | Type 0 | Chứng từ có bị huỷ/xoá không | insert-only, is_deleted từ bronze op D |
| Article, Factory, Step, Date | Type 1 / Type 0 | Không ai hỏi lịch sử | table / seed |
| Trạng thái step (fct) | accumulating + periodic snapshot | Hôm nay thế nào; hôm qua thế nào; step lùi ở snapshot nào | fct_step_status current + fct_step_status_daily append |

## 6.3. Ba luồng theo nghĩa nghiệp vụ

| **Luồng** | **Đơn hàng nào** | **Ý nghĩa** | **Đích** |
| --- | --- | --- | --- |
| Init | Toàn bộ 22 bảng, mọi OC | Lấy trạng thái hiện tại làm mốc; không giả vờ biết lịch sử trước đó (op S) | Bronze phiên bản 0, serve nạp lần đầu, parity với TCTNA |
| Daily | OC có ngày giao trong −90 tới +180 ngày, hoặc Status ngoài Closed/Cancelled/Shipped, cộng OC vừa đóng 30 ngày, trừ OC đã backfill | Theo dõi tiến độ như .NET hôm nay; mỗi đêm một lát cắt lịch sử | Serve (màn hình), fct_step_status_daily |
| Backfill | OC 'hoàn thành' theo tháng giao: Status Closed/Shipped hoặc ngày giao + 60 ngày đã qua và không Cancelled (năm 2025: 546 Closed, 14 Shipped, phần lớn rơi vào vế ngày giao) | Nạp lịch sử cho BA: lead time thực tế theo xưởng, tỉ lệ trễ, nơi tắc; mốc từ chứng từ nên lineage_mode = reconstructed | Gold history và mart BA; không serve |

## 6.4. Câu hỏi BA mà gold trả lời sau 4 tuần

Lead time thực tế của xưởng Đan (step 2) và May (15–20) theo tháng giao hàng, so với kế hoạch của line.

Tỉ lệ đơn trễ theo xưởng và theo nhóm bán (XKA/XKB/XKD), theo tháng giao.

Đơn nào dời ngày giao, dời mấy lần, dời bao nhiêu ngày (Type 3 trên dim_order).

Phiếu sản lượng nằm ở trạng thái Processing bao lâu trước khi Completed; bao nhiêu phiếu Completed không có ConfirmDate (Type 4).

Step nào hay bị lùi trạng thái giữa hai đêm và vì sao (quarantine + daily snapshot).

## 6.5. Phạm vi nghiệp vụ trong 4 tuần và phần để lại

| **Nhóm step** | **Nguồn cần** | **Có trong mirror** | **Kế hoạch** |
| --- | --- | --- | --- |
| Họ phiếu sản lượng: 2, 15, 16, 17, 18, 19, 20 | FPPOOutput, ProductionOutput, FPPO, BOM (chuẩn hoá article May) | Có | Tuần 2: silver output_ticket + fppo_line nuôi 7 step bằng một macro luật đếm |
| Nhuộm phiếu sản lượng: 7, 8, 9, 10 | Trên + BOMProcess routing, DyeProcessIdMap | Có | Tuần 4 (phần thưởng): stg_bom_routing, chain head, op 96/162/235 |
| Barcode: 1, 5-complete | WfxPO, Import, Export | Có | Tuỳ chọn tuần 2 hoặc 4 |
| Planning: 6 | FPPORecipeLinked | Có, nhưng start derived từ 5 | Tuần 4 nếu 5-complete làm |
| Gateway: 2-start, 3, 4, 5-start, 11, 12, 14 | view GDN, GRNSummary, <WFX-LIVE-DB> | Không | Phase 2: linked server thứ hai, xin login read-only |
| Nhập tay: 13, 21, 22, 23 | API step-actual | Không áp dụng | Không port; giữ cột trong serve |


---
← [[Nghiep-vu-5-Chin-bay-du-lieu]] · [[Nghiep-vu-Phu-luc-Enum-Thuat-ngu]] →
