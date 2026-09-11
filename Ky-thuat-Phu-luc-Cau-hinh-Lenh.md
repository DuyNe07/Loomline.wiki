> Nguồn: `Loomline_Tai_lieu_ky_thuat.docx` v1.0 (10/09/2026) · định danh khách/OC/IP đã được mask · xem [[Home]]

# Phụ lục A. Connection, biến môi trường, cấu hình

| **Tên** | **Nơi khai** | **Giá trị mẫu** | **Ghi chú** |
| --- | --- | --- | --- |
| AIRFLOW_CONN_DW | Secret airflow-conns | mssql+pyodbc://loomline:***@mssql.loomline.svc:1433/LoomlineDW?driver=ODBC+Driver+18… | Mọi operator SQL |
| LOOMLINE_DB_HOST / USER / PASSWORD | Secret → env worker | mssql.loomline.svc / loomline / *** | dbt profiles env_var |
| LOOMLINE_SRC_LOGIN | Chỉ trên instance mssql (sp_addlinkedsrvlogin) | loomline_ro | Linked server SRC |
| gold.config: Greige.StoreSegment | seeds/config.csv | GFWH | Đoạn mã kho mộc trong GDINum |
| gold.config: Dyeing.GreigeSitePattern | seeds/config.csv | DF%GFWH | Kho mộc xưởng Nhuộm |
| gold.config: Dyeing.FinishedFabricWarehousePattern | seeds/config.csv | DF%FFWH | Kho vải TP Nhuộm |
| gold.config: Dyeing.SewingFabricSitePattern | seeds/config.csv | SF%FFWH | Kho vải TP May |
| gold.config: Yarn.PoNoPattern | seeds/config.csv | YRN-% | RMPO sợi |
| gold.config: Order.ArticleCategories | seeds/config.csv | Apparel,Textiles/Fabric | Lọc OC vào scope |
| gold.config: Order.IncludedOcPrefixes | seeds/config.csv | XKA,XKB,XKD | Lọc OC vào scope |
| gold.config: Scope.DailyWindowDays | seeds/config.csv | -90,180 | Cửa sổ giao hàng của daily |
| gold.config: Backfill.CompletedGraceDays | seeds/config.csv | 60 | Ngày giao + 60 ngày = coi như hoàn thành |
| gold.config: Guard.QtyDropPct | seeds/config.csv | 0.20 | Ngưỡng guard hồi quy |

# Phụ lục B. Lệnh thường dùng

```bash
# cụm
kubectl -n loomline get pods,pvc,hpa
kubectl -n loomline logs deploy/airflow-scheduler --tail=200
argocd app list && argocd app sync loomline-airflow
# airflow
kubectl -n loomline exec deploy/airflow-scheduler -- airflow dags list
kubectl -n loomline exec deploy/airflow-scheduler -- airflow dags trigger tna_init --conf '{"run_mode":"init"}'
kubectl -n loomline exec deploy/airflow-scheduler -- airflow dags backfill create --dag-id tna_backfill --from-date 2025-01-01 --to-date 2026-06-30
# dbt (WSL2)
cd dbt && dbt debug --target dev && dbt build --select tag:knitting --target dev --vars '{"run_mode":"daily","snapshot_id":"20260921T2200"}'
dbt docs generate && dbt docs serve --port 8081
# kho
sqlcmd -C -S localhost,31433 -U loomline -Q "SELECT TOP 20 * FROM audit.snapshot_log ORDER BY started_at DESC"
sqlcmd -C -S localhost,31433 -U loomline -Q "EXEC audit.rollback_snapshot @snapshot_id = '20260921T2200'"
```


---
← [[Ky-thuat-8-Lo-trinh]]
