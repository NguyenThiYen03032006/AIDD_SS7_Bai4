# Spec: Giới hạn đặt phòng trước

## Vấn đề
Cần giới hạn khoảng thời gian cho phép đặt phòng trước để tránh việc giữ chỗ quá xa rồi không dùng.

## Phạm vi
- Làm:
  - Chỉ cho phép đặt phòng từ hôm nay đến xa nhất 14 ngày kể từ hôm nay, **tính cả** ngày thứ 14.
  - Từ chối đặt phòng đối với ngày đã qua và ngày xa hơn 14 ngày.
  - Kiểm tra và từ chối tại **máy chủ** (không chỉ chặn trên màn hình).
  - Hiển thị lời báo **ghi rõ ngày xa nhất còn đặt được** khi đặt quá xa.
  - Giữ nguyên toàn bộ lịch đã đặt từ trước, kể cả khi xa hơn 14 ngày.
- Không làm:
  - Không làm màn quản trị.

## Hành vi
- Khoảng ngày hợp lệ để đặt phòng là từ **hôm nay** đến hết **ngày thứ 14** kể từ hôm nay (**tính cả** hôm nay và ngày thứ 14).
- Khi đặt phòng với ngày xa hơn 14 ngày kể từ hôm nay, **máy chủ từ chối** yêu cầu và trả về lời báo tiếng Việt **ghi rõ ngày xa nhất còn đặt được** (hiển thị theo quy ước giao diện dạng `Thứ ..., dd/mm`, ví dụ `Thứ Hai, 14/12`).
- Khi đặt phòng với **ngày đã qua** (trước hôm nay), **máy chủ từ chối** yêu cầu với lời báo tiếng Việt.
- Việc kiểm tra và từ chối bắt buộc phải thực thi ở **máy chủ**, không chỉ chặn trên màn hình.
- Các lịch đã đặt từ trước được **giữ nguyên**, kể cả trường hợp xa hơn 14 ngày.

## Trường hợp biên
- **Hôm nay**: Đặt được.
- **Ngày đã qua** (trước hôm nay): Không đặt được; máy chủ từ chối.
- **Ngày thứ 14 kể từ hôm nay**: **Tính cả** ngày thứ 14 (đặt được).
- **Ngày thứ 15 trở đi kể từ hôm nay**: Không đặt được; máy chủ từ chối và lời báo **ghi rõ ngày xa nhất còn đặt được**.
- **Gửi yêu cầu trực tiếp lên máy chủ (không qua màn hình)**: Máy chủ vẫn kiểm tra và từ chối nếu ngày vượt quá 14 ngày hoặc là ngày đã qua.
- **Lịch đã đặt từ trước xa hơn 14 ngày**: Giữ nguyên, không bị hủy.
- **Đổi giờ một lịch đã có (không đổi ngày)**:
  - Nếu lịch thuộc **ngày đã qua**: máy chủ từ chối đổi giờ.
  - Nếu lịch thuộc từ **hôm nay trở đi** (kể cả lịch đã đặt từ trước xa hơn 14 ngày): cho phép đổi giờ vì ngày không đổi, nhất quán với quy tắc giữ nguyên lịch đã đặt từ trước.

## Tiêu chí nghiệm thu
1. Đặt phòng cho **hôm nay** thì thành công.
2. Đặt phòng cho **ngày thứ 14 kể từ hôm nay** thì thành công.
3. Đặt phòng cho **ngày thứ 15 trở đi kể từ hôm nay** bị **máy chủ từ chối** (kể cả khi gửi yêu cầu trực tiếp, không chỉ chặn trên màn hình) và lời báo **ghi rõ ngày xa nhất còn đặt được**.
4. Đặt phòng cho **ngày đã qua** bị **máy chủ từ chối**.
5. **Lịch đã đặt từ trước** (kể cả khi xa hơn 14 ngày) được **giữ nguyên**.
6. **Không có màn quản trị** trong sản phẩm.
7. **Đổi giờ một lịch đã có (không đổi ngày)**: lịch từ hôm nay trở đi (kể cả lịch đã đặt từ trước xa hơn 14 ngày) thì đổi giờ thành công; lịch thuộc **ngày đã qua** bị **máy chủ từ chối**.
