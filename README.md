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

## 🤖 AI PROMPT - Tạo Website Tương Tự

Nếu bạn muốn tạo một website portfolio giống hệt như thế này, copy và paste prompt sau đây vào AI (ChatGPT, Claude, Cascade, v.v.):

```
Tạo cho tôi một website portfolio cá nhân với các tính năng sau:

**Cấu trúc:**
- 3 files: index.html, styles.css, script.js
- Layout 2 cột: sidebar trái (thông tin cá nhân) + content phải (kỹ năng)
- Responsive cho mobile/tablet/desktop

**Màn hình Loading:**
- Progress bar gradient (0-100%)
- Logo với animation shimmer
- Nút "CLICK ĐỂ TIẾP TỤC" xuất hiện khi xong
- Gradient background: #667eea đến #764ba2

**Background:**
- Video background (hoặc ảnh) với overlay tối
- Hiệu ứng tuyết rơi (80 bông tuyết với animation ngẫu nhiên)
- Fixed position, z-index thấp

**Sidebar (bên trái):**
- Avatar tròn với border glow
- Animation float (lên xuống mượt mà)
- Tên + subtitle + discord tag
- 3 icon social (GitHub, Discord, Facebook) với hover effect
- Glass morphism: backdrop-filter blur, rgba background
- Sticky position trên desktop, relative trên mobile

**Content (bên phải):**
1. **Programming Skills Tags:**
   - Grid các tag: Python, HTML, JavaScript, CSS
   - Hover: scale lên, đổi màu, animation shine
   - Border gradient, backdrop blur

2. **Section "Chuyên Môn & Kỹ Năng":**
   - Title với underline gradient
   - Grid 3 cột (1 cột trên mobile)
   - 7 skill cards:
     * Full-Stack Development 🚀
     * UI/UX Design 🎨
     * Performance Optimization ⚡
     * Problem Solving 🔧
     * Responsive Design 📱
     * Innovation & Creativity 💡
     * AI-Powered Development 🤖

3. **Section "Dự Án Nổi Bật":**
   - 3 project cards:
     * Website Portfolio Cá Nhân 🌐
     * Discord Bot Đa Năng 🤖
     * Phần mềm tạo tài khoản 📊
   - Mỗi card có title + description chi tiết

4. **Section "Sẵn Sàng Hợp Tác":**
   - Glass card lớn với text mời hợp tác
   - Hover effect: 3D tilt

5. **Footer:**
   - Copyright text
   - Background tối với border top

**Hiệu ứng CSS:**
- Glass morphism: rgba background + backdrop-filter blur
- Hover cards: scale(1.05), translateY(-10px), glow shadow
- 3D tilt effect khi di chuột (mousemove rotation)
- Liquid move animation (radial gradient di chuyển)
- Scroll fade-in cho skill cards (IntersectionObserver)
- Smooth transitions (0.3-0.6s cubic-bezier)

**JavaScript Features:**
1. Loading screen với progress bar giả
2. Click nút ENTER → hide loading, show content
3. Tạo snowflakes động (80 bông, random position/size/speed)
4. Scroll animation: cards fade in khi vào viewport
5. Glass card 3D tilt effect (mousemove → rotateX/Y)
6. Auto-play nhạc nền khi load (volume 40%, loop)
7. Smooth scroll cho internal links

**Audio:**
- HTML5 <audio> tag với loop, preload="auto"
- Volume mặc định: 0.4 (40%)
- Tự động phát khi click "CLICK ĐỂ TIẾP TỤC"
- Retry logic nếu browser block autoplay

**Responsive Breakpoints:**
- Desktop: sidebar 300px sticky, content flex:1
- Tablet (max-width: 1024px): sidebar full width top, content full width
- Mobile (max-width: 768px): 
  * Grid 1 cột
  * Font size nhỏ hơn
  * Padding giảm
  * Avatar 150px

**Color Scheme:**
- Primary gradient: #667eea → #764ba2
- Accent gradient: #f093fb → #f5576c → #4facfe
- Glass cards: rgba(255,255,255,0.08) với border rgba(255,255,255,0.2)
- Text: white (#fff) với opacity 0.8-1.0
- Shadows: rgba(0,0,0,0.3-0.5)

**Fonts:**
- Font family: 'Segoe UI', Tahoma, Geneva, Verdana, sans-serif
- Font Awesome 6.5.0 cho icons

**Animations:**
- Snowflake fall: translateY(0 → 100vh)
- Float: translateY(0 → -15px → 0) trong 3s
- Shimmer: opacity pulse
- Gradient slide: background-position animation

**Z-index Layers:**
- Background video/image: -2
- Overlay: -1
- Main content: 1
- Snowflakes: 1000
- Loading screen: 10000

Code phải clean, commented, và hoạt động ngay không cần chỉnh sửa thêm.
```

**Lưu ý:** Sau khi AI tạo xong, bạn cần:
1. Thay thông tin cá nhân (tên, links, avatar)
2. Thêm file nhạc `nhacnen.mp3` (nếu muốn)
3. Thêm video/ảnh background `anhnen.mp4` hoặc `bg.jpg`
4. Thêm avatar `avatar.png`
5. Test trên nhiều trình duyệt

---

**Tạo bởi:** Cascade AI  
**Ngày:** 11/11/2025  
**Version:** 2.0 - Glass Morphism UI
