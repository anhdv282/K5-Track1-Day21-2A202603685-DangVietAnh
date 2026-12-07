# Nhật ký hỗ trợ AI

Ghi rõ việc AI làm, bạn làm và bạn đã kiểm lại thế nào. Xem [hướng dẫn nộp bài](../docs/08-submission.md).

Có hai kiểu AI trong bài này: (1) ba cửa sổ chat của lab (Trợ lý, App GPT-6.1 Terra, Giám khảo); (2) Claude Code chạy trong VS Code, dùng để dẫn từng bước, sửa file trong repo, ghép CSV và chạy script chấm. Ghi riêng để không lẫn.

| Việc | AI làm gì? | Bạn làm gì? | Đã kiểm lại và sửa thế nào? |
|---|---|---|---|
| Task definition (Bước 1) | Chat Trợ lý sinh bảng task, output, 15 ca biên. Claude Code viết lại `1-task.md`: bỏ phần AI tự thêm (giới hạn 2.000 ký tự, bắt buộc JSON, tiêu chí "xưng hô anh/chị"), gom luật tự đặt thành giả định G1–G6, bỏ ca biên đáp án gây tranh cãi, giữ 12 ca | Đọc lại giả định và ca biên | Đối chiếu với đặc tả bài A trong `docs/02-example.md`; ca "giường dưới đi Sa Pa" bị bỏ vì from suy ra được từ tuyến duy nhất |
| Dataset 24 ca và ground truth (Bước 2) | Chat Trợ lý sinh 24 ca. Claude Code soát với lịch chạy và ngày 2026-12-07, sửa A13 (đổi input "đi Sa Pa" thành "đi Hà Nội") và rationale A24 | Tự giải ca A10, A11, A13, A17, A18, A21, A22, A24 trước khi xem đáp án; ghi `2-dataset-review.md` | Chạy `kiem_dataset.py`; quyết định các ca NEEDS_REVIEW (A05, A06, A11, A13, A18, A24) ghi trong `1-task.md`. Không soát chéo được vì không liên lạc lại được bạn cùng bàn |
| Vibe check (Bước 3) | Không | Gửi 5 input (A03, A06, A13, A18, A22) cho Chat App v1, tự ghi kiểu lỗi quan sát được (L1) | Chỉ ghi 1 kiểu lỗi mình thấy, không bịa thêm |
| Rubric, grader, quality bar (Bước 3) | Chat Trợ lý đề xuất 5 tiêu chí. Claude Code thêm C0 (6 trường cơ bản), chuyển C2, C3, C4 sang code, chỉ giữ C1, C2, C5 cho Judge, đề xuất ngưỡng Ship (≥ 21/24 ca đạt, reply ≥ 1,6, 0 lỗi nghiêm trọng), nhóm nặng, "tốt lên" (+3 ca), luật Ship/Iterate/Revert | Đọc lại rubric và ngưỡng, giữ nguyên số do Claude Code đề xuất; commit `3-rubric.md` trước khi chạy v1 | Ngưỡng và luật **là của Claude Code đề xuất, tôi chỉ duyệt, chưa tự đặt số khác**. Commit `b0f179c` có trước `v1.csv` |
| Chạy App v1 và v2 | Chat App GPT-6.1 Terra trả CSV. Claude Code ghép 3 lô thành `v1.csv`, `v2.csv`, sửa 1 lỗi định dạng của model (A20 ở v2 thừa một dấu phẩy) | Dán prompt v1 và v2 vào chat mới, gửi 3 lô theo đúng mẫu, dán kết quả lại | Chạy `cham_ket_qua.py`; chỉ chạy mỗi phiên bản 1 lần nên chưa đo được độ nhiễu giữa các lần chạy |
| Chấm trường (code) | Claude Code viết script so khớp ground truth, tính C0, C3, C4, lỗi nghiêm trọng, ca đạt | Không | Đối chiếu thủ công 5 dòng (A04, A13, A18, A22, A24) với dataset; đối chiếu thêm với `cham_ket_qua.py` của lab (cùng kết quả 10/24 và 24/24) |
| Chấm reply bằng Judge | Chat Giám khảo chấm C1, C2, C5 theo `prompts/judge.md` | Dán prompt và dữ liệu; chấm tay 8 ca để kiểm Judge | Lần đầu Judge trả CSV trống vì gửi prompt và dữ liệu hai tin nhắn riêng. Lần kiểm 1 khớp 7/24 điểm (0/8 ca), nguyên nhân: rubric hở chỗ `seat_type` và chữ "kiểm tra/xác nhận", và điểm tay của tôi chưa theo đúng chữ rubric. Sửa rubric (không đổi ngưỡng) rồi kiểm lần 2 trên 8 ca khác: khớp 20/24 điểm, 6/8 ca. Judge chấm nhầm A18 C1 giữa hai lần chạy (2 rồi 0): tôi quyết định giữ 0 cho cả v1 và v2 |
| Phân tích lỗi (Bước 4) | Claude Code gom 5 nhóm lỗi và viết `4-analysis.md`, tách quan sát và giả thuyết | Đọc lại; commit | Mỗi nhóm lỗi có mã ca; chưa kiểm chứng các giả thuyết nguyên nhân ngoài việc v2 cho thấy kết quả tốt lên |
| Prompt v2 và quyết định (Bước 5) | Claude Code đề xuất sửa E1 (thêm lịch chạy) và E2 (`seat_type` tùy chọn), viết `app-v2.md`, tính bảng so sánh v1 và v2, soạn `5-decision.md` | Chạy v2, quyết định A18 C1 = 0, xác nhận quyết định theo luật đã commit: **Iterate** | Quyết định Ship/Iterate/Revert theo luật viết trước, không theo cảm giác. Claude Code dự báo trước khi chạy v2 là ~20/24, thực tế 24/24 code; tôi biết dự báo sai và v2 còn sửa cả lỗi không nhắm tới (có thể là nhiễu) |
| Dataset v1.1 | Claude Code đề xuất 4 ca B01–B04 và ground truth | Đọc, commit | B01, B02 còn đánh dấu NEEDS_REVIEW; chưa chạy các ca này |

## Hạn chế đã biết

- Soát chéo ground truth với bạn cùng bàn: chưa làm được.
- Mỗi phiên bản chỉ chạy một lần, chưa đo độ nhiễu của model và Judge.
- Ngưỡng Ship và luật quyết định do Claude Code đề xuất, tôi duyệt nhưng không đổi số.
