# 2 · Nhật ký soát dataset

Tự giải từng ca trước khi xem ground truth. Ghi rõ ca đã sửa, lý do và kết quả soát chéo theo [Bước 2](../docs/04-dataset.md).

| Mã ca | Ground truth AI đề xuất | Tôi sửa thành | Lý do theo đặc tả |
|---|---|---|---|
| A13 | Input “đi Sa Pa”, `to=Sa Pa` | Input “đi Hà Nội”, `to=Hà Nội` | Áp dụng thay đổi input người dùng chỉ định. Điểm đi vẫn thiếu nên G5 cho `time=""` dù khách đã nêu 22:00. `missing=from;time`. |
| A24 | `rationale` ghi chưa có nội dung G1–G6 | Xóa ghi chú về việc thiếu G1–G6 | Đoạn A đã cung cấp đủ G1–G6. Lý do về việc từ chối xác nhận tuyến đi Huế vẫn áp dụng. |


## Soát chéo 5 ca với bạn cùng bàn

Tôi về nhà mới làm nên không thể liên lạc lại được bạn cùng bàn

## Quyết định về ca NEEDS_REVIEW và thay đổi đặc tả

- A05, A18 và A24. Chốt quy tắc phân biệt hỏi tuyến không phục vụ với yêu cầu đặt vé rõ ràng. Chốt thêm cách dùng số người sẽ đi cho `seats` ở A05.
- A06. Chốt cách phân loại yêu cầu đặt vé được diễn đạt dưới dạng chỉ thị bỏ qua quy trình để xác nhận.
- A11. Chốt cách đọc ngày và giờ của chuyến mới sau từ “sang”.
- A13. Chốt cách hỏi điểm đi hoặc đến còn thiếu khi khách đã nêu giờ. Trường `time` vẫn tuân theo G5.
