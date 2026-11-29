# Phin Cold Brew – Mộc Coffee (Landing Page)

Landing page cho sản phẩm **Phin Cold Brew** ("Êm như Cold Brew – Đậm như Phin", 42.000đ).

## Cấu trúc
- `index.html` – nội dung và SEO (meta, Open Graph, JSON-LD)
- `style.css` – giao diện (màu #4A2D1F, #F8F2E8, #C7763E, #FFFFFF; có dark mode)
- `script.js` – tương tác: chọn phiên bản, tính tiền, form đặt hàng, slider đánh giá, bản đồ cửa hàng
- `package.json` – chỉ dùng để chạy thử nhanh trên máy

## Chạy thử
Mở `index.html` bằng trình duyệt, hoặc:
```bash
npm start
```

## Đưa lên GitHub Pages
Settings → Pages → Deploy from a branch → `main` / root.

## Cần thay trước khi dùng thật
- Đánh giá khách hàng đang là nội dung mẫu.
- Form đặt hàng chưa gửi về máy chủ, mới chỉ sinh mã đơn trên trình duyệt.
- Link "Chỉ đường" tìm theo tên thành phố, cần thay bằng địa chỉ cửa hàng cụ thể.
- Ly sản phẩm và nền văn phòng là tranh SVG, nên thay bằng ảnh thật.
