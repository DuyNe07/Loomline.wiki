> Nguồn: `Loomline_Tai_lieu_ky_thuat.docx` v1.0 (10/09/2026) · định danh khách/OC/IP đã được mask · xem [[Home]]

# 7. Bảo mật và quản trị dữ liệu

> ℹ️ **Cập nhật 11/09/2026:** chủ repo chốt giữ repo **public** (kể cả wiki). Mọi chỗ ghi "repo private" trong mục này được thay bằng quyết định đó; phần còn hiệu lực: không secret trong Git, fixture mask, không commit dữ liệu nguồn. Xem [[Diem-lech-tai-lieu]] mục 8.

Login loomline_ro chỉ có db_datareader trên 5 DB; không có quyền trên TCTNA. Lab không bao giờ đọc TCTNA để tính, chỉ đọc để đo parity.

Dữ liệu chứa tên khách hàng, mã OC, số lượng: đây là dữ liệu công ty. Repo private; fixture CI đã mask; README không dán số liệu định danh khách.

Secret: k8s Secret + env; .gitignore chặn *.env, profiles.yml có giá trị, *.bak; pre-commit detect-secrets.

Retention: land ghi đè; bronze giữ mãi; audit 90 ngày; backup 7 bản. Xoá Lab = xoá namespace và PVC.

Không có kết nối ra ngoài trừ GitHub, GHCR và mail cảnh báo; WFXGateway phase 2 phải xin login read-only riêng vì đó là server ERP prod.


---
← [[Ky-thuat-6-Scale-Van-hanh]] · [[Ky-thuat-8-Lo-trinh]] →
