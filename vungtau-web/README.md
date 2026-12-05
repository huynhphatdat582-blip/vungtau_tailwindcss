# Du lịch Vũng Tàu — Tailwind CSS

Website HTML nhiều trang, Tailwind CSS 4.1.10 và JavaScript thuần. Giữ nội dung, hình ảnh và video gốc. Các breakpoint 850px và 650px được viết bằng CSS thuần trong `css/responsive.css`.

## Chạy website
1. Giải nén, mở thư mục `vungtau-web` (chứa `index.html`) trong VS Code.
2. Mở `index.html` bằng Live Server hoặc trình duyệt. CSS đã được biên dịch sẵn, không cần npm để xem website.

## Chỉnh sửa Tailwind
Cài Node.js, mở Terminal tại thư mục chứa `package.json` rồi chạy:

```sh
npm install
npm run dev
```

Mở Live Server riêng để xem giao diện. Khi hoàn tất, chạy `npm run build` để cập nhật `css/tailwind.css`. Không sửa trực tiếp CSS được sinh tự động.

## GitHub Pages
Sao chép nội dung trong thư mục `vungtau-web` vào thư mục gốc repository `vungtau` hiện có (giữ `.git` của repository). Đảm bảo `index.html` nằm ở gốc. Commit và push lên main; chọn Settings > Pages > Deploy from a branch > main > / (root). Không cần gh-pages hay Vite. Không commit node_modules.

## Cấu trúc
- `index.html`: Trang chủ.
- `html/`: Giới thiệu, Địa điểm, Ẩm thực, Liên hệ và bản trang chủ tương thích đường dẫn cũ.
- `css/input.css`: nguồn Tailwind.
- `css/tailwind.css`: CSS Tailwind đã biên dịch.
- `css/responsive.css`: media queries CSS thuần.
- `js/main.js`: menu mobile.
- `img/`, `video/`: tài nguyên gốc.
