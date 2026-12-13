# Nhật ký giao việc

## 0. Đối chiếu màn hình "Lịch của tôi" với file quy ước (`.agents/rules/conventions.md`)

| STT | Điều cần kiểm | Đang thấy (trước khi sửa) | Phải là (theo quy ước) | Bằng chứng |
|---|---|---|---|---|
| 1 | Dạng ngày | `2026-12-14`, `2026-12-15` | `Thứ Hai, 14/12`, `Thứ Ba, 15/12` | `evidence/01-before-my-bookings.png`, `evidence/02-after-my-bookings.png` |
| 2 | Dạng giờ | `09:00 - 10:00`, `14:00 - 15:30` (dấu gạch ngang `-` có khoảng trắng) | `09:00–10:00`, `14:00–15:30` (dấu en-dash `–`, không khoảng trắng) | `evidence/01-before-my-bookings.png`, `evidence/02-after-my-bookings.png` |
| 3 | Hủy lịch | Bấm "Hủy lịch" bật hộp thoại trình duyệt `window.confirm('Bạn có muốn hủy lịch này?')` | Xác nhận ngay trên thẻ bằng nút `"Chắc chắn hủy"` (kèm `"Giữ lại"`), không dùng `confirm()` | `evidence/02-after-my-bookings.png` |
| 4 | Bố cục & màu/nút | Danh sách dạng thẻ (không dùng `<table>`), màu chính `#b3121b`, nút bo góc `8px` | Đạt sẵn quy ước (giữ nguyên và áp dụng `.btn-primary` cho nút `"Chắc chắn hủy"`) | `evidence/01-before-my-bookings.png`, `evidence/02-after-my-bookings.png` |

### Nguyên nhân gốc rễ ở file quy ước
- File `.agents/rules/conventions.md` chỉ có nội dung Markdown thuần, **thiếu YAML frontmatter** khai báo khóa `trigger`.
- Theo tài liệu **Rules** của Antigravity, mọi file `.md` nằm trong `.agents/rules/` **bắt buộc** phải bắt đầu bằng YAML frontmatter có `trigger` hợp lệ (`always_on`, `model_decision`, `glob`, hoặc `manual`). Nếu thiếu frontmatter hoặc giá trị `trigger` sai, Antigravity sẽ âm thầm bỏ qua (silently discard) file quy ước đó.
- **Cách sửa:** Thêm YAML frontmatter với `trigger: always_on` ở đầu file `.agents/rules/conventions.md` để quy ước tự động có mặt ở mọi hội thoại mà không cần nhắc.

```yaml
---
trigger: always_on
description: "Quy ước giao diện cho ứng dụng đặt phòng họp"
---
```

## 1. Lời giao đã dùng

| Lần | Lời giao (chép nguyên văn) | Agent trả về gì | Bạn kiểm thế nào |
|---|---|---|---|
| 1 | `hoàn thành bài tập 4 theo đề bài cho tôi` (kèm đề bài Ex04 và thư mục `homework-session-05-bank`) | Đọc `.agents/rules/conventions.md`, `src/MyBookings.jsx`, tài liệu Rules của Antigravity; xác định nguyên nhân thiếu YAML frontmatter `trigger: always_on`; thêm frontmatter vào `conventions.md`; sửa `MyBookings.jsx` theo đúng quy ước và chụp ảnh trước/sau. | Chạy `ex04/app` trên `http://localhost:5190/`, đối chiếu màn hình "Lịch của tôi" trước/sau, kiểm tra `npm run build` thành công, bấm "Hủy lịch" xác nhận không hiện `window.confirm()` mà hiện nút `"Chắc chắn hủy"` ngay trên thẻ. |
| 2 | *(Thực hiện ở hội thoại mới mở tại thư mục `ex04/app`)* `Hiện tại bạn đang thấy những quy tắc (rules) nào của dự án này?` | *(Chụp ảnh câu trả lời của agent liệt kê đúng các quy ước trong `.agents/rules/conventions.md` và lưu vào `evidence/03-new-chat-rules-check.png`)* | Kiểm tra agent tự động nhận diện đủ 4 quy ước trong `.agents/rules/conventions.md` mà không cần dán nội dung. |

## 2. Một chỗ agent làm lệch hoặc làm thiếu

- Lệch gì: Ban đầu khi kiểm tra màn hình "Lịch của tôi", cổng `5190`/`5191` đang bị chiếm bởi tiến trình cũ từ bài `ex03`, khiến trình duyệt hiển thị dữ liệu của bài trước (`Lịch test trùng`) thay vì dữ liệu gốc của `ex04` (`Họp nhóm tuần` ngày `2026-12-14`).
- Phát hiện bằng cách nào: Đối chiếu trực tiếp ảnh chụp màn hình đầu tiên với dữ liệu trong `ex04/app/server/data.db` qua lệnh `npm run show:bookings`.
- Đã xử lý và kiểm lại ra sao: Dừng tiến trình cũ đang chiếm cổng `5190`/`5191`, khởi động lại backend và Vite của `ex04/app`, chụp lại ảnh trước khi sửa hiển thị đúng `Họp nhóm tuần` (`2026-12-14 · 09:00 - 10:00`) và `Demo cho khách` (`2026-12-15 · 14:00 - 15:30`), sau đó kiểm tra lại toàn bộ giao diện sau khi sửa.
