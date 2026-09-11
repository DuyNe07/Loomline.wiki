# Hướng dẫn GitHub Project

Project: <https://github.com/users/DuyNe07/projects/4> · Milestones: <https://github.com/DuyNe07/Loomline/milestones>

## Cấu trúc

| Thứ | Nguồn trong Kế hoạch | Trên GitHub |
|---|---|---|
| Tuần 0–4 | `4_Dashboard` | Milestone `W0 · …` … `W4 · …` (hạn = Chủ nhật của tuần) + Phase 2 |
| Việc theo ngày (33) | `1_Timeline` | Issue `type:task`, checklist = các vế của "Việc cụ thể" |
| DoD tuần (5) | `3_DoD` (+ W0 từ §8 Kỹ thuật) | Issue `type:dod` là **parent**; việc trong tuần là sub-issue |
| Rủi ro R1–R8 | `6_RuiRo` | Issue `type:risk`, gắn vào milestone tuần rủi ro chạm tới |
| Backlog P2-01…P2-13 | `5_Backlog_Phase2` | Issue `type:phase-2`, milestone *Phase 2 · Backlog* |

## Trường tuỳ chỉnh

| Trường | Kiểu | Dùng |
|---|---|---|
| Status | có sẵn | Todo · In Progress · Done |
| Tuần | single select | W0 … W4, Phase 2 |
| Dòng công việc | single select | Chuẩn bị, Hạ tầng, Bronze, Silver, Gold, Ba luồng, CI/CD, Scale, Kể chuyện, Nhuộm (thưởng), Rủi ro, Backlog |
| Loại | single select | Task, DoD, Rủi ro, Phase 2 |
| Ưu tiên | single select | Cao, Trung bình, Thấp |
| Giờ dự kiến / Giờ thực tế | number | điền Giờ thực tế khi đóng việc |
| Bắt đầu / Kết thúc | date | cho view Roadmap |
| Bàn giao | text | "chạy được" của việc |

"Cắt" (theo cột *Nếu trễ* của DoD) = nhãn `status:cut` + đóng issue với lý do *not planned*.

## View nên tạo tay (API chưa cho tạo view)

1. **Board tuần này** — Board, group theo Status, filter `milestone:"W1 · …" -label:type:risk`.
2. **Theo tuần** — Table, group theo *Tuần*, hiện cột Dòng công việc, Giờ dự kiến (sum), Giờ thực tế (sum), Bàn giao.
3. **Roadmap** — Roadmap, ngày = Bắt đầu/Kết thúc, group theo Tuần.
4. **Rủi ro & backlog** — Table, filter `label:type:risk,type:phase-2`.

Workflows (Project › ⋯ › Workflows): bật *Item closed → Done*, *Pull request merged → Done*, *Item added → Todo*.

## Nhãn

`week:0`…`week:4` · `stream:*` (10 dòng công việc) · `type:task|dod|risk|phase-2` · `prio:cao|trung-binh|thap` · `status:cut`.
