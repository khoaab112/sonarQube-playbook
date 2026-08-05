# 📘 SonarQube Playbook — Hướng Dẫn Toàn Diện

Bộ tài liệu và cấu hình mẫu toàn diện về **SonarQube**: từ cài đặt & vận hành cục bộ bằng **Docker** cho đến **Tích hợp tự động hóa vào Pipeline CI/CD (GitHub Actions)**.


---

## 💡 SonarQube Là Gì?

**SonarQube** là một nền tảng mã nguồn mở hàng đầu dùng để **phân tích tĩnh mã nguồn (Static Code Analysis / SAST)** nhằm kiểm tra, đánh giá và duy trì chất lượng mã nguồn (Clean Code) cũng như độ bảo mật cho ứng dụng.

### ✨ Các Tính Năng & Công Dụng Chính:
* **Phát hiện Bugs & Lỗ Hổng Bảo Mật (Vulnerabilities):** Tự động quét và chỉ ra các lỗi lập trình, lỗ hổng an ninh mạng theo các tiêu chuẩn như OWASP Top 10, CWE.
* **Đo lường Nợ Kỹ Thuật (Technical Debt) & Code Smells:** Phát hiện các đoạn mã kém tối ưu, khó bảo trì và ước tính thời gian cần để khắc phục.
* **Kiểm soát Code Coverage & Duplication:** Thống kê tỷ lệ bao phủ của Unit Test và phát hiện các đoạn mã bị trùng lặp (lặp code).
* **Thiết lập Cổng Chất Lượng (Quality Gates):** Đưa ra bộ quy tắc chuẩn mực (Ví dụ: 0 Security Hotspots, Coverage > 80%). Nếu mã nguồn không đạt Quality Gate, quá trình CI/CD có thể tự động chặn việc Merge hoặc Deploy.
* **Hỗ Trợ Đa Ngôn Ngữ:** Hỗ trợ hơn 30+ ngôn ngữ lập trình và framework phổ biến (Java, JavaScript/TypeScript, Python, C/C++, C#, PHP, Go, HTML/CSS,...).

---

## 📂 Cấu Trúc Playbook

Playbook được chia thành 2 phần chính:

```text
sonarQube-playbook/
├── README.md                           # Tổng quan Playbook (File này)
├── 01-docker-sonarqube-setup/          # Phần 1: Cài đặt Docker & Hướng dẫn sử dụng SonarQube
│   ├── docker-compose.yml              # File khởi chạy SonarQube Server
│   ├── sonar-project.properties.example# File mẫu cấu hình dự án quét code
│   └── README.md                       # Hướng dẫn Docker, quy trình sử dụng, lưu ý & xử lý lỗi
└── 02-cicd-integration/                # Phần 2: Tích hợp vào CI/CD Pipeline
    ├── sonar-workflow.yml              # File GitHub Actions Workflow mẫu
    └── README.md                       # Hướng dẫn tích hợp CI/CD, SonarCloud & Quality Gates
```

---

## 🚀 Tóm Tắt Nhanh

1. **Phần 1 ([01-docker-sonarqube-setup](./01-docker-sonarqube-setup)):** 
   Dành cho Developer/Tester muốn dựng SonarQube Server nhanh chóng bằng Docker Compose trên máy cá nhân để quét và phân tích mã nguồn thủ công hoặc local.

2. **Phần 2 ([02-cicd-integration](./02-cicd-integration)):**
   Dành cho DevOps/DevSecOps muốn tự động hóa quá trình quét code, thiết lập cổng chất lượng (Quality Gate) và chặn Merge Pull Request nếu vi phạm tiêu chuẩn bảo mật.
