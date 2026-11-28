# WDLab03 — HTML5 & CSS Management Applications

Bài thực hành **WD-Lab03 (Thiết Kế Web)** — Sinh viên: **Huỳnh Tiểu Dung (21110062)**.

## Cấu trúc dự án

1. **`part1-atelierlook-lookbook/` — AtelierLook (Thư viện Lookbook Thời trang)**
   - Cá nhân hóa từ mẫu **PhotoNest**: chuyển từ sidebar sang thanh điều hướng trên cùng, bảng màu ấm với phông chữ serif cho tiêu đề, lưới 3 cột ảnh đứng 3:4, 10 ảnh vector SVG thiết kế riêng cho từng dáng trang phục, bộ lọc CSS `:checked`, cửa sổ chi tiết 2 cột `:target` (đóng bằng `#close-look` để giữ nguyên vị trí cuộn) và biểu mẫu tĩnh.
2. **`part2-prodflow-product-manager/` — ProdFlow (Quản lý Product Backlog & Lộ trình phát hành)**
   - Ứng dụng quản lý mới theo định hướng sản phẩm: bảng điều khiển Sprint 14, danh sách 10 hạng mục Backlog dạng bảng 4 cột có bộ lọc trạng thái (`:checked` + `[data-status]`), tiêu chí nghiệm thu (`<details>`), ngăn kéo chi tiết Spec trượt bên phải bằng `@keyframes` (`:target`, đóng bằng `#close-spec` không nhảy trang), bảng lộ trình 3 cột (Now · Next · Shipped) và biểu mẫu đề xuất tính năng tĩnh.

## Lưu ý chạy dự án
- Chỉ sử dụng HTML5, CSS thuần và tài nguyên SVG cục bộ; không dùng JavaScript, framework hay backend.
- Có thể mở trực tiếp tệp `index.html` khi ngoại tuyến hoặc chạy qua Apache `localhost`.
