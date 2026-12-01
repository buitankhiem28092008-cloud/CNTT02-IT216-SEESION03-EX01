# Wireframe màn hình hồ sơ hội viên và xác thực Học sinh, Sinh viên

## 1. Thông số khung & lưới (Khu vực 1 - Wireframe)

* **Khung:** Rộng `1440px`, lưới 12 cột, lề trái/phải `80px`, rãnh `24px` (mỗi cột rộng `~85px`)
* **Bố cục (F-Pattern):** Tiêu đề `Hồ sơ hội viên` (`32px` đậm) → Cột trái 4 cột (`~410px`) là **Tóm tắt hồ sơ** → Cột phải 8 cột (`~846px`) gồm **Khối xác thực** (trên) và **Khối quyền lợi** (dưới), cách nhau `48px`
* **Spacing & Kích thước:** Padding thẻ `24px`, khoảng cách giữa các trường/nút `16px`, chiều cao ô nhập & nút `48px`
* **Màu thang xám & Cỡ chữ:** Chỉ dùng xám/trắng/đen; chữ phụ `#595959`, viền ô & nút `#757575`; 4 cấp chữ: `32px` / `24px` đậm / `16px` / `12px`
* **4 trạng thái Khối xác thực (luôn kèm icon + chữ):**
  * `Chưa gửi`: Ô nhập trống, nút `Gửi hồ sơ xác thực` đang mở
  * `Chờ duyệt`: Hiện file đã gửi, nút chính khóa (`Đang chờ duyệt...`)
  * `Đã xác thực`: Chế độ chỉ đọc, báo đã áp dụng giảm 20%, không còn nút gửi
  * `Cần bổ sung`: Nêu lý do lỗi cụ thể, nút `Gửi lại hồ sơ` mở lại
* **2 dòng kết quả Ngày sinh (mốc 20/11/2026):**
  * **Hội viên A (15/03/2008):** `[✓] Đủ điều kiện xem phim T18.`
  * **Hội viên B (02/12/2008):** `[!] Chưa đủ điều kiện xem phim T18. Bạn sẽ đủ 18 tuổi vào ngày 02/12/2026.`[cite: 1, 2]

---

## 2. Kiểm bản nháp AI & Viết lại bằng C.R.A.F.T (Khu vực 2)

* **Lỗi bản nháp AI:**
  * *"Sinh viên được giảm 25% giá vé mọi ngày trong tuần."* → Sai số liệu (đúng là **20%**, chỉ **T2–T6**, không giảm cuối tuần & phụ thu VIP `15.000đ`), vi phạm **Heuristic #2 & #5**
  * *"Lỗi 403: dữ liệu ảnh không hợp lệ."* → Dùng mã lỗi kỹ thuật, thiếu lý do cụ thể và cách sửa, vi phạm **Heuristic #9**
* **Kết quả sau prompt C.R.A.F.T:**
  * **Quyền lợi (67/70 ký tự):** `HSSV: Giảm 20% vé cơ bản T2-T6. Không giảm cuối tuần & phụ thu VIP.`
  * **Từ chối (93/100 ký tự):** `Ảnh bị mờ/mất góc. Vui lòng chụp lại thẻ HSSV rõ mặt, họ tên (JPG/PNG, dưới 5MB) và gửi lại.`[cite: 1, 2, 3]

---

## 3. Ba ghi chú Heuristic & Checklist nộp bài (Khu vực 3)

* **#1 Hiển thị trạng thái:** Luôn gắn icon + chữ cho 4 trạng thái để người dùng biết tiến độ xử lý
* **#5 Phòng ngừa lỗi:** Ghi rõ `JPG/PNG, dưới 5MB, rõ mặt/tên, không mất góc` và điều kiện 18 tuổi ngay lúc nhập/tải
* **#9 Nhận diện & khắc phục lỗi:** Nói rõ nguyên nhân (mờ/mất góc) và hướng dẫn chụp lại, bỏ mã lỗi `403`[cite: 1, 3]

### Checklist trước khi gửi link FigJam
- [ ] Ghi đủ số đo `px`, mã màu, cỡ chữ cạnh hình
- [ ] Chỉ dùng thang xám (không dùng màu khác)
- [ ] Bật quyền **Anyone with the link can view** trước khi copy link
## figjam
link: https://www.figma.com/board/Hgv7cj5HQKD35jvOdiWAi6/Untitled?node-id=0-1&t=XhZCJDHHc78DZL8b-1
