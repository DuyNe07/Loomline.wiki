> Nguồn: `Loomline_Tai_lieu_ky_thuat.docx` v1.0 (10/09/2026) · định danh khách/OC/IP đã được mask · xem [[Home]]

# 8. Lộ trình 4 tuần (tóm tắt)

| **Tuần** | **Mục tiêu kỹ thuật** | **Chạy được vào Chủ nhật** | **Điều kiện xong** |
| --- | --- | --- | --- |
| 0 (09–13/09) | Chốt quyết định, repo, bật k8s, cài helm/gh, login read-only | kubectl get nodes Ready | Không viết code |
| 1 (14–20/09) | Namespace, mssql, Airflow Helm + git-sync, image, linked server, land + bronze 10 bảng nhóm O + T | Diff SCD2 chạy 2 lần | Run thứ hai 0 dòng đổi; 1 U/1 D/1 I trên bản sao; land < 3 phút |
| 2 (21–27/09) | Land 12 bảng còn lại; dbt project; silver Type 1/3/4, snapshot; gold dim + fct cho họ step phiếu sản lượng (Đan step 2, May 15–20); Cosmos | tna_orders, tna_steps_knitting, tna_steps_sewing | dbt build xanh; parity ≥ 95% trên 766 OC cho các step đó |
| 3 (28/09–04/10) | run_mode, scope, diff biết scope, tna_init, chuỗi daily Asset + registry, selvedge, serve; tna_backfill 18 tháng; ci.yml, image.yml, Argo CD | Daily 3 đêm liên tiếp; backfill một đêm | PR đỏ khi phá test; merge → pod mới trong 10 phút |
| 4 (05–11/10) | KEDA, tải ×20, đòn bẩy, số đo, README, CV; phần thưởng: Nhuộm 7–10 với BOM routing | 20 triệu dòng land + diff | < 15 phút; hpa thấy scale; README đọc hiểu trong 10 phút |

Chi tiết theo ngày, điều kiện xong, quy tắc cắt và backlog phase 2 nằm ở bảng tính *Loomline — Kế hoạch triển khai*.


---
← [[Ky-thuat-7-Bao-mat]] · [[Ky-thuat-Phu-luc-Cau-hinh-Lenh]] →
