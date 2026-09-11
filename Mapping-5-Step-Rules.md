> Nguồn: `Loomline_Mapping_3_Gold.xlsx › ref_step_rules` (cập nhật 10/09/2026) · cột công thức đếm/ghép tên của file Excel được bỏ · định danh đã mask · xem [[Home]]

# 23 bước TnA: luật, nguồn, model và phạm vi

Bản chuẩn là sheet `ref_step_rules` (Mapping_3_Gold, seed `tna_master_step` mở rộng). Sheet `6_Step_Mapping` trong Mapping theo tầng có cùng nội dung, diễn đạt dài hơn. Luật chi tiết và lý do nghiệp vụ: [[Nghiep-vu-4-Anh-xa-TnA]]; bẫy dữ liệu: [[Nghiep-vu-5-Chin-bay-du-lieu]].

| Thuộc tính | Giá trị |
|---|---|
| Tầng | gold |
| Nguồn luật | SeedTnaData.cs sourceTx + .claude/docs/12-tna-master-step-rules.md |
| Database | LoomlineDW |
| Ngày chốt | 10/09/2026 |
| Schema | gold |
| Bảng | ref_step_rules (seed tna_master_step mở rộng) |
| Materialization | seed CSV |
| Grain | 1 dòng / step |
| Kiểu | Type 0 |
| Khoá | step_no |
| Ghi chú | Builder .NET là lớp đang chạy trên nhánh production 09/2026 |

| # | Step | Xưởng | Actual Start: luật | Start: bảng nguồn | Actual Completed: luật | Complete: bảng nguồn | Plan / % model | QtyModel | Grain | Detail DocumentType | Silver | Gold | Bẫy # | Builder .NET | Phạm vi Loomline |
|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|
| 1 | YARN_INBOUND | YARN | Import Type 0 Status 2 đầu, mốc WFXGRNDate | Barcode Import + ImportArticle | Mọi dòng RMPO YRN-% có Σ nhận ≥ PO qty; MAX | Barcode WfxPO + WfxPOArticle | Σ RMPO / Σ nhận cap 1.0 | Qty | dòng RMPO | RMPO / GRN | stg_rmpo_line, stg_rm_import | fct_step_status | 7 | YarnInboundStepBuilder | Tuỳ chọn |
| 2 | GREIGE_PRODUCTION | KNIT | GDN PPO Input đầu theo FPPO (view); fallback phiếu đầu | WFXGateway GDN (phase 2) / ProductionOutput | Line (FPPO, KNIT-00001, màu): Σ MadeQty Status 2 ≥ PlannedQty; OC = ALL, MAX | FPPOOutput + ProductionOutput | Σmin(made,plan)/Σplan | Qty | line | OutputTicket / NoOutput | stg_fppo_line, stg_output_ticket | fct_step_status | 3, 4, 9 | GreigeProductionStepBuilder | Tuần 2 |
| 3 | GREIGE_INBOUND | KNIT | GRN PPO Output đầu theo FPPO | WFXGateway GRNSummary | Mọi FPPO Σ GRN ≥ plan; Article đủ; OC đủ | Planning.FPPO + GRNSummary | cuốn chiếu FPPO→Article→OC | Qty | FPPO / Article | GRN / ArticleRollup | stg_planning_fppo, stg_grn | fct_step_status | — | GreigeInboundStepBuilder | Phase 2 |
| 4 | GREIGE_OUTBOUND | DYE | GDN Transfer to Site @ %GFWH theo FPO, CreatedDate đầu | WFXGateway GDN |  | FPPO DYEP + GDN | đếm FPO | Binary | FPO | GDN / ArticleRollup | stg_dye_fpo, stg_gdn | fct_step_status | 2 | GreigeOutboundStepBuilder | Phase 2 |
| 5 | GREIGE_PREPARE | DYE | GRN Transfer from Site @ DF%GFWH theo FPO | WFXGateway GRNSummary | GDI Status 2, GDIType 4, GDINum chứa GFWH per FPO ≥ 1; OC = ALL FPO | Barcode Export + ExportArticle | đếm FPO | Binary | FPO | GRN + GDI / ArticleRollup | stg_dye_fpo, stg_grn, stg_gdi_dispatch | fct_step_status | 2, 6, 7, 9 | GreigePrepareStart/DispatchStepBuilder | Complete tuần 4; start phase 2 |
| 6 | LAB | DYE | Derived = Completed #5 | — | Mọi FPO có recipe IsActive=1, WFXSynced=1; mốc MAX(MIN per FPO) +7h | Planning.FPPORecipeLinked | đếm FPO Transferred / tổng | Binary | FPO | RecipeLink / ArticleRollup | stg_dye_fpo, stg_recipe_link | fct_step_status | 9 | LabStepBuilder | Tuần 4 |
| 7 | HP_DYEING | DYE | Derived (GDI đầu #5) | — | Line dòng IsFinalOperation trên DYEP-00002∪00009: Σ MadeQty WFXExportStatus 1 ≥ PlannedQty; OC = ALL | FPPOOutput + ProductionOutput + BOM | Σmin/Σplan cap 1.0 | Qty | line | OutputTicket | stg_fppo_line, stg_output_ticket, stg_bom_routing | fct_step_status | 1, 4, 5, 8 | HpDyeingStepBuilder | Tuần 4 |
| 8 | LP_DYEING | DYE | Chain head: derived #5; sau HP: MIN phiếu HP Transfered | — | Như #7 trên DYEP-00003∪00008 | như #7 | như #7 | Qty | line | OutputTicket | như #7 | fct_step_status | 1, 4, 5, 8 | LpDyeingStepBuilder | Tuần 4 |
| 9 | FINISH | DYE | Derived từ bước nhuộm ngay trước theo routing; chỉ FIN thì từ #5 | — | Line dòng OperationCode 96; phiếu Status 2; không cộng dồn, lấy phiếu nặng nhất | FPPOOutput + ProductionOutput | Completed = MAX phiếu; khác Superseded | Qty | line | OutputTicket | như #7 | fct_step_status | 1, 4, 8 | FinishStepBuilder | Tuần 4 |
| 10 | DYEING_QC | DYE | Phiếu đầu trên op 162/235 bất kể status | ProductionOutput | Σ MadeQty Status 2 ≥ PlannedQty per line; OC = ALL | FPPOOutput + ProductionOutput | Σmin/Σplan | Qty | line | OutputTicket | như #7 | fct_step_status | 1, 4 | DyeingQcStepBuilder | Tuần 4 |
| 11 | FF_INBOUND | DYE | GRN PPO Output @ DF%FFWH theo FPO, MIN Date | WFXGateway GRNSummary | Mọi FPO có ≥1 GRN; MAX | FPPO DYEP + GRNSummary | đếm FPO; kg ở OutputQty | Binary | FPO | GRN | stg_dye_fpo, stg_grn | fct_step_status | — | FfInboundStepBuilder | Phase 2 |
| 12 | FF_OUTBOUND | DYE | Per cặp (Article, màu) TP: MIN DocDate GRN Transfer from Site @ SF%FFWH | WFXGateway GRNSummary | Mọi cặp có GRN; MAX Date | FPPO Finishing + GRNSummary | đếm cặp | Binary | (Article, Color) | GRN | stg_dye_fpo, stg_grn | fct_step_status | — | FfOutboundStepBuilder | Phase 2 |
| 13 | PP_APPROVAL | SEW | Nhập tay (Sales) | API | Nhập tay | — | — | — | — | — | — | — | — | — | Không port |
| 14 | ACCESSORIES | ACC | GRN ASN from Supplier @ STRCWH theo RMPO, MIN Date | WFXGateway GRNSummary + <WFX-LIVE-DB> view | Per line (RMPO, Article) Σ GRN ≥ POQty; OC = ALL | vwModelRMPOArticleColorSizeIndentBuyerOrder | đếm line | Binary | (RMPO, Article) | GRN | stg_grn, stg_rmpo_line | fct_step_status | 7 | AccessoriesStepBuilder | Phase 2 |
| 15 | CUTTING | SEW | Phiếu đầu bất kể status | ProductionOutput | Line (FPPO, CUTT-00001, màu): Σ MadeQty Status 2 ≥ PlannedQty; OC = ALL, MAX | FPPOOutput + ProductionOutput | Σmin/Σplan | Qty | line | OutputTicket / NoOutput | stg_fppo_line, stg_output_ticket | fct_step_status | 3, 4, 5 | ProcessStepBuilders.Cutting | Tuần 2 |
| 16 | FG | SEW | Phiếu đầu | ProductionOutput | Như 15 trên EMBR-00001 ∪ PRNT-00001 | như 15 | như 15 | Qty | line | OutputTicket | như 15 | fct_step_status | 4 | ProcessStepBuilders.Fg | Tuần 2 |
| 17 | SEWING | SEW | Phiếu đầu | ProductionOutput | Như 15 trên SEWP-00001; article WIP Sewpcs chuẩn hoá qua BOM | như 15 + BOM | như 15 | Qty | line | OutputTicket | như 15 + stg_bom_routing | fct_step_status | 4, 5 | SewingStepBuilder | Tuần 2 |
| 18 | IRONING | SEW | Phiếu đầu | ProductionOutput | Như 15 trên FINS-00001 | như 15 | như 15 | Qty | line | OutputTicket | như 15 | fct_step_status | 4 | ProcessStepBuilders.Ironing | Tuần 2 |
| 19 | PACKING | SEW | Phiếu đầu | ProductionOutput | Như 15 trên PACK-00001 (IsWip 0) | như 15 | như 15 | Qty | line | OutputTicket | như 15 | fct_step_status | 4 | ProcessStepBuilders.Packing | Tuần 2 |
| 20 | WASH | SEW | Phiếu đầu | ProductionOutput | Như 15 trên WASH-00001 | như 15 | như 15 | Qty | line | OutputTicket | như 15 | fct_step_status | 4 | ProcessStepBuilders.Wash | Tuần 2 |
| 21 | PRE_FINAL_INSPECTION | SEW | Nhập tay (QA) | API | Nhập tay | — | — | — | — | — | — | — | — | — | Không port |
| 22 | QC_3RD_PARTY | SEW | Nhập tay (Sales) | API | Nhập tay | — | — | — | — | — | — | — | — | — | Không port |
| 23 | SHIPMENT | SEW | Chưa chốt | — | Chưa chốt | — | Target = ngày giao OC | — | — | — | — | — | — | — | Không port |

**Phạm vi:** Tuần 2 = step 2, 15–20 · Tuần 4 (thưởng) = 7–10 · Tuỳ chọn = 1, 5-complete, 6 · Phase 2 = step cần WFXGateway · Không port = 13, 21, 22, 23.
