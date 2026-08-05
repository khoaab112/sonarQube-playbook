# 🐳 Phần 1: Cài Đặt & Vận Hành SonarQube Bằng Docker (Local Setup)

Thư mục này hướng dẫn chi tiết cách dựng **SonarQube Server** trên máy cá nhân bằng Docker Compose và cách dùng **SonarScanner CLI Docker** để quét mã nguồn dự án.

---

## 🏗️ 1. Mô Hình Kiến Trúc Docker

```mermaid
flowchart TD
    subgraph HOST["Host Machine (Máy tính cá nhân)"]
        A["Source Code Dự án"] --> B["sonar-project.properties"]
        
        subgraph DOCKER["Docker Engine"]
            C["Container: sonarqube_local<br/>Port: 9000"]
            D["Container tạm: sonarsource/sonar-scanner-cli"]
        end
        
        A -->|"Mount Volume /usr/src"| D
        D -->|"Gửi kết quả phân tích qua host.docker.internal:9000"| C
        E["Trình duyệt Web: http://localhost:9000"] -->|"Xem báo cáo"| C
    end
```

---

## 🚀 2. Cách Khởi Chạy SonarQube Server

### Bước 1: Khởi chạy Container SonarQube
Mở Terminal tại thư mục này và chạy:

```bash
docker compose up -d
```

### Bước 2: Kiểm tra trạng thái
```bash
docker ps --filter "name=sonarqube_local"
```

### Bước 3: Truy cập Dashboard
- Địa chỉ: `http://localhost:9000`
- Tài khoản mặc định: 
  - **Username:** `admin`
  - **Password:** `admin`
- *Hệ thống sẽ yêu cầu bạn đổi mật khẩu mới ở lần đăng nhập đầu tiên.*

---

## 🔑 3. Cách Quét Mã Nguồn Bằng SonarScanner Docker

Để quét một dự án bất kỳ trên máy của bạn:

### Bước 1: Tạo Token trên SonarQube
1. Đăng nhập `http://localhost:9000`.
2. Vào **Avatar góc trên phải** -> **My Account** -> **Security**.
3. Nhập tên Token (ví dụ `my-local-token`) -> Bấm **Generate**.
4. Lấy đoạn token vừa tạo (ví dụ: `sqa_xxxxxxxxxxxxxxxxxxxxxxxx`).

### Bước 2: Tạo file `sonar-project.properties`
File mẫu `sonar-project.properties.example` đã được chuẩn bị sẵn trong thư mục `01-docker-sonarqube-setup/` của repo này.
1. Copy file `sonar-project.properties.example` sang **thư mục gốc của dự án mã nguồn cần quét**.
2. Đổi tên file thành `sonar-project.properties`.
3. Mở file và điều chỉnh các thuộc tính phù hợp với dự án (như `sonar.projectKey`, `sonar.projectName`, `sonar.sources`,...).

### Bước 3: Lệnh quét qua Docker

> ⚠️ **LƯU Ý QUAN TRỌNG:**
> - Bạn cần thay `YOUR_GENERATED_TOKEN` trong câu lệnh dưới đây bằng **Token thực tế** bạn đã sinh ra và copy ở **Bước 1** (ví dụ: `sqa_1234567890abcdef...`).
> - Trên Windows (PowerShell), phải bọc các tham số `-D` trong dấu ngoặc kép `""` để tránh lỗi PowerShell hiểu sai cú pháp.

#### Trên Windows (PowerShell):
```powershell
docker run --rm -v "${PWD}:/usr/src" sonarsource/sonar-scanner-cli "-Dsonar.host.url=http://host.docker.internal:9000" "-Dsonar.token=YOUR_GENERATED_TOKEN"
```

#### Trên Linux / macOS (Bash):
```bash
docker run --rm -v "$(pwd):/usr/src" sonarsource/sonar-scanner-cli -Dsonar.host.url=http://host.docker.internal:9000 -Dsonar.token=YOUR_GENERATED_TOKEN
```

---

## 📊 4. Hướng Dẫn Sử Dụng SonarQube Dashboard

Khi vào giao diện [http://localhost:9000](http://localhost:9000), bạn cần chú ý các thông số sau:

| Chỉ số | Ý nghĩa | Hành động khuyên dùng |
| :--- | :--- | :--- |
| **Bugs** (Reliability) | Lỗi logic có thể làm sập app hoặc sai kết quả | **Cần sửa ngay** |
| **Vulnerabilities** (Security) | Lỗ hổng bảo mật rõ ràng (SQLi, Hardcoded Key) | **Cần ưu tiên khắc phục** |
| **Security Hotspots** | Điểm nhạy cảm trong code cần con người review | Xem xét ngữ cảnh xem có an toàn không |
| **Code Smells** (Maintainability) | Code xấu, khó đọc, nợ kỹ thuật (Technical Debt) | Rảnh thì refactor, không làm sập app |
| **Duplications** | Tỷ lệ code bị lặp lại (% Duplicated Lines) | Tối ưu tái sử dụng hàm/component |

### Cách xử lý Báo Động Giả (False Positives):
Nếu SonarQube báo lỗi nhưng đó là ý đồ lập trình của bạn:
1. Vào tab **Issues** -> Chọn lỗi đó.
2. Đổi trạng thái từ `Open` sang **False Positive** hoặc **Won't Fix**.

---

## ⚠️ 5. Các Lưu Ý & Lỗi Thường Gặp (Troubleshooting)

### ❌ Lỗi 1: `ERROR Unrecognized option: .host.url=...` trong PowerShell
- **Nguyên nhân:** PowerShell hiểu nhầm tham số `-Dsonar.host.url`.
- **Cách khắc phục:** Bọc toàn bộ tham số trong ngoặc kép: `"-Dsonar.host.url=http://host.docker.internal:9000"`.

### ❌ Lỗi 2: Scanner không kết nối được SonarQube Server (`Connection Refused`)
- **Nguyên nhân:** Dùng `localhost:9000` bên trong Scanner container sẽ trỏ tới chính container đó thay vì máy host.
- **Cách khắc phục:** Luôn dùng `http://host.docker.internal:9000` khi chạy SonarScanner trong Docker.

### ❌ Lỗi 3: SonarQube container bị thoát ngay sau khi chạy (`max virtual memory areas vm.max_map_count is too low`)
- **Nguyên nhân:** Elasticsearch yêu cầu giới hạn bộ nhớ ảo cao trên Linux/WSL2.
- **Cách khắc phục (Windows WSL2 / Linux):**
  Run lệnh trong terminal host:
  ```bash
  sysctl -w vm.max_map_count=262144
  ```

---

## 🌟 6. Các Thực Thể Tốt (Best Practices)
1. **Lưu trữ dữ liệu bằng Docker Volumes:** Luôn giữ cấu hình `volumes` trong `docker-compose.yml` để không bị mất dữ liệu scan khi restart container.
2. **Luôn loại trừ các file thư viện (`sonar.exclusions`):** Bỏ qua `vendor/`, `node_modules/`, `dist/`, `storage/` để tăng tốc độ quét và tránh báo lỗi sai từ thư viện bên thứ 3.
3. **Cài đặt SonarLint trên VS Code:** Giúp phát hiện lỗi ngay khi gõ code trước khi đẩy lên SonarQube.
