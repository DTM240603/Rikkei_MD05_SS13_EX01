# Bài 1: Vận dụng cơ bản - "Khắc phục lỗi Scrape Metrics"

## 1. Phân tích nguyên nhân & Trả lời câu hỏi

### Câu hỏi 1: Nếu Prometheus chạy trong Docker Container còn Backend chạy trực tiếp trên máy chủ thật (Host), thì `localhost` trong `prometheus.yml` sẽ trỏ đi đâu?

- Mỗi Docker container có một **network namespace riêng biệt** với giao diện loopback (`127.0.0.1` / `localhost`) của chính nó.
- Do đó, khi cấu hình `targets: ['localhost:8080']` bên trong container Prometheus, `localhost` sẽ **trỏ vào chính bản thân container Prometheus**, **không phải** máy chủ thật (Host) đang chạy E-commerce Backend.
- Vì bên trong container Prometheus chỉ có Prometheus chạy ở cổng `9090` và không có tiến trình nào lắng nghe ở cổng `8080`, kết nối bị từ chối ngay lập tức, dẫn đến trạng thái **`State: DOWN`** với lỗi **`Error: connection refused`** trên giao diện `http://localhost:9090/targets`.

---

### Câu hỏi 2: Sửa `prometheus.yml` để Prometheus "nhìn thấy" Backend như thế nào?

Để container Prometheus kết nối được tới dịch vụ đang chạy trên máy Host, cần thay `localhost:8080` bằng một trong các cách sau:

1. **Dùng DNS đặc biệt của Docker (`host.docker.internal:8080`)** — khuyến nghị cho môi trường local (Docker Desktop trên Windows/macOS) và hoạt động tốt trên Linux khi thêm cấu hình `extra_hosts: ["host.docker.internal:host-gateway"]` (hoặc cờ `--add-host=host.docker.internal:host-gateway`).
2. **Dùng IP thật của máy chủ Host / VPS (`<IP_VPS>:8080`)** hoặc IP cầu nối mặc định của Docker (`172.17.0.1:8080`) trên môi trường server Linux (lưu ý đảm bảo ứng dụng Backend lắng nghe trên `0.0.0.0:8080` và firewall cho phép traffic từ subnet Docker).

---

### Câu hỏi 3 (Bẫy): Endpoint mặc định của Prometheus là `/metrics`. Đối với Spring Boot, endpoint này là gì? Có cần thêm `metrics_path` không?

- **Endpoint của Spring Boot:** Khi sử dụng Spring Boot Actuator kết hợp với `micrometer-registry-prometheus`, endpoint xuất metrics theo chuẩn Prometheus là **`/actuator/prometheus`**.
- **Có cần thêm chỉ thị `metrics_path` không?** **CÓ — Bắt buộc phải thêm** `metrics_path: '/actuator/prometheus'`.
  - Nếu bỏ qua `metrics_path`, Prometheus sẽ tự động gọi vào `http://host.docker.internal:8080/metrics`, khiến Spring Boot trả về lỗi `404 Not Found` (hoặc không đúng định dạng Prometheus metrics) và target vẫn báo `DOWN`.
- *Lưu ý phía ứng dụng Spring Boot:* Đảm bảo đã thêm dependency `spring-boot-starter-actuator`, `micrometer-registry-prometheus` và mở expose endpoint trong `application.properties` (hoặc `application.yml`):
  ```properties
  management.endpoints.web.exposure.include=health,info,prometheus
  ```

---

## 2. Cấu hình `prometheus.yml` đã khắc phục

### So sánh trước và sau

**Trước khi sửa (Legacy):**
```yaml
scrape_configs:
  - job_name: 'backend'
    static_configs:
      - targets: ['localhost:8080']
```

**Sau khi sửa ([`prometheus.yml`](./prometheus.yml)):**
```yaml
global:
  scrape_interval: 15s
  evaluation_interval: 15s

scrape_configs:
  - job_name: 'prometheus'
    static_configs:
      - targets: ['localhost:9090']

  - job_name: 'backend'
    metrics_path: '/actuator/prometheus'
    static_configs:
      - targets: ['host.docker.internal:8080']
```

---

## 3. Cách chạy và kiểm tra

1. Đảm bảo ứng dụng Spring Boot Backend đang chạy trên máy Host ở cổng `8080` và truy cập được `http://localhost:8080/actuator/prometheus`.
2. Khởi chạy Prometheus bằng Docker Compose (file [`docker-compose.yml`](./docker-compose.yml) đã ánh xạ sẵn `host.docker.internal:host-gateway`):
   ```bash
   docker compose up -d
   ```
   *(Hoặc chạy trực tiếp bằng lệnh `docker run`)*:
   ```bash
   docker run -d --name prometheus \
     -p 9090:9090 \
     --add-host=host.docker.internal:host-gateway \
     -v "$(pwd)/prometheus.yml:/etc/prometheus/prometheus.yml:ro" \
     prom/prometheus:latest
   ```
3. Truy cập `http://localhost:9090/targets` và kiểm tra job `backend` chuyển sang trạng thái **`UP`**.
