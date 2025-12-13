# 🍼 Quỹ Sữa Cho Beo - Baby Beo Milk Fund

<div align="center">

![Baby Beo](https://img.shields.io/badge/Boss-Beo%20👶-FF69B4?style=for-the-badge)
![Age](https://img.shields.io/badge/Age-5%20months-blue?style=for-the-badge)
![Status](https://img.shields.io/badge/Status-Always%20Hungry-orange?style=for-the-badge)
![Funding Goal](https://img.shields.io/badge/Goal-Unlimited%20Milk-success?style=for-the-badge)

**Dự án quyên góp Giáng Sinh 2024 đầy hài hước để mua sữa cho Boss Beo 5 tháng tuổi** 🎄

[Live Demo](https://hisu87.github.io/nuoibeo) | [Report Bug](https://github.com/hisu87/nuoibeo/issues) | [Request Feature](https://github.com/hisu87/nuoibeo/issues)

</div>

---

## 📖 Giới Thiệu

Chào mừng đến với **Quỹ Sữa Cho Beo** - một trang web quyên góp Giáng Sinh độc đáo được thiết kế bởi "Bố Beo" (tranh thủ lúc con ngủ 😴). Đây là một dự án vui nhộn nhằm kêu gọi mọi người đóng góp để mua sữa cho Boss Beo 5 tháng tuổi, người đang ở trong giai đoạn "ăn như hổ" và "ngủ như sóc" 🐯.

### 🎯 Mục Đích

- ✅ Kêu gọi quyên góp mua sữa cho Beo
- ✅ Minh bạch tài chính 100% (do Mẹ Beo lập)
- ✅ Giải trí với những bức ảnh "dìm hàng" của Boss Beo
- ✅ Tạo không khí Giáng Sinh vui vẻ

---

## ✨ Tính Năng

### 🎨 Giao Diện

- **Thiết kế Giáng Sinh** với hiệu ứng tuyết rơi và đèn trang trí
- **Responsive** hoàn toàn trên mọi thiết bị (mobile, tablet, desktop)
- **Animations mượt mà** với Tailwind CSS và custom keyframes
- **Thanh tiến trình "kẹo mía"** thể hiện tinh thần Giáng Sinh

### 🖼️ Gallery Ảnh "Dìm Hàng"

- **12 ảnh Boss Beo** trong những khoảnh khắc "unflattering"
- **2 chế độ xem:**
  - 🧱 **Masonry Layout**: Bố cục gạch tự nhiên với chiều cao khác nhau
  - 📦 **Bento Grid**: Bố cục lưới đồng đều, hiện đại
- **Lightbox zoom**: Click vào ảnh để phóng to tối đa
- **Hover effects**: Hiệu ứng scale khi rê chuột

### 💰 Gói Tài Trợ

4 gói linh hoạt từ "Hột Xoài" đến "Trùm Sữa":

- 🥭 **Hột Xoài** - 10.000đ
- 🍊 **Đu Đủ Một Nắng** - 50.000đ
- 🎃 **Bí Đỏ Hầm** - 100.000đ
- 🥛 **Trùm Sữa** - 500.000đ

### 📊 Báo Cáo Tài Chính

- Biểu đồ thanh năng lượng động với 5 trạng thái:
  - 😴 Đang Ngủ (0-20%)
  - 🥱 Buồn Ngủ (21-40%)
  - 😐 Tỉnh Táo (41-60%)
  - 😊 Năng Động (61-80%)
  - 🤪 Siêu Năng Lượng (81-100%)
- Cập nhật tự động mỗi 30 giây

### 🏆 Bảng Vàng Cống Nạp

Danh sách top nhà tài trợ với hiệu ứng hover 3D

### 💳 Phương Thức Thanh Toán

- Chuyển khoản ngân hàng
- Momo
- ZaloPay
- ViettelPay

---

## 🚀 Cài Đặt & Sử Dụng

### Yêu Cầu

- Trình duyệt web hiện đại (Chrome, Firefox, Safari, Edge)
- Không cần cài đặt thêm gì cả!

### Chạy Local

```bash
# Clone repository
git clone https://github.com/hisu87/nuoibeo.git

# Di chuyển vào thư mục
cd nuoibeo

# Mở file index.html bằng trình duyệt
# Hoặc dùng Live Server nếu dùng VS Code
```

### Deploy Lên GitHub Pages

1. Fork repository này
2. Vào **Settings** → **Pages**
3. Chọn branch `main` và thư mục root `/`
4. Lưu lại và đợi vài phút
5. Website sẽ có tại `https://your-username.github.io/nuoibeo`

---

## 🛠️ Công Nghệ Sử Dụng

| Công Nghệ              | Mục Đích                          |
| ---------------------- | --------------------------------- |
| **HTML5**              | Cấu trúc trang web                |
| **Tailwind CSS**       | Styling và responsive design      |
| **Vanilla JavaScript** | Tương tác và animations           |
| **Font Awesome**       | Icons                             |
| **Google Fonts**       | Typography (Patrick Hand, Nunito) |
| **CSS Animations**     | Hiệu ứng tuyết rơi, đèn nhấp nháy |

---

## 📁 Cấu Trúc Thư Mục

```
nuoibeo/
├── index.html          # Trang chính (1085 dòng code "ẩu")
├── assets/             # Thư mục chứa ảnh
│   ├── 1.jpg          # Ảnh Boss Beo 1
│   ├── 2.jpg          # Ảnh Boss Beo 2
│   └── ...            # Ảnh 3-12
├── LICENSE            # Giấy phép MIT
└── README.md          # File này đây!
```

---

## 🎨 Tùy Chỉnh

### Thay Đổi Màu Sắc

Tìm và chỉnh sửa các biến màu trong CSS:

```css
--brand-red: #dc2626;
--brand-green: #16a34a;
--brand-gold: #facc15;
--brand-cream: #fef3c7;
```

### Thêm/Bớt Ảnh Gallery

1. Thêm ảnh vào thư mục `/assets/`
2. Cập nhật HTML trong section `#gallery`
3. Đảm bảo onclick handler gọi `openImage('/assets/your-image.jpg')`

### Thay Đổi Gói Tài Trợ

Chỉnh sửa section `#goi-tai-tro` trong [index.html](index.html)

---

## 🤝 Đóng Góp

Mọi đóng góp đều được chào đón! Đây là cách bạn có thể giúp đỡ:

1. 🍴 Fork repository
2. 🌿 Tạo branch mới (`git checkout -b feature/AmazingFeature`)
3. ✍️ Commit thay đổi (`git commit -m 'Add some AmazingFeature'`)
4. 📤 Push lên branch (`git push origin feature/AmazingFeature`)
5. 🔃 Mở Pull Request

---

## 📝 Changelog

### v1.0.0 (Tháng 12, 2024)

- 🎉 Phát hành phiên bản đầu tiên
- 🖼️ Thêm gallery 12 ảnh với Masonry & Bento layouts
- 🔍 Tính năng zoom ảnh lightbox
- 📊 Báo cáo tài chính động
- ❄️ Hiệu ứng tuyết rơi và đèn trang trí
- 🎯 4 gói tài trợ linh hoạt

---

## 🐛 Đã Biết Bugs

- Code "hơi ẩu" (do làm tranh thủ lúc con ngủ 😅)
- Một số hiệu ứng có thể lag trên máy cũ
- Tuyết rơi không tương thích IE11 (nhưng ai dùng IE11 nữa?)

---

## 📸 Screenshots

<div align="center">

### 🏠 Trang Chủ

![Hero Section](https://via.placeholder.com/800x400?text=Hero+Section+Screenshot)

### 🖼️ Gallery Masonry

![Gallery](https://via.placeholder.com/800x400?text=Gallery+Masonry+Layout)

### 📱 Mobile Responsive

![Mobile](https://via.placeholder.com/400x800?text=Mobile+View)

</div>

---

## 💡 Cảm Hứng

Dự án này được tạo ra từ tình yêu thương của Bố Mẹ Beo dành cho con yêu, kết hợp với chút hài hước và sự sáng tạo trong dịp Giáng Sinh. Mục đích chính là mang lại niềm vui và những khoảnh khắc đáng nhớ cho gia đình và bạn bè.

---

## 📧 Liên Hệ

**Bố Beo** - Developer tranh thủ lúc con ngủ

- GitHub: [@hisu87](https://github.com/hisu87)
- Project Link: [https://github.com/hisu87/nuoibeo](https://github.com/hisu87/nuoibeo)

---

## 📜 License

Dự án này được phát hành dưới giấy phép **MIT License** - xem file [LICENSE](LICENSE) để biết thêm chi tiết.

---

## 🙏 Cảm Ơn

- **Boss Beo** - Nguồn cảm hứng chính (và người mẫu miễn phí)
- **Mẹ Beo** - Kế toán trưởng và người lập báo cáo tài chính
- **Tailwind CSS** - Framework CSS tuyệt vời
- **Font Awesome** - Icons đẹp miễn phí
- **Bà Nội/Ngoại** - Nhà tài trợ kim cương

---

<div align="center">

### 🎄 Merry Christmas & Happy Funding! 🍼

**Made with ❤️ (and lots of coffee ☕) by Bố Beo**

⭐ Nếu bạn thấy dự án này hay, hãy cho một ngôi sao nhé! ⭐

</div>
