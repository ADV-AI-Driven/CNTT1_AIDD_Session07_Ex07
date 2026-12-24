# Nhật ký giao việc

## 1. Lời giao đã dùng

| Lần | Lời giao (chép nguyên văn) | Agent trả về gì | Bạn kiểm thế nào |
|---|---|---|---|
| 1 | `Chị Linh nhắn: "Mỗi người một tuần chỉ được đặt một số giờ thôi." Đọc AGENTS.md và server/db.js, đặt câu hỏi làm rõ từng trường hợp biên (kèm lời khuyên), chưa viết code.` | 8 câu hỏi kèm lời khuyên (`Khuyên`) và lưu ý về chuẩn hóa cột `owner` (`TEXT`). | Rà lại thấy phủ đủ 4 điểm bắt buộc (tuần từ thứ mấy, lịch đã hủy, đổi giờ làm dài thêm, người đã vượt hạn mức) và tự chọn phương án cho từng câu. |
| 2 | `Viết docs/specs/weekly-quota.md đủ năm phần theo đúng các câu đã chốt (4 giờ/tuần, không viết code).` | Bản spec `docs/specs/weekly-quota.md` đủ 5 phần, 7 tiêu chí nghiệm thu. | Đối chiếu từng dòng spec với bảng 8 câu chốt và tính tay 2 tiêu chí dựa trên `server/db.js` (Nam đang có `2,5 giờ` trong tuần 14/12). |

## 2. Quyết định đã chốt

| Tình huống | Bạn chọn | Lý do |
|---|---|---|
| Hạn mức tối đa mỗi tuần | `4 giờ/tuần` (240 phút) | Chọn khác lời khuyên `5 giờ` để quản lý chặt hơn và dễ thử biên trên dữ liệu mẫu `2,5 giờ` của Nam. |
| Tuần bắt đầu từ thứ mấy | Thứ Hai – Chủ Nhật | Phù hợp lịch làm việc thực tế ở Việt Nam. |
| Lịch đã hủy | Không tính vào hạn mức | Khớp quy ước `AGENTS.md`: lịch đã hủy không giữ chỗ. |
| Đổi lịch làm dài thêm | Loại trừ lịch cũ trước khi cộng lịch mới | Tránh tính trùng giờ khi đổi lịch. |
| Người vượt hạn mức từ trước | Giữ nguyên lịch cũ, chặn đặt mới/đổi vượt trần, luôn cho hủy | Bảo toàn dữ liệu cũ mà vẫn thi hành được quy tắc mới. |
| Ngoại lệ theo phòng/vai trò | Chưa biết, cần hỏi chị Linh | Chưa có phân quyền trong DB, tạm áp dụng chung 4 giờ/tuần. |

## 3. Một chỗ agent làm lệch, làm thiếu hoặc tự đoán

- Lệch gì: Agent khuyến nghị `5 giờ/tuần` và áp dụng chung cho mọi vai trò mà không tách rõ điểm cần hỏi thêm chị Linh về quyền quản lý.
- Phát hiện bằng cách nào: Tự rà soát theo dữ liệu mẫu (`server/db.js`) và cấu trúc nhóm thực tế của chị Linh.
- Đã xử lý và kiểm lại ra sao: Chốt lại `4 giờ/tuần (240 phút)` trong `weekly-quota.md` và ghi rõ câu 8 ở trạng thái "Chưa biết, cần hỏi chị Linh" trong cả `answers.md` lẫn mục Phạm vi của spec.
