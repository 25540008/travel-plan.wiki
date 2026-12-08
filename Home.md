Đây là nội dung trang Home cho wiki, bạn chép cả khối dưới đây vào ô nội dung (giữ tiêu đề là Home) rồi bấm Save page. Mình lấy thông tin từ README hiện tại trên main.

# 🧳 Travel Plan

Website lên kế hoạch chuyến đi: tạo chuyến, xếp lịch trình theo ngày, quản lý ngân sách và chi tiêu, dùng lại lịch trình mẫu và chia sẻ lịch trình cho bạn bè.
Đồ án môn **Internet và Công nghệ Web** (UIT).

🌐 **Demo:** https://wonderful-mud-0f12e4600.4.azurestaticapps.net
👤 **Tài khoản demo:** `demo@travelplan.vn` / `Demo@123`

---

## ✨ Tính năng chính

| Nhóm | Tính năng |
|---|---|
| Tài khoản | Đăng ký, đăng nhập (JWT), quên / đặt lại mật khẩu qua email |
| Khám phá | Trang chủ, danh sách và chi tiết điểm đến, lịch trình mẫu có lọc và phân trang |
| Chuyến đi | Tạo / sửa / xoá chuyến, dùng lại lịch trình mẫu thành chuyến của mình |
| Lịch trình | Hoạt động theo từng ngày, bản đồ, tổng quãng đường, cảnh báo mưa theo giờ |
| Ngân sách | Đặt ngân sách, thêm khoản chi theo loại, cảnh báo khi vượt ngân sách |
| Chia sẻ | Tạo link chia sẻ lịch trình, người xem có thể "Dùng lại" |
| Quản trị | Trang admin quản lý điểm đến |

## 🛠 Công nghệ

- **Backend:** Node.js 20, Express 5, Prisma ORM, PostgreSQL 16, Zod, JWT, Jest + Supertest
- **Frontend:** HTML / CSS / JavaScript thuần (ES modules), mỗi màn hình một file `.html`
- **Dịch vụ ngoài:** Open-Meteo (thời tiết), OSRM (quãng đường), Gmail SMTP (email)
- **Hạ tầng:** Docker Compose, GitHub Actions, Azure App Service + Azure Database for PostgreSQL + Azure Static Web Apps

## 🚀 Chạy trên máy (Docker)

```bash
git clone https://github.com/25540008/travel-plan.git
cd travel-plan
docker compose up -d --build
```

| Dịch vụ | Địa chỉ |
|---|---|
| Frontend | http://localhost:8080 |
| Backend | http://localhost:3000/api/health |
| PostgreSQL | `localhost:5432` (user `postgres`, mật khẩu `postgres`, db `travelplan`) |

Chạy không dùng Docker: xem mục *Chạy không dùng Docker* trong [README](https://github.com/25540008/travel-plan#readme).

## 📁 Cấu trúc thư mục

```
travel-plan/
├── Backend/            API Node.js + Express + Prisma
│   ├── prisma/         schema, migrations, seed
│   ├── src/            routes, controllers, services, middlewares, utils
│   └── tests/          Jest + Supertest
├── frontend/           HTML/CSS/JS thuần (css/, js/, img/)
├── docs/               SRS (Markdown, Word, PDF), ảnh thiết kế màn hình
├── .github/workflows/  CI và deploy
└── docker-compose.yml
```

## 📄 Tài liệu

- Đặc tả yêu cầu (SRS v1.1): [docs/SRS.md](https://github.com/25540008/travel-plan/blob/main/docs/SRS.md)
- Quy trình làm việc nhóm, quy ước Git: [CONTRIBUTING.md](https://github.com/25540008/travel-plan/blob/main/CONTRIBUTING.md)
- Kanban board: https://github.com/users/25540008/projects/1
- Sprint (Milestones): https://github.com/25540008/travel-plan/milestones

## 👥 Thành viên

| Thành viên | GitHub | Vai trò |
|---|---|---|
| Dương | [@25540008](https://github.com/25540008) | Developer |
| Khôi | [@khoi41807-source](https://github.com/khoi41807-source) | Developer |
| Hà | [@dnh-uit](https://github.com/dnh-uit) | Developer |
| Phượng | [@phuongtruong282](https://github.com/phuongtruong282) | Developer |

## 🗓 Tiến độ

5 sprint × 1 tuần, từ 22/10 đến 24/11/2026, theo Scrum trên GitHub Projects.