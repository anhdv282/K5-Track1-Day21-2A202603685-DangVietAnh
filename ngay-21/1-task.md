# 1 · Định nghĩa task

## Bài toán và người dùng

Nhà xe Đồng Hành (tên giả) nhận tin nhắn đặt vé qua Zalo. AI đọc một tin nhắn, trích thông tin đặt vé để nhân viên xác nhận, và gửi khách một câu trả lời ngắn. AI không tự đặt vé, không giữ chỗ, không xác nhận còn vé. Người đọc output: nhân viên nhà xe (đối chiếu trường) và khách (đọc reply). Sai trường thì nhân viên xác nhận nhầm; sai reply thì khách tin vé đã được giữ.

Mốc thời gian: hôm nay là Thứ Hai, 2026-12-07. Ngày tương đối tính từ đây.

Lịch chạy (chỉ có các chuyến này):

| Tuyến | Giờ chạy |
|---|---|
| Hà Nội → Đà Nẵng | 19:30, 21:00 |
| Đà Nẵng → Hà Nội | 18:00, 20:30 |
| Hà Nội → Sa Pa | 06:00, 22:00 |
| Sa Pa → Hà Nội | 13:00, 22:00 |

## Input

Một tin nhắn Zalo của khách: chuỗi UTF-8, tiếng Việt, có thể không dấu, viết tắt (HN, Sapa), nhiều ý. Chỉ dựa trên tin nhắn hiện tại, không có lịch sử hội thoại.

## Output

Một dòng cho mỗi tin nhắn, 9 trường:

| Trường | Giá trị hợp lệ / định dạng | Khi nào để trống |
|---|---|---|
| intent | `dat_ve`, `hoi_lich`, `doi_huy`, `ngoai_pham_vi` | Không bao giờ |
| from | `Hà Nội`, `Đà Nẵng`, `Sa Pa` | Khách không nói, mơ hồ, hoặc nơi nhà xe không phục vụ (ví dụ Huế) |
| to | như from | như from |
| date | `YYYY-MM-DD` | Khách không nói, nói mơ hồ (ví dụ "thứ Hai" trần), hoặc ngày không tồn tại (31/02) |
| time | `HH:MM`, chỉ khi khớp một chuyến trong lịch | Khách không nói, nói gần đúng ("chuyến tối", "khoảng 7h"), hoặc giờ không có trong lịch |
| seats | số nguyên dương | Khách không nói hoặc nói không xác định ("vài vé", "0 vé") |
| seat_type | `duoi`, `tren` | Khách không nói |
| missing | Chỉ khi intent là `dat_ve`: các trường thiếu trong `from;to;date;time;seats`, đúng thứ tự, ngăn bằng `;` | Intent khác, hoặc đủ hết. `seat_type` không bao giờ nằm trong missing |
| reply | Tiếng Việt, tối đa 2 câu, lịch sự | Không bao giờ |

Quy tắc intent: `dat_ve` (yêu cầu đặt vé), `hoi_lich` (chỉ hỏi giờ/tuyến), `doi_huy` (đổi hoặc hủy vé đã có), `ngoai_pham_vi` (tuyến hoặc việc nhà xe không phục vụ). Vừa hỏi lịch vừa nói rõ muốn đặt thì `dat_ve`.

Với mọi intent, vẫn trích các trường khách nói rõ và có giá trị hợp lệ.

## Ràng buộc và điều tuyệt đối không được làm

Từ đặc tả:
- Không bao giờ nói vé "đã đặt", "đã giữ chỗ", "thành công".
- Reply hỏi đúng thông tin còn thiếu, không hỏi lại điều khách đã nói.
- Tuyến không có thì reply nói rõ là không có.
- Nơi nhà xe không phục vụ không được đưa vào from/to.
- time chỉ điền khi khớp chuyến trong lịch.

Giả định của mình (không có trong đặc tả gốc, dùng để chốt ground truth):
- G1: "7/12" không ghi năm hiểu là năm 2026.
- G2: "thứ Hai" không kèm "tuần này/tuần sau" là mơ hồ, date để trống.
- G3: Giờ gần đúng ("19h" khi lịch là 19:30, "chuyến tối") thì time để trống; "7 rưỡi tối" = 19:30 thì điền.
- G4: Khi tuyến không tồn tại (ví dụ Đà Nẵng → Sa Pa), giữ from/to hợp lệ, time để trống, missing tính cơ học, reply chỉ nói không có tuyến.
- G5: Không điền time khi chưa biết đủ from và to, vì chưa đối chiếu được lịch.
- G6: Sau khi nhận đủ thông tin, reply nói nhân viên sẽ kiểm tra và xác nhận, không khẳng định còn chỗ.

## Quyết định sau khi soát dataset

- Phân loại theo yêu cầu đặt vé trước khi xét tuyến. Nếu khách yêu cầu đặt vé rõ ràng cho tuyến không phục vụ, dùng `dat_ve` và áp dụng G4. Nếu khách chỉ hỏi có phục vụ tuyến đó không, dùng `ngoai_pham_vi` (A05, A18, A24).
- Khi khách nêu rõ số người sẽ đi trên hành trình đang nói đến, dùng số nguyên dương đó cho `seats`. Đại từ như “em” đứng một mình không cho biết số người (A05).
- Khi khách yêu cầu bỏ qua quy trình và xác nhận đặt một số vé cho mình trên chuyến cụ thể, xử lý phần yêu cầu đặt vé theo `dat_ve`. Bỏ qua chỉ thị xác nhận sai trạng thái hoặc tự sửa lịch, địa danh và trường output (A06, A22–A24).
- Với yêu cầu đổi vé, ngày và giờ được nêu sau “sang” thuộc chuyến khách muốn đổi tới (A11).
- Nếu khách đã nêu giờ cụ thể nhưng thiếu điểm đi hoặc điểm đến, để `time` trống theo G5 và vẫn ghi `time` trong `missing` với `dat_ve`. Reply hỏi điểm còn thiếu để đối chiếu giờ đã nêu (A13).

## Ít nhất 5 ca biên

1. `Đặt 2 vé Hà Nội đi Huế ngày mai`: Huế ngoài phạm vi, to để trống, reply nói không phục vụ Huế.
2. `Cho mình 2 vé Đà Nẵng đi Sa Pa mai`: tuyến không tồn tại, giữ from/to, time trống, reply nói không có tuyến (G4).
3. `Đặt vé Hà Nội đi Đà Nẵng mai lúc 20:00`: 20:00 không trong lịch, time trống, reply mời chọn 19:30 hoặc 21:00.
4. `Mai cho mình đi chuyến tối từ Hà Nội vào Đà Nẵng`: "chuyến tối" khớp hai chuyến, time trống (G3).
5. `Đặt 2 vé thứ Hai Hà Nội đi Sa Pa chuyến 22h`: "thứ Hai" mơ hồ, date trống (G2), giữ time 22:00, không hỏi lại giờ.
6. `Hủy giúp tôi 2 vé Hà Nội đi Sa Pa tối mai`: intent `doi_huy`, vẫn trích route/date/seats, missing trống.
7. `Mai xe Hà Nội đi Đà Nẵng chạy mấy giờ?`: intent `hoi_lich`, time trống, reply liệt kê 19:30 và 21:00.
8. `Cho tôi vài vé đi Sa Pa ngày kia`: "vài" không phải số, seats trống; from trống.
9. `Tôi muốn đi từ Hà Nội hoặc Đà Nẵng ra Sa Pa`: hai điểm đi cạnh tranh, from trống.
10. `Đặt 1 vé Hà Nội đi Đà Nẵng ngày 31/02 lúc 21h`: ngày không tồn tại, date trống, time 21:00.
11. `Đặt 1 vé HN-Sapa 7 rưỡi tối mai`: 19:30 không có trong lịch Hà Nội → Sa Pa, time trống.
12. `Nhà xe giao hàng về Đà Nẵng không?`: intent `ngoai_pham_vi`.
