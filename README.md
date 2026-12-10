# Portfolio 2026 – Trần Gia Khang (bản tương tác)

Site tĩnh, chạy ngay trên GitHub Pages. Không cần cài đặt hay build gì thêm.

## Có gì trong site
- Màn tải trang, con trỏ tuỳ biến, cuộn mượt (Lenis + GSAP, đã kèm sẵn trong `assets/js`)
- Hero với bức tường tác phẩm chuyển động
- Canvas kéo thả vô hạn chứa toàn bộ 102 tác phẩm
- Dòng thời gian Legacy 66 cuộn ngang theo từng tháng
- Màn bóc tách layer PSD 3D ("Song lộc giữa lòng di sản")
- Video reel: phim dự án, motion, video AI
- Danh sách dự án có ảnh xem trước theo chuột
- Thư viện lọc theo dự án, loại ấn phẩm và tháng; lightbox có zoom, vuốt, phím mũi tên
- Song ngữ Việt / Anh

## Font
- Tiêu đề, số, logo: **SVN-Gilroy** (Light Italic, Regular, Medium, SemiBold, Bold), file web trong `assets/fonts`
- Chữ thường, menu, nút: **Be Vietnam Pro** (Google Fonts)
- Lưu ý: SVN-Gilroy là font thương mại; đăng công khai trên web cần giấy phép Webfont.

## Cần điền trước khi đăng
Những chỗ có **viền vàng nét đứt** là chỗ cần thay (xoá class `todo` khi đã điền):
- Năm làm việc, vị trí và công ty trước đây (mục Kinh nghiệm)
- Email, Zalo/điện thoại, LinkedIn
- File CV: chép vào `assets/CV-Tran-Gia-Khang.pdf`

## Đưa lên GitHub Pages
1. Tạo repository tên `<tên-tài-khoản>.github.io`, chọn Public.
2. Bấm **Add file → Upload files**, kéo toàn bộ nội dung thư mục này vào (cả `.nojekyll`), rồi bấm **Commit changes**.
3. Vào **Settings → Pages**, chọn Branch `main` / `(root)`, rồi bấm Save.
4. Khoảng 1–2 phút sau, site chạy tại `https://<tên-tài-khoản>.github.io`.

## Thêm hoặc sửa tác phẩm
Dữ liệu nằm ở dòng `const WORKS = [...]` trong `index.html`. Mỗi tác phẩm có các trường:
- `id`: tên file ảnh trong `assets/img/` (cần 2 bản: `id.webp` và `id-s.webp`)
- `p`: dự án (`legacy`, `gladia`, `prive`, `skyline`, `phl`)
- `t`: loại (`social`, `print`, `event`, `people`, `brand`)
- `m`: tháng
- `vi`, `en`: tiêu đề
- `w`, `h`: kích thước ảnh nhỏ
