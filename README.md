# 🎨 Portfolio Website - UI Mới

## 📁 Cấu trúc file

```
profile/
├── index.html          # File HTML chính
├── styles.css          # File CSS - tất cả styling
├── script.js           # File JavaScript - hiệu ứng
├── anh.png            # Avatar của bạn
├── bng.png            # Background image
├── frame.png          # Khung avatar (optional)
├── icon.png           # Favicon (optional)
├── nhacnen.mp3        # Nhạc nền (optional)
└── index_backup.html  # Backup file cũ
```

## ✨ Tính năng

### 1. **Loading Screen**
- Màn hình loading với progress bar
- Logo MTTOOL gradient
- Nút "Click để tiếp tục"

### 2. **Snow Effect**
- 80 bông tuyết rơi
- Animation mượt mà
- Tự động tạo khi load

### 3. **Glass Morphism**
- Cards trong suốt với blur effect
- Hover 3D tilt effect
- Liquid move animation

### 4. **Avatar**
- Float animation (bay lơ lửng)
- Khung frame (nếu có)
- Responsive sizing

### 5. **Skill Cards**
- 7 cards với icon emoji
- Scroll fade-in animation
- Hover scale & glow effect

### 6. **Background Music**
- Tự động phát (nếu browser cho phép)
- Nhấn phím **M** để toggle on/off

### 7. **Responsive**
- Mobile friendly
- Tablet optimized
- Desktop full features

## 🎯 Cách sử dụng

### Chạy website:
1. Mở file `index.html` bằng trình duyệt
2. Click nút "⚠ CLICK ĐỂ TIẾP TỤC ⚠"
3. Thưởng thức!

### Chỉnh sửa thông tin:

#### **Tên & Avatar** (index.html dòng 54-60):
```html
<h1><span class="title-glow">TÊN CỦA BẠN</span></h1>
<p class="subtitle">✨ Slogan của bạn ✨</p>
<img src="anh.png" alt="avatar" class="avatar">
```

#### **Social Links** (index.html dòng 67-75):
```html
<a href="URL_GITHUB" target="_blank" title="GitHub">
<a href="URL_DISCORD" target="_blank" title="Discord">
<a href="URL_FACEBOOK" target="_blank" title="Facebook">
```

#### **Skills Content** (index.html dòng 82-158):
Mỗi skill card có cấu trúc:
```html
<div class="skill-card">
    <span class="skill-icon">🚀</span>
    <div class="skill-title">Tên Skill</div>
    <p class="skill-desc">Mô tả...</p>
</div>
```

#### **Footer** (index.html dòng 174):
```html
<p>© 2025 Tên Bạn. Text của bạn</p>
```

## 🎨 Tùy chỉnh màu sắc

### Màu chính (styles.css):
```css
/* Loading gradient */
background: linear-gradient(135deg, #667eea 0%, #764ba2 100%);

/* Glass cards */
background: rgba(255, 255, 255, 0.08);

/* Skill card hover */
background: rgba(255, 255, 255, 0.12);
```

### Background:
- Đổi file `bng.png` thành ảnh bạn muốn
- Hoặc xóa để dùng màu đen thuần

## ⌨️ Phím tắt

- **M** - Bật/tắt nhạc nền

## 🖼️ Chuẩn bị assets

### Avatar (anh.png):
- Kích thước đề xuất: 500x500px
- Format: PNG, JPG
- Tròn hoặc vuông đều được (CSS sẽ bo tròn)

### Background (bng.png):
- Kích thước: 1920x1080px trở lên
- Format: PNG, JPG
- Chủ đề tối hoặc có overlay

### Frame (frame.png) - Optional:
- PNG trong suốt
- Kích thước lớn hơn avatar ~20%

### Icon (icon.png) - Optional:
- 512x512px
- PNG
- Hiện trên tab browser

### Music (nhacnen.mp3) - Optional:
- Format: MP3
- Không quá 10MB
- Lofi/Chill music

## 🔧 Troubleshooting

### **Không có hiệu ứng tuyết:**
- Kiểm tra console (F12)
- Reload trang (Ctrl+F5)

### **Avatar không hiển thị:**
- Đảm bảo file `anh.png` cùng thư mục
- Hoặc dùng placeholder mặc định

### **Nhạc không tự phát:**
- Trình duyệt chặn autoplay
- Click vào trang rồi nhấn M

### **Loading screen không biến mất:**
- Click nút "CLICK ĐỂ TIẾP TỤC"
- Nếu vẫn lỗi, mở Console xem lỗi

## 📱 Test responsive

1. F12 → Toggle Device Toolbar
2. Chọn device: iPhone, iPad, etc.
3. Test tất cả breakpoints

## 🚀 Deploy

### GitHub Pages:
1. Push code lên GitHub
2. Settings → Pages
3. Select branch → Save

### Netlify:
1. Drag & drop folder vào Netlify
2. Done!

### Vercel:
1. Import từ GitHub
2. Deploy

## 💡 Tips

- Tối ưu ảnh trước khi dùng (TinyPNG)
- Nén nhạc nền xuống <5MB
- Test trên nhiều trình duyệt
- Dùng Chrome DevTools để debug

## 📝 Notes

- File backup: `index_backup.html`
- Không xóa file CSS/JS
- Giữ cấu trúc folder
- Test sau mỗi lần sửa

---

**Tạo bởi:** Cascade AI  
**Ngày:** 11/11/2025  
**Version:** 2.0 - Glass Morphism UI
