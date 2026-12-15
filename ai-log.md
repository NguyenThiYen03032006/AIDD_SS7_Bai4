# Nhật ký giao việc

## 1. Lời giao đã dùng

| Lần | Lời giao (chép nguyên văn) | Agent trả về gì | Bạn kiểm thế nào |
|---|---|---|---|
| 1 | "1. Mục tiêu ... hoàn thành yêu cầu đề bài" (dán nguyên đề bài Ex04) | Agent lập bảng 11 chỗ hở giữa `ex04/docs/specs/booking-window.md` và `ex04/docs/team-answers.md`, tự chốt các chỗ chưa có câu trả lời và sửa lại `ex04/docs/specs/booking-window.md` (không viết code). | Mở `ex04/docs/specs/booking-window.md` đọc đối chiếu từng dòng với 6 gạch đầu dòng trong `ex04/docs/team-answers.md` để xác nhận không còn chỗ bỏ ngỏ, tự thêm hay đổi điều đã chốt. |
| 2 | `@starter-booking-app @templates hình như là 2 cái này` | Agent đọc `templates/ai-log.md`, `starter-booking-app/AGENTS.md`, `src/MyBookings.jsx`, `src/BookingForm.jsx`, `server/index.js`; bổ sung vào `booking-window.md` quy tắc hiển thị ngày tiếng Việt (`Thứ ..., dd/mm`) và làm rõ trường hợp biên *Đổi giờ* (`reschedule`), đồng thời tạo `ex04/ai-log.md` theo đúng mẫu. | Đọc lại toàn bộ `ex04/docs/specs/booking-window.md` (41 dòng) và `ex04/ai-log.md`; kiểm tra phần code trong `starter-booking-app` không bị chỉnh sửa (đúng yêu cầu "Không viết code"). |

## 2. Quyết định đã chốt

| Tình huống | Bạn chọn | Lý do |
|---|---|---|
| Spec gốc tự thêm `Không làm: hạn mức theo người; duyệt ngoại lệ` và chi tiết `cả quý` ở mục Vấn đề. | Loại bỏ khỏi spec; mục **Không làm** chỉ giữ đúng **Không làm màn quản trị**. | `ex04/docs/team-answers.md` không hề đề cập đến hạn mức theo người, duyệt ngoại lệ hay mốc "cả quý". Quy tắc nghiệp vụ yêu cầu spec không được tự thêm điều chưa chốt. |
| Spec gốc tự thêm `Đổi giờ một lịch không cần kiểm giới hạn vì ngày không đổi` (chưa có câu trả lời trong `team-answers.md`, nhưng `starter-booking-app` đã có chức năng *Đổi giờ* `PATCH /api/bookings/:id/reschedule`). | Chốt rõ 2 trường hợp: **từ chối ở máy chủ** nếu lịch thuộc **ngày đã qua**; **cho phép đổi giờ** (không đổi ngày) đối với lịch từ **hôm nay trở đi**, bao gồm cả lịch đã đặt từ trước xa hơn 14 ngày. | Nếu bỏ kiểm tra hoàn toàn sẽ tạo lỗ hổng cho phép đổi giờ lịch ở ngày đã qua; ngược lại nếu chặn 14 ngày khi *Đổi giờ* (vốn hủy dòng cũ và tạo dòng mới cùng ngày trong `server/index.js`) sẽ làm hỏng quy tắc giữ nguyên lịch đã đặt từ trước > 14 ngày. |
| Cách hiển thị ngày trong lời báo `"ghi rõ ngày xa nhất còn đặt được"`. | Dùng định dạng tiếng Việt `Thứ ..., dd/mm` (ví dụ `Thứ Hai, 14/12`) theo quy ước chung của dự án. | Đối chiếu `starter-booking-app/AGENTS.md` quy định chữ và lời báo lỗi dùng tiếng Việt, ngày hiển thị cho người dùng dạng `Thứ Hai, 14/12`, còn API/CSDL giữ `YYYY-MM-DD`. |

## 3. Một chỗ agent làm lệch, làm thiếu hoặc tự đoán

- Lệch gì:
  1. **Agent viết spec ban đầu (`booking-window.md`)** mắc nhiều lỗi dù văn phong trôi chảy: đổi **14 ngày** thành **một tháng tới**; tự thêm **hạn mức theo người**, **duyệt ngoại lệ**, **đổi giờ không cần kiểm giới hạn**; nói hai đường ở **lịch đã đặt trước** (*"bị hủy hoặc giữ nguyên"*) và **ngày cuối cùng** (*"có thể được tính hoặc không"*); bỏ ngỏ **màn quản trị** (*"Nếu muốn, thêm màn quản trị..."* trái với *"Không làm màn quản trị"*); chỉ kiểm trên **màn Đặt phòng / web** thay vì **máy chủ phải từ chối**; tiêu chí nghiệm thu ghi mơ hồ (*"xử lý hợp lý"*) và thiếu yêu cầu lời báo ghi rõ ngày xa nhất còn đặt được.
  2. **Ở lượt sửa đầu tiên của agent duyệt**: khi chưa xem `starter-booking-app`, agent đã xóa hẳn ý *Đổi giờ một lịch* để tránh tự thêm; sau khi đối chiếu `src/MyBookings.jsx` và `server/index.js` thấy app đã có sẵn tính năng *Đổi giờ* (`reschedule`), nếu xóa trắng sẽ gây mơ hồ khi triển khai quy tắc 14 ngày lên endpoint `reschedule`.
- Phát hiện bằng cách nào:
  - Đọc đối chiếu từng câu của `ex04/docs/specs/booking-window.md` với 6 gạch đầu dòng trong `ex04/docs/team-answers.md`.
  - Đọc thêm `starter-booking-app/AGENTS.md`, `src/MyBookings.jsx` và `server/index.js` để kiểm tra hành vi thực tế của luồng đặt phòng và đổi giờ.
- Đã xử lý và kiểm lại ra sao:
  - Sửa lại toàn bộ `ex04/docs/specs/booking-window.md` khớp 100% với `team-answers.md`, loại bỏ các câu bỏ ngỏ/hai đường/tự thêm, đồng thời chốt rõ trường hợp biên *Đổi giờ* (từ chối ngày đã qua ở máy chủ, cho phép đổi giờ từ hôm nay trở đi kể cả lịch cũ > 14 ngày) và định dạng ngày tiếng Việt theo `AGENTS.md`.
  - Đọc lại toàn bộ `ex04/docs/specs/booking-window.md` sau khi sửa và xác nhận không có file code nào bị thay đổi.
