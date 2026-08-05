# ⚡ Phần 2: Tích Hợp SonarQube Vào Pipeline CI/CD

Thư mục này hướng dẫn cách tích hợp **SonarQube / SonarCloud** tự động vào quy trình **DevSecOps / CI/CD (GitHub Actions)**.

---

## 🔄 1. Quy Trình Hoạt Động Trong CI/CD (Pipeline Flow)

```mermaid
flowchart TD
    A["Developer Push Code / Mở PR"] --> B["GitHub Actions Runner"]
    B --> C["Step 1: Checkout Code with fetch-depth: 0"]
    C --> D["Step 2: Run SonarScanner Action"]
    D -->|"Gửi AST & Metrics"| E["SonarQube Server / SonarCloud"]
    E -->|"Đánh giá Quality Gate"| F["Step 3: Quality Gate Check Action"]
    
    F -->|"Quality Gate PASSED"| G["🟢 Pipeline PASS<br/>Cho phép Merge PR"]
    F -->|"Quality Gate FAILED"| H["🔴 Pipeline FAIL<br/>Chặn Merge PR & Cảnh báo Dev"]
```

---

## 🆚 2. So Sánh SonarCloud vs Self-Hosted SonarQube Server

| Tiêu chí | SonarCloud (Cloud SaaS) | Self-Hosted SonarQube (Docker/VPS) |
| :--- | :--- | :--- |
| **Hạ tầng** | Do Sonar quản lý hoàn toàn | Bạn tự dựng (Docker/Kubernetes/VPS) |
| **Chi phí** | **Miễn phí** cho repo Public/Open Source | Tự trả tiền server/VPS |
| **Bảo mật** | Mã nguồn đẩy lên Cloud Sonar | Mã nguồn nằm trong mạng nội bộ |
| **Cấu hình `SONAR_HOST_URL`** | `https://sonarcloud.io` | `http://your-vps-ip:9000` |
| **Khuyên dùng cho** | Dự án cá nhân, Open Source, Team nhỏ | Dự án doanh nghiệp, bảo mật nội bộ |

---

## 🔑 3. Các Bước Cấu Hình GitHub Secrets

Trước khi chạy Workflow, bạn cần lưu thông tin xác thực vào GitHub Secrets:

1. Truy cập Repository trên GitHub -> **Settings** -> **Secrets and variables** -> **Actions**.
2. Thêm các Secret sau:
   - **`SONAR_TOKEN`**: Token lấy từ SonarQube (`My Account` -> `Security`) hoặc SonarCloud.
   - **`SONAR_HOST_URL`**: `https://sonarcloud.io` (nếu dùng SonarCloud) hoặc `http://<IP-SERVER-CỦA-BẠN>:9000` (nếu tự host).

---

## 🚦 4. Chất Lượng Mã Nguồn & Quality Gate (Cổng Chất Lượng)

### Quality Gate là gì?
Quality Gate là bộ quy chuẩn đánh giá xem mã nguồn có **đạt tiêu chuẩn để release / merge** hay không.

### Các tiêu chuẩn Quality Gate mặc định (Sonar Way):
- **New Code Vulnerabilities:** 0 lỗ hổng bảo mật mới.
- **New Code Bugs:** 0 lỗi logic mới.
- **Security Hotspots Reviewed:** 100% được xem xét.
- **Code Coverage on New Code:** >= 80%.
- **Duplicated Lines on New Code:** <= 3%.

### Tự động chặn Pull Request khi FAIL:
Khi bước `SonarQube Quality Gate Check` trong file `sonar-workflow.yml` được bật:
- Nếu code vi phạm tiêu chuẩn -> Step này bị **FAIL**.
- GitHub sẽ khoá nút **Merge Pull Request** cho tới khi lập trình viên sửa sạch các lỗi được SonarQube chỉ ra.

---

## 🌟 5. Best Practices Khi Tích Hợp CI/CD
1. **Bắt buộc dùng `fetch-depth: 0`:** Trong bước `actions/checkout`, việc thiết lập `fetch-depth: 0` là bắt buộc để SonarQube phân tích toàn bộ git history và gán trách nhiệm lỗi cho đúng tác giả (Git Blame).
2. **Quét mã mới (Clean as You Code):** Tập trung sửa lỗi trên code mới tạo (New Code) thay vì cố sửa hết nợ kỹ thuật của toàn bộ dự án cũ.
3. **Kết hợp thêm Caching:** Cache kết quả phân tích hoặc npm/composer dependencies để giúp Pipeline chạy nhanh hơn.
