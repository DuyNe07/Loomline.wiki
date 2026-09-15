# Loomline Wiki

**Loomline** — snapshot-diff SCD pipeline for garment production tracking, on Airflow, dbt, SQL Server and Kubernetes.

Wiki này là bản đọc được trên web của bộ tài liệu dự án (Tài liệu nghiệp vụ, Tài liệu kỹ thuật, 4 file Mapping, Kế hoạch triển khai). Việc cần làm, tiến độ và trạng thái nằm trên **[GitHub Project](https://github.com/users/DuyNe07/projects/4)** và **[Milestones](https://github.com/DuyNe07/Loomline/milestones)**.

## Đọc theo mục đích

| Tôi cần… | Đọc |
|---|---|
| Hiểu TnA theo dõi gì, 23 bước, 4 mốc thời gian | [[Nghiep-vu-1-Boi-canh-TnA]] |
| Biết nguồn nào, bảng nào, nguồn ghi ra sao | [[Nghiep-vu-2-He-thong-nguon]] · [[Nghiep-vu-3-Phan-tich-tung-nguon]] |
| Luật start/complete từng bước | [[Nghiep-vu-4-Anh-xa-TnA]] · bảng tra nhanh [[Mapping-5-Step-Rules]] |
| Chín bẫy dữ liệu phải xử lý ở silver | [[Nghiep-vu-5-Chin-bay-du-lieu]] |
| SCD chọn theo thuộc tính, ba luồng, câu hỏi BA | [[Nghiep-vu-6-Anh-xa-sang-Loomline]] |
| Tên cột, khoá, vai trò hash ở bronze | [[Mapping-1-Bronze]] (nhóm [[R|Mapping-1-Bronze-R]] · [[O|Mapping-1-Bronze-O]] · [[P|Mapping-1-Bronze-P]] · [[T|Mapping-1-Bronze-T]]) |
| Biểu thức cột silver, test dbt, tag | [[Mapping-2-Silver]] |
| dim/fct gold, luật MERGE vào serve | [[Mapping-3-Gold]] · [[Mapping-4-Serve]] |
| Nhìn xuyên tầng một trang | [[Mapping-0-Xuyen-tang]] |
| Kiến trúc, hạ tầng k8s, LoomlineDW | [[Ky-thuat-1-Tong-quan]] · [[Ky-thuat-2-Kien-truc]] · [[Ky-thuat-3-Ha-tang]] |
| Dựng cụm: Docker Engine + kind trong WSL2 | [[Runtime-k8s-tren-WSL2]] |
| Landing, bronze diff, dbt, Airflow, selvedge, audit | [[Ky-thuat-4-Dich-vu-du-lieu]] |
| CI/CD, nhánh, PR | [[Ky-thuat-5-CICD]] · [[Quy-trinh-nhanh-va-PR]] |
| Scale ×20, KEDA, runbook | [[Ky-thuat-6-Scale-Van-hanh]] |
| Lịch, DoD, quy tắc cắt, rủi ro | [[Ke-hoach-Timeline-DoD]] · [[Rui-ro-va-Backlog]] |
| Chỗ các tài liệu nói khác nhau | [[Diem-lech-tai-lieu]] |
| Cách dùng Project, nhãn, trường | [[Huong-dan-GitHub-Project]] |

## Thứ tự thẩm quyền khi tài liệu mâu thuẫn

| Loại thông tin | Nguồn thắng |
|---|---|
| Tên model, tên cột, grain, test | File Mapping (1_Bronze, 2_Silver, 3_Gold) |
| Luật nghiệp vụ step, bẫy dữ liệu | Tài liệu nghiệp vụ |
| Hạ tầng, bronze diff, DAG, CI/CD | Tài liệu kỹ thuật |
| Lịch, DoD, phạm vi | Kế hoạch triển khai |

Chỗ lệch luôn được ghi ở [[Diem-lech-tai-lieu]] và chốt bằng một ADR hoặc một PR sửa tài liệu, không lặng lẽ chọn.

## Ranh giới an toàn

Repo và wiki **public** (chốt 11/09/2026). Lab chỉ **đọc** DB công ty qua login read-only; mọi thứ ghi ra nằm trong `LoomlineDW` của cụm k8s local. Không credential trong Git. Wiki đã **mask** IP máy chủ, mã OC/FPO/FPPO và mã article dùng làm ví dụ (`<OC-A>`, `<ART-B>`…); tên bảng và cột được giữ vì đó là nội dung mapping.
