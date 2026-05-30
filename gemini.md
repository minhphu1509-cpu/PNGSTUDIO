# KẾ HOẠCH CHI TIẾT XÂY DỰNG WEBSITE PNG STUDIO

Tài liệu này phác thảo kế hoạch thiết kế và phát triển website dành cho công ty kiến trúc **PNG Studio** theo tiêu chuẩn cao cấp, sang trọng và hiện đại (inspired by Godly.website).

---

## 1. PHONG CÁCH THIẾT KẾ & HỆ THỐNG NHẬN DIỆN (Aesthetic & Design System)

*   **Tông màu chính (Luxury Muted Palette):**
    *   `Nền chính (Background)`: Màu tối obsidian `#0B0B0C` phối hợp với màu kem sáng tinh tế `#F7F5F0` (Hỗ trợ chuyển đổi chế độ Dark/Light sang trọng).
    *   `Màu chữ chính (Text)`: Trắng ngà `#F3F3F3` trên nền tối, hoặc xám than `#1E1E1E` trên nền sáng.
    *   `Màu nhấn (Accent)`: Vàng đồng thau / Gold `#C5A880` thể hiện sự đẳng cấp, quý phái.
    *   `Màu bổ trợ (Muted)`: Xám ấm `#8E8E93` và đen carbon `#161617`.
*   **Typography (Font chữ):**
    *   `Header/Tiêu đề chính`: **Syne** hoặc **Playfair Display** (Font chữ độc đáo, hiện đại, mang tính nghệ thuật cao).
    *   `Body/Nội dung chính`: **Inter** hoặc **Outfit** (Độ đọc tốt, tinh tế, tối giản).
*   **Hiệu ứng chuyển động (Micro-animations):**
    *   **Custom Cursor**: Con trỏ chuột tùy biến (chấm tròn nhỏ đi kèm vòng tròn lớn trễ nhịp), tự động thay đổi kích thước/hiện text khi hover vào hình ảnh hoặc nút bấm.
    *   **Smooth Scroll**: Cuộn trang mượt mà (smooth scrolling) tạo cảm giác dễ chịu.
    *   **Reveal on Scroll**: Các khối nội dung từ từ xuất hiện (fade-in up, scale nhẹ) khi cuộn tới.
    *   **Image Hover Effect**: Hình ảnh dự án zoom nhẹ kết hợp với hiệu ứng phủ màu xám ấm chuyển dần sang sắc nét.
    *   **Page Transitions**: Hiệu ứng chuyển trang mượt mà không bị giật lag.

---

## 2. BẢN ĐỒ CẤU TRÚC WEBSITE (Sitemap & Pages)

Website sẽ được xây dựng dưới dạng **Single Page Application (SPA) với Custom Router hoặc Multi-page siêu mượt** bằng HTML5, CSS3 hiện đại, và Vanilla JS để đảm bảo tốc độ tải trang tối đa (Performance 100%) và chuẩn SEO.

### Trang 1: Trang chủ (Home)
*   **Hero Section**:
    *   Fullscreen Slider các công trình tiêu biểu của PNG Studio.
    *   Tiêu đề lớn, typography sang trọng xếp chồng tinh tế.
    *   Hiệu ứng chuyển cảnh ảnh dạng mượt mà (fade & slide).
*   **About Teaser**:
    *   Giới thiệu ngắn về triết lý thiết kế của PNG Studio ("Hình khối - Ánh sáng - Cảm xúc").
    *   Ảnh chân dung người sáng lập hoặc ảnh studio có hiệu ứng parallax.
*   **Selected Projects (Dự án tiêu biểu)**:
    *   Lưới ảnh bất đối xứng (Asymmetric Grid) trưng bày 3-4 dự án đỉnh cao nhất.
    *   Hover hiện thông tin dự án cực chất.
*   **Expertise / Services (Lĩnh vực hoạt động)**:
    *   Thiết kế Kiến trúc (Architecture Design)
    *   Thiết kế Nội thất (Interior Design)
    *   Thi công Xây dựng (Construction)
    *   Quy hoạch & Cảnh quan (Urban & Landscape Design)
*   **Footer**: Thông tin liên hệ, bản đồ, mạng xã hội, đăng ký nhận tin (newsletter) với form tối giản tinh tế.

### Trang 2: Dự án (Projects Portfolio)
*   **Bộ lọc danh mục (Filter tabs)**: Tất cả / Biệt thự / Căn hộ / Thương mại / Nội thất.
*   **Grid dự án**: Lưới hình ảnh chất lượng cao, có thể tải thêm (Infinite scroll hoặc Load More).
*   **Project Detail (Chi tiết dự án)**:
    *   Khi click vào dự án sẽ hiển thị chi tiết dự án (với thông số kỹ thuật: Diện tích, Vị trí, Năm hoàn thành, Chủ đầu tư).
    *   Bộ sưu tập ảnh khổ lớn, phóng to (lightbox) để xem chi tiết kiến trúc.

### Trang 3: Dịch vụ & Quy trình (Services & Process)
*   **Quy trình làm việc 5 bước**:
    1. *Khảo sát & Tư vấn*
    2. *Thiết kế Ý tưởng (Concept Design)*
    3. *Thiết kế Kỹ thuật (Technical Design)*
    4. *Thi công & Giám sát (Construction & Supervision)*
    5. *Bàn giao (Handover)*
*   Được thiết kế dưới dạng **Interactive Accordion** hoặc **Timeline cuộn** tinh tế.

### Trang 4: Giới thiệu (About PNG Studio)
*   Chi tiết về lịch sử phát triển, triết lý kiến trúc bền vững.
*   Đội ngũ nhân sự chính (Team): Ảnh chân dung đen trắng chuyển màu khi hover.
*   Giải thưởng & Chứng nhận (Awards) dưới dạng danh sách trượt ngang hoặc dọc tối giản.

### Trang 5: Liên hệ (Contact)
*   Form liên hệ thiết kế độc đáo với viền dưới mảnh (minimalist input lines), nhãn nổi (floating labels).
*   Bản đồ định vị văn phòng PNG Studio dạng bản đồ tối tối giản (dark theme map).
*   Thông tin văn phòng: Địa chỉ, Email, Hotline kèm giờ làm việc.

---

## 3. CÔNG NGHỆ ÁP DỤNG & CẤU TRÚC THƯ MỤC

*   **Công nghệ**:
    *   HTML5 (Semantic HTML, tối ưu SEO)
    *   CSS3 (Variables, Flexbox, Grid, Keyframes, Custom Transitions)
    *   JavaScript (ES6+, Custom Router cho SPA mượt mà, API Intersection Observer cho hiệu ứng cuộn, SwiperJS cho slider nếu cần, hoặc Vanilla code).
    *   Tối ưu hóa hình ảnh sang định dạng WebP chất lượng cao nhưng dung lượng thấp.
*   **Cấu trúc thư mục dự kiến**:
    ```text
    /Website_png_studio
    ├── index.html          # File HTML chính (Single Page Entry)
    ├── gemini.md           # Kế hoạch chi tiết này
    ├── css/
    │   ├── main.css        # Reset, Design Tokens, Layout chung
    │   ├── components.css  # CSS cho Header, Footer, Nút, Form, Cursor
    │   └── pages.css       # CSS chi tiết cho các trang (Home, Projects, About, v.v.)
    ├── js/
    │   ├── router.js       # Bộ định tuyến chuyển trang không tải lại (SPA Router)
    │   ├── main.js         # Khởi tạo hiệu ứng (Cursor, Scroll reveal, Slider)
    │   └── data.js         # Dữ liệu dự án, dịch vụ (JSON-like)
    └── assets/
        ├── fonts/          # Font chữ tải cục bộ (nếu không dùng Google Fonts link)
        ├── images/         # Hình ảnh các công trình chất lượng cao
        └── icons/          # SVG icons sang trọng
    ```

---

## 4. KẾ HOẠCH TRIỂN KHAI (Roadmap)

1.  **Bước 1**: Nhận phản hồi và phê duyệt kế hoạch từ người dùng.
2.  **Bước 2**: Khởi tạo cấu trúc thư mục, chuẩn bị tài nguyên hình ảnh kiến trúc mẫu chất lượng cao (sử dụng AI tạo ảnh hoặc kho ảnh kiến trúc cao cấp).
3.  **Bước 3**: Xây dựng hệ thống CSS nền tảng (Custom Cursor, Typography, Color Palette, Scrollbar, Grid layout).
4.  **Bước 4**: Xây dựng khung HTML chính (`index.html`), hệ thống Header/Navigation mượt và Footer.
5.  **Bước 5**: Viết JavaScript Router và lưu trữ dữ liệu tại `js/data.js` để tải động nội dung các trang.
6.  **Bước 6**: Xây dựng chi tiết từng trang (Trang chủ -> Dự án -> Dịch vụ -> Giới thiệu -> Liên hệ) kèm các hiệu ứng tương tác sang trọng.
7.  **Bước 7**: Kiểm tra hiển thị responsive trên Mobile, Tablet, Desktop và tối ưu hóa SEO.

---

*Vui lòng phản hồi nếu bạn đồng ý với kế hoạch này hoặc muốn điều chỉnh bất kỳ phần nào trước khi tôi tiến hành lập trình cấu trúc và viết code.*
