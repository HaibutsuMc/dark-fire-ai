# DARK FIRE AI — Ultimate Edition

Ứng dụng web full-stack để Việt hóa nội dung văn bản trong gói Minecraft Bedrock (`.mcaddon`, `.mcpack`, `.mcworld`, `.mctemplate`, `.zip`), có tài khoản, lịch sử cá nhân và trang quản trị.

## 1. Công nghệ

- Frontend: HTML/CSS/JavaScript thuần, responsive.
- Backend: Node.js 20+, Express.
- Cơ sở dữ liệu: SQLite (`better-sqlite3`).
- Xác thực: bcrypt + JWT.
- Xử lý gói: AdmZip.
- Dịch: Gemini API hoặc Google Cloud Translation API.

## 2. Yêu cầu

- Node.js 20 trở lên và npm.
- Gemini API key để dùng chế độ AI máy chủ; hoặc Google Cloud Translation API key cho chế độ Google.
- Với môi trường production: HTTPS, reverse proxy, sao lưu database và thư mục outputs.

## 3. Cài đặt local

```bash
# 1. Giải nén project
cd dark-fire-ai-ultimate

# 2. Cài thư viện
npm install

# 3. Tạo cấu hình
cp .env.example .env
```

Mở `.env`, bắt buộc đổi `JWT_SECRET` thành chuỗi ngẫu nhiên dài tối thiểu 32 ký tự. Cấu hình `GEMINI_API_KEY` để bật dịch AI dùng chung. Không đưa API key vào frontend hoặc commit `.env` lên Git.

Ví dụ tạo secret an toàn:

```bash
node -e "console.log(require('crypto').randomBytes(48).toString('hex'))"
```

Sau đó tạo admin:

```bash
npm run admin
```

Chạy website:

```bash
npm start
```

Mở `http://localhost:3000`.

## 4. Tạo API key

### Gemini

1. Tạo API key trong Google AI Studio.
2. Đặt key vào `GEMINI_API_KEY` trong `.env`.
3. Có thể thay `GEMINI_MODEL` nếu model bạn dùng được cấp quyền.

### Google Cloud Translation

1. Bật Cloud Translation API trong Google Cloud project.
2. Tạo API key và giới hạn key theo API/IP phù hợp.
3. Đặt vào `GOOGLE_TRANSLATE_API_KEY`.

Chế độ Google chỉ hoạt động khi máy chủ có key này.

## 5. Tài khoản và quyền

- Người dùng tự đăng ký bằng username, email và mật khẩu tối thiểu 10 ký tự.
- Admin đầu tiên được tạo qua `npm run admin`, dùng biến `ADMIN_*` trong `.env`.
- Không có form đăng ký admin công khai.
- Admin xem thống kê, người dùng, lịch sử toàn hệ thống và đổi vai trò.

## 6. Triển khai production

Nên dùng VPS/Render/Railway/Fly.io có persistent disk để giữ SQLite và file kết quả.

1. Cài Node.js 20+.
2. Đưa source lên máy chủ, chạy `npm ci` (hoặc `npm install`).
3. Khai báo biến môi trường production:
   - `NODE_ENV=production`
   - `PORT`
   - `APP_ORIGIN=https://ten-mien-cua-ban`
   - `JWT_SECRET` ngẫu nhiên dài
   - `ADMIN_USERNAME`, `ADMIN_EMAIL`, `ADMIN_PASSWORD`
   - `GEMINI_API_KEY`
4. Chạy `npm run admin` đúng một lần để tạo admin.
5. Chạy `npm start` bằng process manager như PM2 hoặc systemd.
6. Cấu hình Nginx/Caddy làm reverse proxy và bật HTTPS.
7. Gắn persistent storage cho `data/` và `outputs/`.
8. Sao lưu định kỳ `data/darkfire.sqlite` và `outputs/`.

Ví dụ Nginx tối giản:

```nginx
server {
  listen 443 ssl http2;
  server_name ten-mien-cua-ban;

  client_max_body_size 85m;

  location / {
    proxy_pass http://127.0.0.1:3000;
    proxy_http_version 1.1;
    proxy_set_header Host $host;
    proxy_set_header X-Real-IP $remote_addr;
    proxy_set_header X-Forwarded-For $proxy_add_x_forwarded_for;
    proxy_set_header X-Forwarded-Proto $scheme;
  }
}
```

## 7. Luồng xử lý

1. Người dùng đăng nhập.
2. Chọn một gói addon.
3. Server kiểm tra đăng nhập, phần mở rộng và dung lượng.
4. Server đọc các file `.json` và `.lang`, dịch các chuỗi văn bản phù hợp.
5. Những file khác được giữ nguyên; các key/identifier và chuỗi giống lệnh được bỏ qua theo heuristic.
6. Gói được nén lại, lưu trong `outputs/`, ghi lịch sử và cấp link tải có kiểm tra quyền sở hữu.

## 8. Giới hạn quan trọng — cần đọc trước khi mở công khai

Đây là nền tảng full-stack có dịch thực tế, nhưng không thể bảo đảm dịch mọi loại addon hoàn hảo. Bộ lọc hiện tập trung vào chuỗi trong JSON và `.lang`; nội dung trong `.mcfunction`, `.js`, `.properties`, ảnh, âm thanh, hoặc định dạng nhị phân không được dịch. Các chuỗi JSON được chọn bằng heuristic nên cần kiểm thử với addon thực tế.

- Một số gói Minecraft dùng schema hoặc quy ước riêng; nên kiểm tra file kết quả trong bản sao của thế giới trước khi sử dụng.
- File đầu vào được đọc trong bộ nhớ; cần giới hạn concurrency và dung lượng khi triển khai đông người.
- Nên thêm quota theo user, giới hạn chi phí API, chống spam và tác vụ nền/queue nếu phục vụ nhiều người.
- File kết quả hiện được lưu trong `outputs/` và chưa có lịch tự xóa. Cần thiết lập retention/cron và dung lượng đĩa.
- API key Gemini cá nhân được gửi qua HTTPS tới backend và chỉ dùng cho request đó; tránh ghi request body vào log.
- JWT được lưu trong localStorage để đơn giản hóa bản starter. Với triển khai nhạy cảm, cân nhắc cookie HttpOnly/Secure/SameSite và CSRF protection.
- Để tăng cường an toàn cho production: bổ sung xác minh email, quên mật khẩu, audit log, khóa tài khoản, quét file, queue worker, và kiểm thử bảo mật.

## 9. API endpoints

| Method | Endpoint | Quyền | Chức năng |
|---|---|---|---|
| GET | `/api/health` | Public | Kiểm tra server |
| POST | `/api/auth/register` | Public | Đăng ký |
| POST | `/api/auth/login` | Public | Đăng nhập |
| GET | `/api/me` | User | Thông tin tài khoản |
| POST | `/api/translate` | User | Dịch addon |
| GET | `/api/history` | User | Lịch sử cá nhân |
| GET | `/api/download/:file` | Owner | Tải file kết quả |
| DELETE | `/api/history/:id` | Owner | Xóa lịch sử/file |
| GET | `/api/admin/overview` | Admin | Thống kê |
| GET | `/api/admin/users` | Admin | Danh sách user |
| PATCH | `/api/admin/users/:id/role` | Admin | Đổi quyền |
| GET | `/api/admin/history` | Admin | Lịch sử toàn hệ thống |

## 10. Cấu trúc thư mục

```text
dark-fire-ai-ultimate/
├── public/
│   └── index.html
├── server/
│   ├── auth.js
│   ├── create-admin.js
│   ├── db.js
│   ├── index.js
│   └── translator.js
├── .env.example
├── .gitignore
├── package.json
└── README.md
```
