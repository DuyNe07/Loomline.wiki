> Nguồn: `Loomline_Ke_hoach_trien_khai.xlsx` (cập nhật 10/09/2026) · cột công thức đếm/ghép tên của file Excel được bỏ · định danh đã mask · xem [[Home]]

# Rủi ro và backlog phase 2

## Rủi ro R1–R8 (mỗi rủi ro là một issue nhãn `type:risk`)
| Mã | Rủi ro | Khả năng | Ảnh hưởng | Xử lý |
|---|---|---|---|---|
| R1 | Cosmos hoặc provider mssql không tương thích Airflow 3.x | Trung bình | Cao | Ghim phiên bản trong requirements; fallback dbt qua BashOperator; kiểm ngay ngày 16/09 |
| R2 | Linked server từ pod tới host không kết nối được (mạng Docker Desktop) | Trung bình | Cao | Dùng host.docker.internal hoặc IP máy; mở firewall 1433 cho subnet WSL; fallback: bcp out/in |
| R3 | Diff sinh phiên bản giả vì cột hash lẫn cột kỹ thuật hoặc NULL không chuẩn hoá | Cao | Trung bình | tables.yaml liệt kê cột hash tường minh; test I/U/D; run 2 = 0 đổi là điều kiện xong tuần 1 |
| R4 | Parity thấp vì TCTNA dev lệch mirror (sync khác thời điểm) | Cao | Trung bình | Ghi snapshot_id và thời điểm sync mirror; chỉ so OC được sync gần nhau; lệch có giải thích tính là khớp |
| R5 | Thiếu giờ tuần 3 (ba luồng + CI/CD cùng lúc) | Cao | Trung bình | Quy tắc cắt: Argo CD sang tuần 4, backfill chỉ 6 tháng |
| R6 | Tải ×20 làm mssql hết RAM/đĩa | Trung bình | Trung bình | MSSQL_MEMORY_LIMIT_MB, PVC 50 GB + theo dõi; ×20 chỉ trên FPPOOutput nếu cần |
| R7 | Lộ credential hoặc dữ liệu khách hàng lên GitHub | Thấp | Rất cao | Repo private; detect-secrets pre-commit; fixture mask; rà trước khi công khai |
| R8 | Thay đổi công việc chen vào | Cao | Trung bình | Điểm dừng an toàn cuối tuần 2; mỗi tuần có tag chạy được |

## Backlog phase 2 (issue nhãn `type:phase-2`, milestone *Phase 2 · Backlog*)
| Mã | Hạng mục | Nội dung | Giờ ước | Ưu tiên |
|---|---|---|---|---|
| P2-01 | Step phụ thuộc WFXGateway: 2-start (GDN), 3, 4, 5-start, 11, 12 | Linked server thứ hai tới <wfx-gateway-host> (read-only, xin login); silver stg_gdn, stg_grn; site pattern từ gold.config | 12 | Cao |
| P2-02 | Step 14 Accessories | View <WFX-LIVE-DB> vwModelRMPOArticleColorSizeIndentBuyerOrder + GRN ASN@STRCWH theo RMPO | 6 | Trung bình |
| P2-03 | Step 1 Yarn Inbound, 5-complete, 6 LAB | Chỉ cần mirror (Barcode, Planning); có thể làm sớm nếu tuần 4 còn giờ | 6 | Trung bình |
| P2-04 | Rollup, target, leadtime % | Port TargetDecomposer, evaluator, unit/order rollup sang SQL; hoặc gọi POST /sync/rollup | 10 | Thấp |
| P2-05 | Realtime | Bridge RabbitMQ → Asset event / REST trigger tna_sync_oc theo lô OC | 8 | Thấp |
| P2-06 | Quan sát | Prometheus + Grafana (statsd exporter), OpenLineage + Marquez | 6 | Trung bình |
| P2-07 | Chất lượng | Great Expectations hoặc elementary cho dbt; báo cáo DQ | 4 | Thấp |
| P2-08 | Bảo mật | Sealed Secrets hoặc External Secrets; login riêng cho publish | 3 | Trung bình |
| P2-09 | Hạ tầng | kind 3 node; KubernetesExecutor; node selector; thử mất node | 6 | Thấp |
| P2-10 | Bronze Type 4 | Tách bronze_current + bronze_history columnstore khi phiên bản > 10 triệu | 4 | Thấp |
| P2-11 | BI | Metabase trong cụm, dashboard BA từ gold | 4 | Thấp |
| P2-12 | Spark track | Xuất bronze ra Parquet, chạy cùng model bằng Spark SQL local | 8 | Thấp |
| P2-13 | Xưởng Sợi và May đầy đủ | Step 1, 13, 21, 22, 23 (nhập tay) giữ cột trong serve; API nhập actual | 4 | Thấp |
|  |  | Tổng giờ ước | 81 |  |

Việc ngoài lịch: ghi rõ thuộc tuần nào hay P2-xx và cái giá về giờ trước khi nhận.
