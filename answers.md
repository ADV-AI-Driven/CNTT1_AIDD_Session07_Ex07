# Báo cáo Bài 07: Hỏi đáp và spec cho hạn mức giờ đặt phòng

## 1. Bảng hỏi đáp với agent (trước khi viết spec)

| # | Câu hỏi của agent | Khuyên | Bạn chọn | Lý do |
|---|---|---|---|---|
| 1 | Mỗi người tối đa bao nhiêu giờ/tuần, có tính lẻ theo phút không? | **5 giờ/tuần** (300 phút), tính theo phút | **4 giờ/tuần** (240 phút), tính theo phút *(khác lời khuyên)* | Nhóm nhỏ, giới hạn 4 giờ/tuần chặt chẽ hơn và dễ kiểm thử biên với dữ liệu mẫu `2,5 giờ` của Nam. |
| 2 | Một tuần tính từ thứ mấy đến thứ mấy? | Thứ Hai – Chủ Nhật (tuần lịch cố định theo `date`) | **Thứ Hai – Chủ Nhật** | Khớp lịch làm việc tại Việt Nam và định dạng ngày `Thứ Hai, 14/12` trong `AGENTS.md`. |
| 3 | Lịch đã hủy (`cancelled_at`) có tính vào hạn mức không? | Không tính (chỉ cộng `cancelled_at IS NULL`) | **Không tính lịch đã hủy** | Khớp quy ước `AGENTS.md`: lịch đã hủy không hiện và không giữ chỗ. |
| 4 | Đổi lịch (làm dài thêm hoặc sang tuần khác) tính thế nào? | Loại trừ lịch cũ đang đổi rồi mới cộng lịch mới vào tuần đích | **Loại trừ lịch cũ trước khi cộng lịch mới vào tuần đích** | Tránh tính gấp đôi do hệ thống đổi lịch bằng cách hủy dòng cũ rồi tạo dòng mới. |
| 5 | Người đã vượt hạn mức từ trước xử lý ra sao? | Giữ nguyên lịch cũ, chặn thao tác làm tổng tuần > hạn mức, vẫn cho hủy | **Giữ nguyên lịch cũ; chặn đặt mới/đổi giờ khiến tổng > 4 giờ; luôn cho hủy** | Không tự làm mất lịch đã chốt, vẫn áp dụng được luật cho thao tác mới. |
| 6 | Kiểm tra ở server hay cả giao diện? | Bắt buộc ở server, hiển thị giờ đã dùng trên UI | **Bắt buộc chặn ở server (HTTP `400`), hiển thị số giờ đã dùng trên UI** | Server ngăn lách qua API; UI giúp người dùng biết trước hạn mức còn lại. |
| 7 | Lời báo lỗi tiếng Việt cần ghi những gì? | Tuần, hạn mức tối đa, giờ đã dùng và thời lượng đang đặt | **Ghi rõ tuần (`Thứ Hai, DD/MM` – `Chủ Nhật, DD/MM`), hạn mức `4 giờ`, số giờ đã dùng, thời lượng muốn đặt** | Giúp người dùng hiểu ngay vì sao bị chặn và cần hủy/rút ngắn bao nhiêu giờ. |
| 8 | Hạn mức chung hay khác nhau theo phòng/vai trò? | Áp dụng chung cho mọi người và cả 3 phòng | **Chưa biết, cần hỏi chị Linh** *(tạm thời áp dụng chung 4 giờ/tuần ở bản spec v1)* | `server/db.js` chưa có bảng phân quyền; cần chị Linh xác nhận có miễn trừ cho quản lý hay không. |

*(Điểm bổ sung từ agent: chuẩn hóa `owner` bằng cách cắt khoảng trắng thừa và không phân biệt hoa/thường vì `owner` trong SQLite là `TEXT` tự do.)*

## 2. Đối chiếu spec với từng câu đã chốt

| Câu chốt | Mục trong `docs/specs/weekly-quota.md` | Khớp? | Ghi chú kiểm lại |
|---|---|---|---|
| 1. Tối đa 4 giờ (240 phút)/tuần, tính phút | Phạm vi, Hành vi, Trường hợp biên, TC 1–2 | Đạt | Đã ghi rõ `4 giờ (240 phút)`, không còn `5 giờ`. |
| 2. Tuần Thứ Hai – Chủ Nhật | Hành vi, Trường hợp biên, TC 5 | Đạt | Có biên Chủ Nhật `20/12` và Thứ Hai `21/12`. |
| 3. Không tính lịch đã hủy | Hành vi, Trường hợp biên, TC 3 | Đạt | Lọc `cancelled_at IS NULL`, hoàn giờ khi hủy. |
| 4. Đổi lịch loại trừ dòng cũ | Hành vi, Trường hợp biên, TC 4 | Đạt | Bao gồm cả trường hợp làm dài thêm và đổi sang tuần khác. |
| 5. Lịch cũ vượt hạn mức giữ nguyên | Hành vi, TC 7 | Đạt | Giữ nguyên, vẫn cho hủy lịch. |
| 6. Chặn ở server (`400`) + hiện trên UI | Hành vi, Trường hợp biên, TC 6 | Đạt | Bao gồm gọi thẳng API bỏ qua UI. |
| 7. Thông báo tiếng Việt chi tiết | Hành vi, TC 2 | Đạt | Nêu đủ tuần, hạn mức, đã dùng, thời lượng muốn đặt. |
| 8. Ngoại lệ theo vai trò/phòng | Phạm vi | Đạt | Ghi rõ "chưa áp dụng, chờ chị Linh xác nhận". |

## 3. Tính tay 2 tiêu chí bằng dữ liệu mẫu (`server/db.js`)

Dữ liệu mẫu trong tuần **Thứ Hai, 14/12/2026 – Chủ Nhật, 20/12/2026**:
- Lịch 1: `Phòng Sen` · `Nam` · `Họp nhóm tuần` · `2026-12-14` (`09:00–10:00`) = **60 phút (1,0 giờ)**
- Lịch 2: `Phòng Mai` · `Nam` · `Demo cho khách` · `2026-12-15` (`14:00–15:30`) = **90 phút (1,5 giờ)**
- Lịch 3: `Phòng Trúc` · `Hà` · `Phỏng vấn` · `2026-12-14` (`13:30–14:30`) = **60 phút** *(của Hà, không tính cho Nam)*

→ **Tổng giờ hiện tại của Nam trong tuần 14/12:** `60 + 90 = 150 phút` (**2,5 giờ**). Hạn mức còn lại: `240 - 150 = 90 phút` (**1,5 giờ**).

| Tiêu chí | Thao tác kiểm thử | Phép tính tay | Kết quả mong đợi |
|---|---|---|---|
| **TC 1 (đúng biên)** | Nam đặt `2026-12-16` (Thứ Tư), `09:00–10:30` (90 phút = 1,5 giờ) | `150 + 90 = 240 phút = 4,0 giờ ≤ 4,0 giờ` | **Chấp nhận** (HTTP `201`, lưu vào DB) |
| **TC 2 (vượt biên)** | Nam đặt `2026-12-16` (Thứ Tư), `09:00–11:00` (120 phút = 2,0 giờ) | `150 + 120 = 270 phút = 4,5 giờ > 4,0 giờ` | **Từ chối** (HTTP `400`, DB không đổi, báo tuần `Thứ Hai, 14/12` – `Chủ Nhật, 20/12`, đã dùng `2,5 giờ`, hạn mức `4 giờ`) |
