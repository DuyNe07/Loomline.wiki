# Runtime Kubernetes trên WSL2 (thay Docker Desktop)

> **Quyết định 11/09/2026** — thay Docker Desktop + Kubernetes tích hợp bằng **Docker Engine cài thẳng trong WSL2 Ubuntu + kind**. Trang này thay phần runtime của [[Ky-thuat-3-Ha-tang]] §3.1–3.4 và §3.6; nội dung sẽ thành `docs/adr/ADR-007.md`. Ghi ở [[Diem-lech-tai-lieu]] mục 11.

## Bối cảnh

Tài liệu kỹ thuật viết cho Docker Desktop: Kubernetes bật trong Settings, tài nguyên chia trong Settings → Resources, pod ra host qua `host.docker.internal`, context `docker-desktop`. Docker Desktop là một lớp bọc: nó vẫn chạy trên cùng một VM WSL2, thêm GUI, thêm license thương mại cho tổ chức lớn, và là một biến số nữa khi mạng pod → host trục trặc (rủi ro R2).

## Quyết định

| Hạng mục | Trước | Sau |
|---|---|---|
| Container runtime | Docker Desktop 4.x | `docker-ce` (Docker Engine) cài trong WSL2 Ubuntu, chạy dưới systemd |
| Kubernetes | Bật trong Settings, context `docker-desktop` | **kind** (Kubernetes in Docker), cụm tên `loomline`, context `kind-loomline` |
| Chia tài nguyên | Settings → Resources | `%USERPROFILE%\.wslconfig` (`memory`, `processors`, `swap`) |
| Pod → SQL Server trên host | `host.docker.internal` | IP LAN của máy (`<lab-host>,1433`) + một rule firewall Windows |
| StorageClass | hostPath của Docker Desktop | `standard` (local-path-provisioner có sẵn trong kind), gắn ra `/mnt/loomline/data` của WSL2 |
| Đưa image vào cụm | image local thấy được ngay | `kind load docker-image` (hoặc kéo từ GHCR như production) |
| Đa node (phase 2, P2-09) | kind, tức thêm một công cụ nữa | vẫn kind — một công cụ cho cả hai giai đoạn |

Không đổi: SQL Server 2022 StatefulSet, Airflow Helm chart, KEDA, Argo CD, git-sync, toàn bộ tầng dữ liệu và CI.

## Phương án đã cân nhắc

| Phương án | Vì sao không chọn |
|---|---|
| Giữ Docker Desktop | Thêm một lớp giữa và ràng buộc license; `host.docker.internal` che mất chuyện mạng thật khi debug R2 |
| k3d (k3s trong docker) | Nhẹ hơn kind một chút, nhưng phase 2 đã định dùng kind cho bài đa node; một công cụ tốt hơn hai |
| minikube driver docker | Thêm một lớp abstraction, PVC và port-mapping rắc rối hơn |
| kubeadm một node thẳng trong WSL2 | Mất tính dựng lại nhanh; `kind delete cluster` + tạo lại là thứ cần khi làm lại tuần 1 |
| Bỏ k8s, chạy docker compose | Mất trọn chương KEDA, Argo CD, HPA — tức mất phần lớn giá trị CV |

## Hệ quả

**Tốt:** không phụ thuộc license Docker Desktop; đường mạng pod → host là đường thật (IP + firewall), debug được bằng `nc`; `kind delete cluster && kind create cluster` dựng lại sạch trong khoảng 1 phút; cùng một công cụ cho bài đa node phase 2.

**Phải trả:** thêm khoảng 2 giờ ở tuần 0 để cài; image build xong phải `kind load` mới vào được cụm (một bước mà Docker Desktop lo hộ); mất GUI xem container, thay bằng `docker ps` và `kubectl`; phải tự viết một file config cụm cho port-mapping.

**Cần chú ý:** đĩa ảo WSL2 (`ext4.vhdx`) chỉ nở ra chứ không tự co lại. Sau bài tải ×20 (≈25 GB) phải bật `sparseVhd` hoặc compact tay, nếu không ~290 GB trống sẽ tụt nhanh (rủi ro R6).

---

## Cài đặt

### 1. Giới hạn tài nguyên WSL2 (thay Settings → Resources)

Tạo `%USERPROFILE%\.wslconfig` trên Windows:

```ini
[wsl2]
memory=48GB
processors=16
swap=8GB

[experimental]
autoMemoryReclaim=gradual
sparseVhd=true
```

Áp dụng: `wsl --shutdown` trong PowerShell, rồi mở lại Ubuntu.

### 2. Bật systemd trong WSL2

```bash
sudo tee /etc/wsl.conf >/dev/null <<'EOF'
[boot]
systemd=true
EOF
```

`wsl --shutdown` lần nữa, mở lại, kiểm `systemctl is-system-running` (trả `running` hoặc `degraded` đều được).

### 3. Docker Engine

```bash
curl -fsSL https://get.docker.com | sudo sh
sudo usermod -aG docker $USER
sudo systemctl enable --now docker
newgrp docker
docker run --rm hello-world      # phải in "Hello from Docker!"
```

Gỡ Docker Desktop trên Windows trước bước này (Settings → Apps), nếu không hai bên tranh nhau `/var/run/docker.sock` và biến `DOCKER_HOST`.

### 4. kind, kubectl, helm

```bash
curl -Lo ./kind https://kind.sigs.k8s.io/dl/latest/kind-linux-amd64
chmod +x kind && sudo mv kind /usr/local/bin/
curl -LO "https://dl.k8s.io/release/$(curl -sL https://dl.k8s.io/release/stable.txt)/bin/linux/amd64/kubectl"
sudo install -m 755 kubectl /usr/local/bin/ && rm kubectl
curl -fsSL https://raw.githubusercontent.com/helm/helm/main/scripts/get-helm-3 | bash
kind version && kubectl version --client && helm version
```

### 5. File cụm — `gitops/kind/loomline-cluster.yaml`

```yaml
kind: Cluster
apiVersion: kind.x-k8s.io/v1alpha4
name: loomline
nodes:
  - role: control-plane
    extraPortMappings:
      - containerPort: 31433        # NodePort mssql → sqlcmd -S localhost,31433
        hostPort: 31433
        listenAddress: "0.0.0.0"
      - containerPort: 30080        # NodePort airflow api-server → http://localhost:8080
        hostPort: 8080
        listenAddress: "0.0.0.0"
      - containerPort: 30443        # Argo CD UI → https://localhost:8443
        hostPort: 8443
        listenAddress: "0.0.0.0"
    extraMounts:
      - hostPath: /mnt/loomline/data      # ext4 của WSL2: PVC sống sót qua delete cluster
        containerPath: /var/local-path-provisioner
```

`extraPortMappings` giữ nguyên các lệnh ở [[Ky-thuat-Phu-luc-Cau-hinh-Lenh]] (`sqlcmd -S localhost,31433`). WSL2 tự chuyển tiếp cổng, nên trình duyệt trên Windows mở `localhost:8080` là vào Airflow.

```bash
sudo mkdir -p /mnt/loomline/data && sudo chown $USER /mnt/loomline/data
kind create cluster --config gitops/kind/loomline-cluster.yaml
kubectl config use-context kind-loomline
kubectl get nodes          # loomline-control-plane   Ready   control-plane
kubectl get sc             # standard (default) — local-path
```

### 6. Đường pod → SQL Server trên host (rủi ro R2)

SQL Server nguồn chạy trên Windows, không trong cụm. `host.docker.internal` là thứ Docker Desktop tự thêm; Docker Engine không có sẵn. Dùng thẳng IP LAN của máy.

```bash
# subnet mà kind dùng, để mở firewall đúng phạm vi
docker network inspect kind -f '{{(index .IPAM.Config 0).Subnet}}'    # thường 172.18.0.0/16
ip route show default | awk '{print $3}'                              # gateway WSL2 → Windows
```

PowerShell (chạy với quyền admin, thay subnet bằng kết quả ở trên):

```powershell
New-NetFirewallRule -DisplayName "SQL Server 1433 cho WSL2/kind" `
  -Direction Inbound -Protocol TCP -LocalPort 1433 -Action Allow `
  -RemoteAddress 172.18.0.0/16,172.16.0.0/12
```

SQL Server cũng phải bật TCP/IP và lắng nghe trên IP đó (SQL Server Configuration Manager → Protocols → TCP/IP → Enabled, rồi restart service).

Kiểm từ trong cụm:

```bash
kubectl run nettest --rm -it --image=busybox --restart=Never -- nc -vz <lab-host> 1433
# mong đợi: open
```

Linked server trong `LoomlineDW` trỏ `<lab-host>,1433` thay cho `host.docker.internal`:

```sql
EXEC sp_addlinkedserver @server = N'SRC', @srvproduct = N'',
     @provider = N'MSOLEDBSQL', @datasrc = N'<lab-host>,1433';
EXEC sp_addlinkedsrvlogin @rmtsrvname = N'SRC', @useself = N'FALSE',
     @rmtuser = N'loomline_ro', @rmtpassword = N'***';   -- giá trị lấy từ Secret, không lưu file
```

### 7. Image vào cụm

```bash
docker build -t loomline-airflow:dev -f docker/Dockerfile .
kind load docker-image loomline-airflow:dev --name loomline
# values.yaml: images.airflow.repository=loomline-airflow, tag=dev, pullPolicy=IfNotPresent
```

Từ tuần 3, khi `image.yml` đã đẩy lên GHCR, cụm kéo từ GHCR bằng `imagePullSecret` như cũ và không cần `kind load` nữa.

## Runbook bổ sung

| Tình huống | Làm gì |
|---|---|
| Mở máy lại, `kubectl` báo connection refused | WSL2 tắt khi shutdown. `wsl -d Ubuntu`, rồi `docker start loomline-control-plane`; đợi ~30 giây cho control-plane lên |
| Muốn dựng lại cụm sạch | `kind delete cluster --name loomline && kind create cluster --config gitops/kind/loomline-cluster.yaml`. Dữ liệu PVC vẫn còn ở `/mnt/loomline/data`; muốn sạch hẳn thì xoá thư mục đó trước |
| Đĩa Windows tụt nhanh sau bài ×20 | `wsl --shutdown`, rồi `wsl --manage Ubuntu --set-sparse true` (hoặc `Optimize-VHD` với vhdx). Xem [[Rui-ro-va-Backlog]] R6 |
| `docker` báo permission denied | Chưa vào nhóm docker: `newgrp docker` hoặc mở lại shell |
| Pod ra host 1433 timeout | Theo thứ tự: `nc` từ WSL2 → firewall rule → TCP/IP của SQL Server → subnet trong rule có khớp `docker network inspect kind` không |
