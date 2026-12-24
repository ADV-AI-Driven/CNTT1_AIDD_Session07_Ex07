# Spec: Hạn mức giờ đặt phòng mỗi tuần

## Vấn đề
Một số người giữ phòng họp quá nhiều giờ trong cùng một tuần, khiến người khác khó tìm khung giờ trống.

## Phạm vi
- **Làm:** giới hạn mỗi người tối đa **4 giờ (240 phút)** đặt phòng mỗi tuần lịch (tính lẻ đến từng phút); chặn ở cả máy chủ và hiển thị rõ ràng bằng tiếng Việt trên giao diện khi vượt hạn mức.
- **Không làm:** không làm cơ chế đăng nhập/phân quyền theo vai trò, không tự động hủy lịch cũ đã vượt hạn mức, chưa áp dụng hạn mức riêng theo phòng hoặc vai trò (chờ chị Linh xác nhận thêm).

## Hành vi
- **Định nghĩa tuần:** một tuần tính cố định từ **Thứ Hai (00:00)** đến hết **Chủ Nhật (23:59)** theo trường `date` (`YYYY-MM-DD`) của lịch đặt.
- **Định nghĩa người đặt:** so khớp `owner` sau khi cắt khoảng trắng thừa hai đầu và không phân biệt hoa/thường (ví dụ `"nam"` và `"Nam"` cùng tính chung một hạn mức).
- **Cách tính giờ đã dùng trong tuần:** cộng tổng số phút `(end_time - start_time)` của các lịch cùng `owner`, cùng tuần lịch và **chưa bị hủy** (`cancelled_at IS NULL`). Lịch đã hủy **không** tính vào hạn mức.
- **Đặt mới (`POST /api/bookings`):** nếu `(tổng phút đã dùng + thời lượng lịch mới) > 240 phút`, máy chủ **bắt buộc từ chối** với HTTP `400`, không ghi vào SQLite và trả thông báo tiếng Việt nêu rõ: tuần (`Thứ Hai, DD/MM` – `Chủ Nhật, DD/MM`), hạn mức `4 giờ`, số giờ đã dùng và thời lượng đang muốn đặt.
- **Đổi lịch (`PATCH /api/bookings/:id/reschedule`):** loại trừ thời lượng của chính lịch cũ đang đổi ra khỏi tuần cũ trước khi kiểm tra tuần đích; nếu lịch mới làm tổng giờ tuần đích vượt quá `240 phút` thì máy chủ từ chối (HTTP `400`) và giữ nguyên lịch cũ (`cancelled_at` vẫn là `NULL`).
- **Hạn mức hiển thị trên giao diện:** trên màn Đặt phòng và Lịch của tôi, hiển thị rõ số giờ đã dùng / `4 giờ` trong tuần tương ứng để người dùng biết trước khi bấm gửi.
- **Lịch cũ vượt hạn mức:** nếu người dùng đã có tổng giờ vượt quá `4 giờ` trước khi áp dụng quy tắc, toàn bộ lịch cũ vẫn được **giữ nguyên**, nhưng mọi thao tác đặt mới hoặc đổi giờ làm tổng giờ tuần đó vẫn `> 240 phút` đều bị từ chối; thao tác **hủy lịch** vẫn luôn được phép.

## Trường hợp biên
- Tổng sau khi đặt **đúng bằng 4 giờ (240 phút)**: hợp lệ, máy chủ chấp nhận.
- Tổng sau khi đặt **4 giờ 01 phút (241 phút)** trở lên: vượt hạn mức, máy chủ từ chối (HTTP `400`).
- Đặt lịch lẻ theo phút (ví dụ `1,5 giờ = 90 phút`): tính chính xác bằng số nguyên phút, không làm tròn số giờ.
- Lịch đã hủy (`cancelled_at IS NOT NULL`): không cộng vào tổng giờ tuần; khi hủy một lịch, số giờ của lịch đó lập tức được hoàn lại để đặt lịch khác.
- Đổi lịch sang **cùng ngày, làm dài thêm**: loại trừ lịch cũ trước khi cộng lịch mới; nếu tổng mới `<= 240 phút` thì cho phép, nếu `> 240 phút` thì từ chối và giữ nguyên lịch cũ.
- Đổi lịch **sang tuần khác**: chỉ kiểm tra hạn mức ở tuần đích (tuần cũ tự giảm số giờ).
- Chênh lệch chữ hoa/thường hoặc khoảng trắng trong `owner` (ví dụ `" nam "` vs `"Nam"`): chuẩn hóa về chữ thường, gộp khoảng trắng trước khi tính tổng.
- Gọi thẳng API (bỏ qua giao diện web): máy chủ vẫn kiểm tra và từ chối HTTP `400`.
- Hai tuần liền kề (ví dụ Chủ Nhật `20/12` và Thứ Hai `21/12`): thuộc **hai tuần riêng biệt**, không cộng dồn với nhau.

## Tiêu chí nghiệm thu
1. **Đúng biên (dữ liệu mẫu tuần 14/12 – 20/12):** Nam đang có `2,5 giờ` (`Họp nhóm tuần` `14/12` `09:00–10:00` = `1h`, `Demo cho khách` `15/12` `14:00–15:30` = `1,5h`). Nam đặt thêm lịch `16/12` `09:00–10:30` (`1,5h`) → tổng `4,0h (240 phút)` → máy chủ trả `201`, lịch được lưu.
2. **Vượt biên (dữ liệu mẫu tuần 14/12 – 20/12):** Nam đang có `2,5 giờ`. Nam đặt thêm lịch `16/12` `09:00–11:00` (`2,0h`) → tổng `4,5h (270 phút)` → máy chủ trả `400`, dữ liệu không đổi, lời báo ghi rõ tuần `Thứ Hai, 14/12` – `Chủ Nhật, 20/12`, đã dùng `2,5 giờ`, hạn mức `4 giờ`.
3. **Lịch đã hủy được hoàn giờ:** Sau khi Nam hủy `Demo cho khách` (`1,5h`), Nam đặt được lịch mới `2,0h` trong cùng tuần `14/12` (tổng mới `1,0 + 2,0 = 3,0h <= 4,0h`).
4. **Đổi lịch làm dài thêm vượt hạn mức:** Nam đang có `2,5h`, đổi `Họp nhóm tuần` (`1,0h`) thành `09:00–12:00` (`3,0h`) → tổng giả định `1,5 + 3,0 = 4,5h > 4,0h` → máy chủ trả `400`, lịch cũ `09:00–10:00` giữ nguyên.
5. **Đổi tuần không cộng dồn:** Nam đặt thêm lịch `21/12` (Thứ Hai tuần sau) dài `3,0h` → hợp lệ (`201`) dù tuần `14/12` đã dùng `2,5h`.
6. **Gọi thẳng API với tên khác chữ hoa/thường:** Gửi `POST /api/bookings` với `owner: " nam "` đặt thêm `2,0h` vào `16/12` → máy chủ vẫn tính chung với `Nam` (`4,5h`) và trả `400`.
7. **Người đã vượt hạn mức từ trước:** Nếu dữ liệu có sẵn một người đang giữ `5,0h` trong tuần `14/12`, toàn bộ lịch cũ vẫn hiển thị nguyên vẹn; đặt mới thêm `0,5h` bị từ chối `400`, còn hủy lịch vẫn thực hiện thành công.
