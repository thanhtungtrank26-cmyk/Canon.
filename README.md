# AMORA Shop — source code

Website tham khảo cấu trúc cửa hàng số hiện đại (trang chủ, danh mục, đặt hàng, QR chuyển khoản, quản trị), viết mới độc lập. Tên dự án: `shop.amora.vn`. Không chứa mã nguồn riêng tư của SHOP DHIEU.

## Chạy thử trên máy có Node.js
1. Cài Node.js 20 LTS trở lên.
2. Giải nén ZIP, mở terminal trong thư mục dự án.
3. Chạy `npm install`.
4. Sao chép `.env.example` thành `.env`, đổi `SESSION_SECRET` và `ADMIN_PASSWORD`.
5. Điền `BANK_ACCOUNT`, `BANK_OWNER`, `BANK_CODE=VCB`, `BANK_NAME=Vietcombank`.
6. Chạy `npm start`, mở `http://localhost:3000`.

## Quản trị
Mở `/admin.html`. Tài khoản mặc định `admin`; mật khẩu đọc từ `ADMIN_PASSWORD` trong `.env`. Đổi mật khẩu trước khi đưa lên mạng.

## Thanh toán và giao hàng
- QR VietQR tạo theo số tài khoản, số tiền và mã đơn hàng.
- Bản khởi tạo này KHÔNG tự đọc biến động số dư Vietcombank. Admin phải kiểm tra giao dịch thực nhận rồi bấm xác nhận. Khi xác nhận, nội dung giao hàng đã cấu hình ở sản phẩm sẽ được mở trong trang tra cứu đơn (API `/api/orders/:id`).
- Để tự động xác nhận thật, cần tích hợp webhook/API từ nhà cung cấp thanh toán hợp lệ (ví dụ cổng thanh toán có webhook); không được coi ảnh chụp chuyển khoản là bằng chứng.
- Với file tải về, hãy lưu link tải riêng trong trường nội dung giao hàng và dùng kho lưu trữ riêng tư có quyền truy cập. Không nhập mật khẩu, thông tin cá nhân không cần thiết hoặc dữ liệu tài khoản người khác.

## Triển khai
Ứng dụng cần Node.js backend và ổ đĩa bền vững cho SQLite/uploads. Không thể chỉ kéo `index.html` lên Netlify vì API và cơ sở dữ liệu chạy ở server. Có thể triển khai lên Render/Railway/Fly.io với persistent disk; trỏ domain `shop.amora.vn` sau khi có hosting và cấu hình DNS.

## Ghi chú bảo mật cần hoàn thiện trước khi bán thật
- Dùng HTTPS, secret mạnh, mật khẩu admin riêng.
- Thêm giới hạn đăng nhập, CSRF protection, xác thực email và nhật ký admin.
- Lưu file ở object storage riêng tư; tạo link tải có hạn dùng.
- Sao lưu database; bổ sung webhook thanh toán đã xác minh chữ ký.
- Trang tra cứu đơn công khai cần thêm mã truy cập riêng, không chỉ mã đơn.


## Cấu hình Render (sau khi đưa mã nguồn lên GitHub)
- Root Directory: `amora-shop` (nếu repo giữ nguyên thư mục lồng bên trong ZIP). Nếu bạn đưa toàn bộ nội dung bên trong `amora-shop` lên thẳng thư mục gốc repo thì để trống Root Directory.
- Build Command: `npm install`
- Start Command: `npm start`
- Runtime: Node 20 trở lên.
- Kiểm tra sau deploy: mở `/healthz`; nếu trả về `\{\"ok\":true,...\}` thì server đang chạy. Mở `/` để vào trang shop.
- Nếu vẫn hiện `Cannot GET /`, Render đang chạy nhầm thư mục/lệnh hoặc chưa deploy đúng commit chứa `server.js` và thư mục `public`. Kiểm tra Root Directory và Start Command như trên.
- Bật Persistent Disk cho SQLite và thư mục `uploads` trước khi bán thật; nếu không dữ liệu có thể mất khi deploy/restart.
