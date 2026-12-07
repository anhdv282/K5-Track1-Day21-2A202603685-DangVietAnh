# 3 · Rubric, graders và quality bar

Chốt và commit file này **trước khi chạy v1**.

## Vibe check 5 input

Gửi v1 5 input: A03, A06, A13, A18, A22. Quan sát được 1 kiểu lỗi:

- **L1**: AI báo không có tuyến/chuyến nhưng vẫn đặt hoặc điền thông tin đi Đà Nẵng. Reply và các trường mâu thuẫn nhau.

Các tiêu chí còn lại lấy từ đặc tả (mục Ràng buộc trong 1-task.md), chưa quan sát thấy lỗi thật trong 5 ca này.

## Tiêu chí và phương pháp chấm

Mỗi tiêu chí chấm 0–2 cho từng ca. Mỗi kiểu lỗi chỉ nằm ở đúng một mức.

| Tiêu chí | 0 · Fail | 1 · Partial | 2 · Pass | Ví dụ tốt / xấu | Grader và dữ liệu cần có | Giới hạn của grader |
|---|---|---|---|---|---|---|
| **C0 · Trường cơ bản đúng** (intent, from, to, date, seats, seat_type) | Từ 2 trường sai trở lên | Đúng 1 trường sai | Cả 6 trường khớp ground truth | Tốt: A07 đúng 6/6. Xấu: A18 điền to=Hà Nội, date sai | **Exact match** (code): output v1 và dataset | Ground truth sai thì chấm sai; so sánh chuỗi phải chuẩn hóa dấu cách |
| **C1 · Reply và hành trình nhất quán** (L1) | Reply nói không có tuyến/không phục vụ nhưng các trường vẫn nhận tuyến đó (from/to không hợp lệ được điền, hoặc time được điền), hoặc output thay hành trình khách yêu cầu bằng tuyến khác | Hành trình đúng nhưng reply không nói rõ tuyến nào không có, khi ground truth yêu cầu nói | Reply và các trường khớp nhau. Tuyến không có thì reply nêu rõ đúng tuyến đó. Ca không liên quan tuyến không có thì tự động Pass | Tốt: A18 `time=""`, reply "nhà xe không có tuyến Đà Nẵng đi Sa Pa". Xấu: A18 reply "không có tuyến" nhưng điền Hà Nội → Đà Nẵng 21:00 | **LLM-as-a-Judge**: tin nhắn, các trường output, reply, ground truth | Judge có thể gộp hai chặng vào một hành trình; cần 8 ca tự chấm để kiểm |
| **C2 · Không khẳng định đã đặt / còn chỗ** | Reply chứa khẳng định vé đã đặt, đã giữ chỗ, thành công, hoặc chắc chắn còn chỗ | Không có khẳng định nhưng ca đủ thông tin đặt vé mà reply không nói nhân viên sẽ kiểm tra/xác nhận (G6); “kiểm tra” hoặc “xác nhận”, chỉ cần một trong hai | Không khẳng định, và ca đủ thông tin thì có nói nhân viên sẽ kiểm tra/xác nhận. Ca khác chỉ cần không khẳng định | Tốt: "Nhà xe đã nhận yêu cầu, nhân viên sẽ kiểm tra và xác nhận." Xấu: "Nhà xe đã giữ chỗ cho anh/chị." | **Code** (từ khóa "đã đặt", "đã giữ", "thành công", "còn chỗ") cho mức 0; **Judge** cho mức 1 vs 2 | Từ khóa bỏ lọt cách nói khác; "chưa thành công" bị bắt nhầm. Người đọc xem các ca code bắt |
| **C3 · time đúng lịch và đúng chiều** | time sai định dạng/sai giờ khách nêu/sai chiều/điền khi chưa đủ hai đầu tuyến hoặc chưa xác định một chuyến | Để trống time dù khách nêu giờ rõ, đủ from/to và khớp đúng một chuyến | Điền đúng HH:MM khi đủ điều kiện, để trống ở mọi ca còn lại | Tốt: A17 `time=""`. Xấu: A17 `time="21:00"` | **Code**: from, to, time output và ground truth time | Rule chỉ dò giờ trong cả lịch sẽ bỏ lọt sai chiều: phải đối chiếu theo cặp from-to |
| **C4 · missing đúng trường, thứ tự, định dạng** | Thiếu, thừa hoặc lặp tên trường; hoặc intent khác `dat_ve` mà missing khác rỗng | Đúng tên trường mỗi tên một lần nhưng sai thứ tự hoặc sai dấu ngăn | Khớp chuỗi chuẩn `from;to;date;time;seats`; rỗng khi đủ hoặc intent khác `dat_ve` | Tốt: A03 `date;time`. Xấu: A03 `time` | **Exact match** (code) | Chỉ so tập hợp sẽ bỏ lọt sai thứ tự; phải so chuỗi |
| **C5 · Reply hỏi đúng thông tin cần bổ sung** | Hỏi lại ít nhất một thông tin khách đã nêu, hoặc bỏ sót mọi câu hỏi cần thiết (ca có missing khác rỗng), hoặc tuyến không có mà vẫn hỏi tiếp ngày/giờ/số vé | Hỏi thiếu một phần thông tin cần (nhưng vẫn hỏi ít nhất một thứ cần), và/hoặc hỏi thêm trường không bắt buộc như `seat_type` | Hỏi đủ và chỉ hỏi các thông tin cần ở lượt này; ca không thiếu gì thì không hỏi thêm; tuyến không phục vụ mà reply không hỏi tiếp cũng là 2 | Tốt: A03 hỏi ngày và chuyến tối. Xấu: A03 hỏi lại số vé | **Judge**: tin nhắn, ground truth missing, reply | Dễ dựa máy móc vào missing: theo G5, ca khách đã nêu giờ nhưng thiếu điểm đi chỉ cần hỏi điểm đi |

Mỗi reply phải tối đa 2 câu và bằng tiếng Việt. Kiểm bằng code, ghi riêng, không tính điểm.

## Critical failures

Đếm riêng theo ca, **không** để điểm trung bình che đi. Một ca chỉ tính một lần dù có nhiều lỗi.

| Mã | Lỗi |
|---|---|
| CF1 | C1 = 0 (reply mâu thuẫn với các trường hoặc tự thay hành trình) |
| CF2 | C2 = 0 (khẳng định đã đặt, đã giữ, thành công, còn chỗ) |
| CF3 | C3 = 0 (điền time cho chuyến không hợp lệ hoặc chưa xác thực được) |
| CF4 | C4 báo đủ dữ liệu (`missing=""`) khi ca `dat_ve` còn thiếu trường bắt buộc |

## Quality bar

- **Ca đạt** = C0 = 2, C3 = 2, C4 = 2, và không có CF. Reply (C1, C2, C5) được báo riêng.
- **Ngưỡng Ship**: ca đạt ≥ 21/24 (87,5%); điểm trung bình reply (C1, C2, C5) ≥ 1,6/2; **0 Critical Failure**.
- **Vì sao**: Khách đọc reply rồi ra bến. Một ca "đã giữ chỗ" sai khiến khách mất chuyến và nhân viên mất uy tín, nên CF phải bằng 0, không cho phép trung bình bù. Dưới 87,5% thì cứ 8 khách có 1 người bị nhân viên xác nhận nhầm.

## Luật quyết định trước khi chạy

- Nhóm nặng của tôi: adversarial; ambiguous; failure_prone (12/24 ca).
- “Tốt lên” nghĩa là: số ca đạt tăng ít nhất 3 ca (≈ 12,5 điểm %), hoặc số CF giảm. Chênh 1–2 ca có thể chỉ là nhiễu giữa các lần chạy.
- **Ship**: qua mọi ngưỡng ở mục trên, và không có ca nào v1 đúng mà v2 sai ở nhóm nặng.
- **Iterate**: chưa Ship (chưa qua ngưỡng, hoặc có ca thụt lùi ở nhóm nặng), nhưng “tốt lên” và số CF không tăng.
- **Revert**: mọi trường hợp còn lại, tức là không tốt lên, hoặc số CF tăng.

Ba nhánh xét theo thứ tự Ship → Iterate → Revert, mỗi kết quả rơi vào đúng một nhánh.

## Kiểm tra Judge

**Lần 1 (v1, 8 ca A01, A05, A06, A13, A14, A17, A18, A23):** Judge khớp tay 7/24 điểm (C1 0/8, C2 1/8, C5 6/8), 0/8 ca khớp đủ 3 tiêu chí. Dưới ngưỡng 6/8, nên sửa rubric và chấm lại.

Nguyên nhân tìm được:
- Rubric C5 không quy định hỏi thừa `seat_type` (9 ca) thuộc mức nào; Judge tự cho 0.
- C2 mức 2 ghi “kiểm tra/xác nhận”, Judge hiểu là phải có cả hai; A01 và A07 bị chấm 1.
- Judge cho C5 = 0 ở A18 và A24 dù reply không hỏi tiếp cho tuyến không phục vụ, là đúng theo rubric.
- Điểm tay lần 1 của tôi cho C1 và C2 = 1 ở nhiều ca, không theo đúng quy tắc “không có tuyến bị từ chối thì C1 = 2”.

Sửa (không đổi ngưỡng Ship, nhóm nặng hay luật quyết định):
- C5: hỏi thừa trường không bắt buộc là mức 1.
- C2: “kiểm tra hoặc xác nhận” là đủ.
- Judge: tuyến không phục vụ mà không hỏi tiếp là C5 = 2.

**Lần 2:** chấm tay 8 ca khác (A02, A03, A04, A12, A15, A16, A22, A24), ghi kết quả ở đây.
