# Quy trình nhánh và PR

> Trạng thái: **đề xuất, cập nhật 11/09/2026**. Bổ sung cho Tài liệu kỹ thuật §5.1 (vốn chỉ có `main` + nhánh tính năng). Các điểm cần chốt nằm ở [[Diem-lech-tai-lieu]] mục 5–6.

## Ba nhánh dài hạn

| Nhánh | Vai trò | Ai ghi | Bảo vệ | Môi trường gắn với (đề xuất) |
|---|---|---|---|---|
| `dev` | Tích hợp hằng ngày; mọi nhánh tính năng merge vào đây | PR từ `w{n}/…`, `fix/…` (squash) | Nhẹ hoặc không | `dev`: dbt `--target dev` → schema `dev_duy` trong WSL2 |
| `uat` | Bản đã kiểm, sẵn sàng chạy trong cụm | Chỉ PR từ `dev` (merge commit) hoặc `hotfix/…` | **Có** (bảng dưới) | `lab`: cụm k8s local, git-sync + Argo CD theo dõi `uat` |
| `main` | Bản phát hành, gắn tag `v0.x.0` cuối tuần | Chỉ PR từ `uat` (merge commit) | Khuyến nghị bật cùng rule | Portfolio, README, tag release |

## Luồng một thay đổi

```text
w2/stg-fppo-line ──squash──▶ dev ──merge commit──▶ uat ──merge commit + tag──▶ main
                    (CI)          (CI + kiểm lab)         (cuối tuần: v0.2.0)
```

1. Tạo nhánh từ `dev`: `git switch dev && git pull && git switch -c w2/stg-fppo-line`.
2. Tự kiểm trong WSL2: `cd dbt && dbt build --select stg_fppo_line+ --target dev`.
3. PR vào `dev`, body có `Refs #<issue>`; squash merge.
4. Khi xong một cụm việc (tối đa mỗi 1–2 ngày): PR `dev → uat`, chọn **Create a merge commit** (không squash, không rebase) để hai nhánh không lệch lịch sử.
5. Cuối tuần: kiểm DoD, PR `uat → main` (merge commit), tag `v0.x.0`.
6. Sửa gấp trên cụm: `hotfix/<slug>` từ `uat` → PR vào `uat` → PR `uat → dev` để đồng bộ ngược.

Tên nhánh tính năng giữ quy ước §5.1: `w1/landing-bronze`, `w2/dbt-silver`, …

## Rule bảo vệ nhánh `uat` (script `bootstrap.py protect`)

| Rule | Giá trị | Vì sao |
|---|---|---|
| Bắt buộc PR | Có | Không ai push thẳng, kể cả owner |
| Số approval tối thiểu | **0** | GitHub không cho tác giả tự approve PR của mình; repo một người mà đặt 1 là khoá cứng nhánh. Kỷ luật review nằm ở checklist PR template |
| Dismiss stale approvals | Có | Vô hại khi 0 approval; đúng khi sau này có người review |
| Bắt buộc resolve conversation | Có | Comment tự review phải được đóng |
| Status checks bắt buộc | **Chưa** (tới khi có `ci.yml`, tuần 3) → sau đó `lint`, `dag-integrity`, `diff-unit`, `dbt-build`, strict | Bắt check chưa tồn tại sẽ chặn mọi PR vĩnh viễn |
| Áp cho admin | Có | Owner cũng phải qua PR |
| Force push / xoá nhánh | Cấm | |
| Linear history | **Không** | Nhánh môi trường cần merge commit; squash/rebase khi promote làm `dev` và `uat` lệch SHA, PR sau lặp lại commit cũ |

Bật check sau khi `ci.yml` chạy xanh ít nhất một lần: `python tools/github-bootstrap/bootstrap.py protect --checks lint,dag-integrity,diff-unit,dbt-build`.

## Liên kết PR với issue

- Từ khoá `Closes #12` **chỉ tự đóng issue khi PR merge vào nhánh mặc định**. Nhánh mặc định hiện là `main`, nên PR vào `dev` sẽ không đóng issue.
- Hai cách: (a) đổi nhánh mặc định sang `dev` (`bootstrap.py default-branch dev`) — PR mới tự nhắm `dev`, `Closes #` hoạt động; hoặc (b) giữ `main`, dùng `Refs #12` và kéo thẻ sang *Done* trên Project khi merge vào `dev`.
- Khuyến nghị (a) cho repo một người.

## Checklist PR (có trong `.github/pull_request_template.md`)

- Issue liên quan và DoD của tuần.
- Cách kiểm: lệnh chạy và kết quả mong đợi.
- Không có secret, mật khẩu, dữ liệu định danh khách/OC/số lượng thật.
- Model mới có test và tag dbt đúng.
- Tên cột/model khớp file Mapping.

## Nhãn và commit

Commit ngắn, động từ đầu câu, tham chiếu issue: `bronze: diff template cho nhóm T (#9)`. Nhãn xem [[Huong-dan-GitHub-Project]].
