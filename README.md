# MTA Data Portal · SMTA và XMTA

Báo cáo của nhóm 519 về thiết kế cơ sở dữ liệu quản lý điểm học viên và kết quả kiểm tra thể lực quân sự.

## Xem giao diện trên máy

Cài Node.js và npm, mở terminal tại thư mục chứa package.json rồi chạy

```sh
npm install
npm run dev
```

Mở địa chỉ Local mà Vite in ra. Để kiểm tra bản đóng gói, dừng máy chủ phát triển rồi chạy

```sh
npm run lint
npm run build
npm run preview
```

## Kiểm tra trước khi gửi thay đổi

- Kiểm tra tiêu đề tiếng Việt, logo và điều hướng ở cả màn hình hẹp và rộng.
- Đối chiếu trường điểm và kết quả thể lực với mô hình dữ liệu khi sửa nội dung báo cáo.
- Dùng dữ liệu minh họa khi chụp màn hình hoặc ghi nhận lỗi. Không đưa hồ sơ học viên thật vào issue.

Nếu trang tải được nhưng thiếu ảnh, kiểm tra đường dẫn tài nguyên trong bản build và tên tệp có đúng chữ hoa, chữ thường trên máy chủ.
