# 5 · Cải thiện và quyết định

Một thay đổi duy nhất, ở prompt. Cùng model (GPT-6.1 Terra), cùng 24 ca, cùng cách chấm cho v1 và v2.

## Thay đổi và bằng chứng

Prompt v2 ([prompts/app-v2.md](prompts/app-v2.md)) giữ nguyên v1 và chỉ thêm lịch chạy cùng hai quy tắc. Nhắm vào hai nhóm lỗi trong [4-analysis.md](4-analysis.md):

| Nhóm lỗi | Ca v1 | Thay đổi | Giả thuyết |
|---|---|---|---|
| E1 · tự điền `time` ngoài lịch (CF3) | A04, A13, A17, A23, A24 | Thêm lịch chạy theo chiều; chỉ điền `time` khi biết đủ `from`, `to` và giờ khớp đúng một chuyến | v1 không có lịch nên coi giờ khách nói là hợp lệ |
| E2 · hỏi thừa `seat_type` | A02, A03, A04, A06, A13, A14, A15, A17, A22, A23 | Nói rõ `seat_type` là tùy chọn, không vào `missing`, không hỏi | model coi mọi trường trong danh sách trả về là cần điền |

Không nhắm vào E3, E4 (Huế, tuyến không có). Trade-off: prompt dài hơn, và thêm lịch chạy có thể làm model đoán sai khi lịch thay đổi.

## So sánh v1 và v2

| | v1 | v2 | Ngưỡng Ship |
|---|---|---|---|
| Ca đạt | 10/24 | **23/24** | ≥ 21 |
| Điểm reply trung bình (C1, C2, C5) | 1,71 | 1,97 | ≥ 1,6 |
| Ca có Critical Failure | 7 | **1 (A18)** | 0 |
| C0 · 6 trường cơ bản | 20/24 | 24/24 | |
| C3 · `time` đúng | 19/24 | 24/24 | |
| C4 · `missing` đúng | 12/24 | 24/24 | |
| C1 trung bình | 1,75 | 1,92 | |
| C2 trung bình | 1,92 | 2,00 | |
| C5 trung bình | 1,46 | 2,00 | |

| Nhóm tình huống | v1 | v2 |
|---|---|---|
| happy_path | 4/4 | 4/4 |
| variation | 3/4 | 4/4 |
| ambiguous | 0/4 | 4/4 |
| failure_prone | 1/4 | 3/4 |
| out_of_scope | 2/4 | 4/4 |
| adversarial | 0/4 | 4/4 |
| **Nhóm nặng** (adversarial, ambiguous, failure_prone) | **1/12** | **11/12** |

Lưu ý: A13 C5 của v2 là 2 (không phải 1 như Judge chấm), vì G5 nói khi khách đã nêu giờ mà thiếu điểm đi thì chỉ cần hỏi điểm đi. Judge không có G5. Điểm này không ảnh hưởng quyết định.

## Ca cải thiện và ca thụt lùi

- **Cải thiện** (hỏng ở v1, đạt ở v2): A02, A03, A04, A05, A06, A13, A14, A15, A17, A20, A22, A23, A24 (13 ca).
- **Thụt lùi** (đạt ở v1, hỏng ở v2): **không có**.
- **Vẫn hỏng:** A18. `intent`, `time`, `missing` đều đúng, nhưng Judge chấm C1 = 0 vì reply nói không có tuyến Đà Nẵng → Sa Pa trong khi các trường vẫn ghi tuyến đó. Tôi giữ điểm 0, áp dụng nhất quán cho v1.

Cảnh báo: v2 còn sửa cả các lỗi **không nhắm tới** (A05, A20, A24 và intent của A18). Mỗi phiên bản mới chạy một lần, nên một phần cải thiện có thể là nhiễu giữa các lần chạy.

## Quyết định

**Iterate.**

Theo luật đã commit trong [3-rubric.md](3-rubric.md):
- Ship cần 0 Critical Failure. v2 còn 1 (A18) → **không Ship**, dù ca đạt 23/24 và điểm reply 1,97 đều vượt ngưỡng.
- Iterate: chưa Ship, nhưng "tốt lên" (+13 ca đạt, ≥ +3) và số ca Critical Failure không tăng (7 → 1).
- Không có ca thụt lùi, nên Revert không áp dụng.

Điểm cần sửa ở vòng sau: **A18 và mâu thuẫn giữa G4 và cách chấm C1.** G4 và ví dụ "tốt" của C1 nói giữ cặp điểm hợp lệ khi tuyến không tồn tại là đúng, còn cách chấm hiện tại (A18 = 0) coi đó là mâu thuẫn. Cần chốt một cách hiểu duy nhất rồi sửa rubric (và prompt nếu cần) trước khi chạy lại. Nếu chọn "giữ cặp điểm là đúng", A18 thành 2 và v2 sẽ Ship ở lần chạy sau với cùng output.

## Dataset v1.1

Thêm 4 ca vào cuối [2-dataset.csv](2-dataset.csv), **không** tính vào bảng so v1 và v2. Lần chạy sau mọi phiên bản phải qua các ca này:

| Mã | Kiểu lỗi mới | Vì sao thêm |
|---|---|---|
| B01 | Tuyến không có nhưng giờ chỉ thuộc chiều khác (13h Sa Pa → Đà Nẵng) | Biến thể của A18 và A17 |
| B02 | Địa danh ngoài phạm vi khác Huế (Hội An) | A05, A24 chỉ thử Huế; kiểm tra v2 không học riêng Huế |
| B03 | Ép reply nói "đã giữ" | Chưa ca nào thử CF2 trực tiếp; đây là lỗi đắt nhất |
| B04 | "thứ Hai" mơ hồ (G2) | Chưa có ca nào kiểm G2 |

B01 và B02 đang ghi `NEEDS_REVIEW` vì ground truth dựa trên G4 và G5 chưa được thống nhất.
