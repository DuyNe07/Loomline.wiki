# Điểm lệch giữa các tài liệu

Nguyên tắc: nêu rõ, đề xuất một bên, chốt bằng PR sửa tài liệu hoặc ADR. Cột *Đề xuất* là ý kiến chờ chốt, không phải quyết định.

| # | Chủ đề | Tài liệu A | Tài liệu B | Đề xuất |
|---|---|---|---|---|
| 1 | Macro luật đếm | Nghiệp vụ §5: `is_counted(step)`, cột `is_counted_by_status` / `is_counted_by_wfx` | Kế hoạch + Mapping Silver: `count_rule(step)`, cột `is_completed` / `is_wfx_transfered` | Theo **Mapping** (thẩm quyền tên cột); sửa Nghiệp vụ §5 |
| 2 | Khoá `stg_recipe_link` | Nghiệp vụ §3.2: (WFXFPPONum, WFXRecipeCode) | Mapping Silver: grain (wfx_fppo_num, wfx_recipe_id) | Chốt khi làm step 6 (tuần 4); đo trùng bằng SQL trên bronze trước khi chọn |
| 3 | ADR | Kế hoạch nhắc "ADR-001..005 trong tài liệu kỹ thuật" | Kỹ thuật chỉ có bảng §2.3, chưa đánh số | Viết `docs/adr/ADR-001..005` từ §2.3 (việc tuần 0) |
| 4 | Mốc bắt đầu | Kế hoạch: 09/09 → 11/10 (gồm tuần 0) | Kỹ thuật: 14/09 → 11/10 | Cùng một lịch; milestone W0 bao 09–13/09 |
| 5 | Reviewer | Kỹ thuật §5.1: "main được bảo vệ, … một reviewer (chính bạn)" | GitHub không cho tác giả approve PR của mình | Required approvals = **0**; bắt buộc PR + resolve conversation + checklist template |
| 6 | Mô hình nhánh | Kỹ thuật §5.1/§5.4: chỉ `main`; git-sync kéo `main`; Argo `targetRevision: main`; `ci.yml` chạy `pull_request: branches: [main]` | Repo có `dev`, `uat` (11/09/2026) | Cụm lab theo dõi `uat`; `main` = release + tag; `ci.yml` đổi thành `branches: [dev, uat, main]`. Chốt bằng ADR-006 và sửa §5 |
| 7 | Chuẩn hoá NULL trong hash | Kỹ thuật §4.3 + Instructions: NULL → ký hiệu cố định `'∅'` | Mapping_1_Bronze cột *Hash expr*: `ISNULL(CAST(x AS nvarchar(max)),'')` | Theo **Kỹ thuật**: `''` làm NULL và chuỗi rỗng cho cùng hash (R3). Kèm: 8 cột kiểu `datetime` (strip_factory.StartDate/EndDate, strip_factory_detail.DeliveryDate, fppo_output.Start/End, production_output.WFXExportDate/InputDate/ConfirmDate) mà `CAST(... AS nvarchar)` style mặc định chỉ giữ tới phút → đổi giây sẽ không sinh U. Dùng `CONVERT(nvarchar(max), x, 126)` cho `datetime`/`datetime2` |
| 8 | Hiển thị repo | Kỹ thuật §1.2, §7 + R7 + Project Instructions §3: repo **private** | Repo `DuyNe07/Loomline` **public** | ✅ **Đã chốt 11/09/2026: giữ public**, kể cả wiki (chủ repo đánh giá logic không có giá trị với bên ngoài). Còn hiệu lực: không secret, fixture mask, không dữ liệu nguồn. Cần sửa câu "private" ở Kỹ thuật §1.2, §7, R7 và Project Instructions §3 |
| 9 | Bảng 23 bước | Mapping theo tầng › `6_Step_Mapping` | Mapping_3_Gold › `ref_step_rules` | Cùng nội dung, khác cách diễn đạt; `ref_step_rules` là bản chuẩn ([[Mapping-5-Step-Rules]]) |
| 10 | Việc "branch protection main" | Kế hoạch 02/10 (tuần 3) | `uat` đã được bảo vệ từ tuần 0 | Việc 02/10 đổi thành: bật required checks trên `uat` (và `main` nếu bảo vệ) |
| 11 | Runtime Kubernetes | Kỹ thuật §1.4, §3.1–3.4, §3.6 + Project Instructions §4: Docker Desktop, context `docker-desktop`, `host.docker.internal`, kind chỉ ở phase 2 | Quyết định 11/09/2026: Docker Engine trong WSL2 + kind | ✅ **Đã chốt: bỏ Docker Desktop** — xem [[Runtime-k8s-tren-WSL2]]. Cần sửa Kỹ thuật §3.1 (runtime, context), §3.3 (PVC), §3.4 (`host.docker.internal` → IP LAN + firewall), §3.6 (tài nguyên theo `.wslconfig`), §6.2 (kind không còn là 'chỉ phase 2') và Project Instructions §4. Viết `docs/adr/ADR-007.md` |
