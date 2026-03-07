# Website Tặng Chị Mai - Ngày 8/3

## 1. Project Overview

- **Project name**: Gói quà 8/3 cho chị Mai
- **Type**: Single-page interactive greeting card website
- **Core functionality**: Hiển thị một lá thư đẹp, khi click sẽ mở ra lời chúc ý nghĩa dành cho chị Mai - người đang dạy tiếng Trung
- **Target users**: Chị Mai (người nhận)

## 2. UI/UX Specification

### Layout Structure

- **Container**: Full viewport height, centered content
- **Main elements**:
  - Background với hiệu ứng hoa rơi nhẹ nhàng
  - Lá thư (envelope) ở giữa màn hình
  - Khung lời chúc bên trong thư (ban đầu ẩn)
  - Chữ ký người tặng

### Visual Design

**Color Palette**:
- Background: `#FFF0F5` (Lavender Blush - màu hồng nhạt)
- Envelope: `#FFB6C1` (Light Pink) với gradient `#FF69B4` → `#FFB6C1`
- Heart accent: `#FF1493` (Deep Pink)
- Text: `#8B4557` (Dusty Rose)
- Accent gold: `#FFD700` cho sao trang trí

**Typography**:
- Font chữ: 'Dancing Script', cursive (Google Fonts) cho tiêu đề và lời chúc
- Font phụ: 'Quicksand', sans-serif cho text body
- Kích thước tiêu đề: 2.5rem
- Kích thước lời chúc: 1.4rem

**Spacing**:
- Envelope size: 400px × 280px
- Padding inside envelope: 30px
- Line-height: 1.8 cho lời chúc

**Visual Effects**:
- Hiệu ứng hoa anh đào/růža rơi nhẹ trong background
- Envelope có bóng đổ (box-shadow)
- Animation mở thư: xoay lật từ từ (transform: rotateX)
- Hiệu ứng tim nhỏ bay lên khi click
- Có ánh sáng lung linh (glow effect)

### Components

**Envelope (lá thư)**:
- Hình chữ nhật với nắp gập tam giác
- Trang trí hoa và nơ nhỏ
- Hover: nhấp nháy nhẹ, cursor pointer
- Click: animation mở thư

**Message Card (thông điệp)**:
- Giấy màu trắng/hồng nhạt bên trong
- Có dòng gạch chân hoa văn
- Chữ viết tay đẹp

**Flower particles**:
- Hoa anh đào màu hồng nhỏ
- Rơi từ từ từ trên xuống
- Số lượng: 15-20 hoa

## 3. Functionality Specification

### Core Features

1. **Hiển thị lá thư ban đầu**
   - Lá thư đóng kèm hiệu ứng breathing animation nhẹ
   - Chữ "Click để mở thư" nhỏ bên dưới

2. **Mở thư khi click**
   - Animation mở nắp thư (0.8s)
   - Thẻ lời chúc trượt xuống từ từ
   - Hiệu ứng tim bay lên

3. **Lời chúc nội dung**
   ```
   Chúc chị Mai ngày 8/3 thật vui vẻ!

   Cảm ơn chị đã kiên nhẫn dạy em học tiếng Trung.
   Chúc chị luôn xinh đẹp, hạnh phúc và thành công trong cuộc sống!

   Yêu thương,
   [Tên em]
   ```

4. **Hiệu ứng background**
   - Hoa rơi liên tục
   - Không làm phiền người xem

### User Interactions
- Mouse click vào envelope để mở thư
- Chỉ mở một lần (không đóng lại)

### Edge Cases
- Mobile: envelope thu nhỏ phù hợp màn hình
- Responsive: max-width 90% cho màn hình nhỏ

## 4. Acceptance Criteria

- [ ] Trang web hiển thị đẹp trên cả desktop và mobile
- [ ] Lá thư có hiệu ứng breathing nhẹ khi chưa click
- [ ] Click vào thư sẽ mở ra với animation mượt mà
- [ ] Lời chúc hiển thị rõ ràng, đẹp mắt
- [ ] Hoa rơi trong background tạo không khí lãng mạn
- [ ] Không có lỗi JavaScript
- [ ] Tất cả fonts và resources tải được
