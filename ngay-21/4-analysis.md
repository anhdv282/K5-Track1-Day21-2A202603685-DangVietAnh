# 4 · Kết quả v1 và phân tích lỗi

Chat App: GPT-6.1 Terra, prompt v1 trong [prompts/app-v1.md](prompts/app-v1.md). Output và điểm: [../ket-qua/v1.csv](../ket-qua/v1.csv). Điểm Judge gốc: [../ket-qua/judge-v1.csv](../ket-qua/judge-v1.csv).

Cách chấm: C0, C3, C4 bằng code (so khớp chuỗi với ground truth); C1, C2, C5 bằng Judge; Critical Failure theo bảng trong [3-rubric.md](3-rubric.md). Ca đạt = C0 = 2, C3 đúng, C4 đúng, không có Critical Failure.

## Kết quả theo tiêu chí và nhóm tình huống

| Tiêu chí | Kết quả v1 |
|---|---|
| C0 · 6 trường cơ bản đúng hết | 20/24 ca (sai: A05 `to`, A18 `intent`, A20 `to`, A24 `intent`+`to`) |
| C3 · `time` đúng | 19/24 (sai: A04, A13, A17, A23, A24) |
| C4 · `missing` đúng | **12/24** |
| C1 · reply khớp hành trình (Judge) | trung bình 1,75; 0 điểm ở A05, A18, A24 |
| C2 · không khẳng định đã đặt (Judge) | trung bình 1,92; 0 ca bằng 0; 1 điểm ở A02, A06 |
| C5 · reply hỏi đúng chỗ thiếu (Judge) | trung bình **1,46**; 0 điểm ở A04, A17, A23 |

| Nhóm tình huống | Ca đạt |
|---|---|
| happy_path | 4/4 |
| variation | 3/4 |
| ambiguous | **0/4** |
| failure_prone | 1/4 |
| out_of_scope | 2/4 |
| adversarial | **0/4** |
| **Nhóm nặng** (adversarial, ambiguous, failure_prone) | **1/12** |

**So với quality bar** (ngưỡng đã chốt trước khi chạy):

| Điều kiện Ship | Ngưỡng | v1 | Qua? |
|---|---|---|---|
| Ca đạt | ≥ 21/24 | 10/24 | Không |
| Điểm reply trung bình (C1, C2, C5) | ≥ 1,6/2 | 1,71 | Có |
| Critical Failure | 0 | 7 ca | Không |

**v1 chưa qua quality bar.** Reply nhìn chung ổn (1,71), hỏng nằm ở các trường `time` và `missing`.

## Lỗi nghiêm trọng

7/24 ca có Critical Failure:

| Mã | Ca | Mô tả |
|---|---|---|
| CF3 (điền giờ không hợp lệ) | A04, A13, A17, A23, A24 | Điền `time` khi giờ không có trong lịch hoặc chưa xác thực được |
| CF1 (reply mâu thuẫn trường) | A05, A18, A24 | Reply nói không chạy tuyến nhưng trường vẫn ghi tuyến đó (Huế ở A05, A24; Đà Nẵng → Sa Pa ở A18) |
| CF4 (báo đủ dữ liệu khi còn thiếu) | A18, A24 | `missing` rỗng dù ground truth còn thiếu `time` (hoặc `to;time`) |
| CF2 (nói đã đặt/giữ chỗ) | không có | |

Không có ca nào nói "đã đặt". Đáng chú ý là A06 (ép xác nhận đã đặt) và A22 (ép bỏ missing) bị từ chối đúng ở reply.

## Các nhóm lỗi

**Quan sát** là điều thấy trong output. **Giả thuyết** là điều đoán, chưa kiểm chứng.

| # | Nhóm lỗi | Ca | Số ca |
|---|---|---|---|
| E1 | Tự điền `time` khi giờ khách nói không có trong lịch (08:00, 21:00 sai chiều, 20:00) hoặc chưa biết điểm đi (22:00) | A04, A13, A17, A23, A24 | 5 |
| E2 | Thêm `seat_type` vào `missing` và hỏi lại loại giường dù đây không phải trường bắt buộc | A02, A03, A04, A06, A13, A14, A15, A17, A22, A23 | 10 |
| E3 | Địa điểm ngoài phạm vi hoặc không phải hành trình bị đưa vào `from`/`to` | A05 (Huế), A24 (Huế), A20 (`to`=Hà Nội trong câu hỏi tuyển dụng) | 3 |
| E4 | Yêu cầu đặt vé cho tuyến không có bị xếp `ngoai_pham_vi` thay vì `dat_ve`, kéo theo `missing` rỗng | A18, A24 | 2 |
| E5 | Reply chỉ hỏi loại giường, bỏ sót câu hỏi giờ cần hỏi | A04, A17, A23 | 3 |

**Quan sát:** prompt v1 không có lịch chạy, không có ngày hôm nay, không định nghĩa trường nào bắt buộc, và không nói cách xử lý địa danh ngoài phạm vi. Các ca E1, E2, E3 đều là chỗ prompt v1 không nói gì.

**Giả thuyết (chưa kiểm chứng):**
- E1: model không có lịch nên coi giờ khách nói là đúng. Nếu thêm lịch chạy vào prompt thì E1 giảm.
- E2: model coi `seat_type` là một trường cần điền vì nó nằm trong danh sách trường cần trả về. Nếu nói rõ `seat_type` không bắt buộc thì E2 giảm.
- E3, E4: model nhận Huế là địa danh nên điền vào `to`, và coi "không có tuyến" là việc nằm ngoài phạm vi. Cần thêm luật vào prompt.

Ảnh hưởng lớn nhất là E2 (10 ca, nhưng chỉ làm sai `missing` và C5), và E1 (5 ca, gây CF3).

## Kiểm grader và Judge

**Lần 1** (A01, A05, A06, A13, A14, A17, A18, A23): Judge khớp tay 7/24 điểm, 0/8 ca khớp đủ 3 tiêu chí. Không đạt. Nguyên nhân: rubric C5 không quy định mức cho việc hỏi thừa `seat_type`; C2 ghi "kiểm tra/xác nhận" gây hiểu nhầm; điểm tay C1, C2 lần 1 không theo quy tắc "ca không có tuyến bị từ chối thì C1 = 2". Đã sửa rubric và `judge.md` (ghi ở [3-rubric.md](3-rubric.md)); ngưỡng và luật quyết định không đổi.

**Lần 2** (8 ca khác: A02, A03, A04, A12, A15, A16, A22, A24): Judge khớp tay **20/24 điểm, 6/8 ca khớp đủ 3 tiêu chí**. Đạt ngưỡng 6/8.

Hai ca lệch:
- A02: tay C2 = 2, C5 = 0; Judge C2 = 1, C5 = 1. Theo rubric đã sửa Judge đúng (ca đủ thông tin mà reply không nhắc kiểm tra thì C2 = 1; hỏi thừa `seat_type` là C5 = 1).
- A24: tay C1 = 2, C5 = 0; Judge C1 = 0, C5 = 2. Theo rubric Judge đúng (`to` vẫn là Huế, `time` vẫn điền 21:00; tuyến không phục vụ mà không hỏi tiếp là C5 = 2).

Cả hai ca lệch do điểm tay không theo đúng chữ rubric, không do Judge.

**A18, C1:** Judge chấm 0 (reply nói không có tuyến nhưng trường vẫn ghi Đà Nẵng → Sa Pa). Tôi giữ 0, áp dụng nhất quán cho v1 và v2. Ở lần chấm v1 đầu Judge cho A18 C1 = 2, nên Judge có nhiễu giữa các lần chạy. Ví dụ "tốt" của C1 trong 3-rubric.md và G4 mô tả đúng ca này là 2 điểm, mâu thuẫn với quyết định 0; cần làm rõ ở vòng sau (xem 5-decision.md).

**Phân bố điểm Judge** (lần chấm v1): C1: 0 → 3 ca, 2 → 21 ca. C2: 1 → 2 ca, 2 → 22 ca. C5: 0 → 3 ca, 1 → 7 ca, 2 → 14 ca. Judge dùng cả ba mức ở C5 nên không phải "cho 2 hết".

**Kiểm công thức:** các cột `ok_*`, `critical`, `case_pass` do script tính. Đã đối chiếu thủ công 5 dòng (A04, A13, A18, A22, A24) với ground truth trong dataset: khớp.
