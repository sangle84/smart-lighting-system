# Smart Lighting System

Hệ thống chiếu sáng thông minh giám sát và điều khiển đèn LED qua MQTT.
ESP32 gửi dữ liệu cảm biến và trạng thái, Backend xử lý dữ liệu và quyền truy cập,
còn React hiển thị dashboard và điều khiển thiết bị theo thời gian thực.

## Công nghệ

- **Thiết bị:** ESP32, BH1750, RCWL-0516, INA219
- **Giao tiếp:** MQTT/Mosquitto
- **Backend:** Node.js, Express, TypeScript, Socket.IO
- **Cơ sở dữ liệu:** PostgreSQL
- **Frontend:** React, TypeScript, Vite, Tailwind CSS
- **Triển khai:** Docker Compose

## Cấu trúc

```text
firmware/       Firmware ESP32
backend/        REST API, MQTT, Socket.IO và PostgreSQL
frontend/       Giao diện Web
database/       Migration và seed
deployment/     Docker Compose và Mosquitto
docs/           Tài liệu yêu cầu, API, database và kiến trúc
tests/          Simulator và kiểm thử
```

## Yêu cầu

- Node.js 20+
- npm
- Docker Desktop

## Cấu hình

Từ thư mục gốc, tạo file `.env` bằng `.env.example` rồi thay đổi các giá trị
chứa `change-me`, `replace-with` hoặc mật khẩu MQTT:

```powershell
Copy-Item .env.example .env
```

Không commit file `.env`. Với Docker Compose, các biến PostgreSQL và mật khẩu
MQTT bắt buộc phải được khai báo trong `.env`.

## Chạy toàn bộ hệ thống

```powershell
docker compose --env-file .env -f deployment/docker-compose.yml up -d --build
```

Sau khi khởi động:

- Frontend: <http://localhost:5173>
- Backend: <http://localhost:3100>
- Health check: <http://localhost:3100/health>
- PostgreSQL: `localhost` cổng `POSTGRES_PORT`
- Mosquitto: `localhost:1883`

## Chạy riêng từng phần

### Backend

```powershell
cd backend
npm install
npm run dev
```

Kiểm tra backend:

```powershell
npm run typecheck
npm run build
npm test
```

### Frontend

```powershell
cd frontend
npm install
$env:VITE_API_URL = "http://127.0.0.1:3100"
npm run dev -- --host 127.0.0.1
```

Mở <http://127.0.0.1:5173>.

## Kiểm thử với Docker

```powershell
docker compose --env-file .env -f deployment/docker-compose.yml up -d postgres mosquitto
cd backend
npm test
```

## Tài liệu

- [Yêu cầu hệ thống](docs/PRD.md)
- [Kiến trúc](docs/ARCHITECTURE.md)
- [REST API và MQTT](docs/API_SPEC.md)
- [Cơ sở dữ liệu](docs/DATABASE.md)
- [Giao diện](docs/UI.md)
- [Quy tắc phát triển](docs/PROJECT-RULES.md)

## Phạm vi hiện tại

Đây là prototype phục vụ đồ án. Hệ thống hỗ trợ 1 node ESP32 vật lý
`LIGHT-001` và thiết bị mô phỏng `LIGHT-002` để kiểm thử phân quyền.
Firmware phần cứng hiện đang tạm hoãn; các chức năng ngoài phạm vi như AI/ML,
OTA, RGB, camera và mobile app riêng không được triển khai.
