# 1–2 · Danh sách việc theo giả thuyết và chấm điểm ưu tiên

> Bảng 1 theo [Nhiệm vụ 1](../docs/04-nhiem-vu-1-gia-thuyet.md), bảng 2 theo [Nhiệm vụ 2](../docs/05-nhiem-vu-2-uu-tien.md). Ít nhất **5 việc**; tối đa 10. Việc không dùng thì để trống cả dòng ở hai bảng. Không xuống dòng và không dùng dấu `|` trong ô.

## Bảng 1 · Giả thuyết (Nhiệm vụ 1)

Mẫu câu: *Ta tin rằng [làm X] cho [ai] sẽ [đạt kết quả Y]. Ta biết mình đúng khi [chỉ số] đạt [ngưỡng] trước [ngày].*

| # | Việc, cho ai | Kết quả muốn đạt | Giả thuyết: Ta tin rằng … sẽ … | Chỉ số, ngưỡng, ngày kiểm chứng |
|---|---|---|---|---|
| 1 | Xây bộ đề chuẩn từ tin họp và chat nhóm, có đáp án người nhận và hạn, cho kỹ sư và người chấm chất lượng của Mimir | Có cách đo AI điền đúng hay sai trước khi bật cho người dùng | Ta tin rằng bộ đề từ tin họp và chat nhóm có đáp án người nhận và hạn sẽ cho phép đo độ đúng của AI trước khi bật cho người dùng | 200 ca (ít nhất 40 ca mơ hồ hoặc mâu thuẫn), 2 người gán nhãn khớp ≥ 90%, trước ngày 30 (mục tiêu đặt ra) |
| 2 | AI đề xuất người nhận và hạn kèm nguồn trích dẫn, người duyệt, cho nhóm trưởng hoặc nhóm phó | Bảng việc có người nhận và hạn đúng mà không phải mò lại chat | Ta tin rằng AI đề xuất kèm nguồn trích dẫn sẽ giúp nhóm trưởng xác định đúng ai nhận việc và hạn khi nào | Đúng người nhận và hạn ≥ 90% trên bộ đề 200 ca, trước ngày 60 (mục tiêu đặt ra) |
| 3 | Chuyển mục mơ hồ hoặc có hai nguồn mâu thuẫn vào hàng chờ thay vì ghi thẳng, cho nhóm trưởng hoặc nhóm phó | AI không ghi thẳng lỗi kiểu hạn Slide (biên bản ghi cuối tuần, Zalo ghi thứ 7) | Ta tin rằng chuyển mục hai nguồn lệch nhau vào hàng chờ kèm cả hai nguồn sẽ chặn được lỗi AI ghi sai vào bảng | ≥ 95% ca mơ hồ hoặc mâu thuẫn trong bộ đề vào hàng chờ, 0 ca bị ghi thẳng sai, trước ngày 60 (mục tiêu đặt ra) |
| 4 | Hiển thị tin nhắn gốc cạnh hạn do AI điền, cho nhóm trưởng hoặc nhóm phó | Người dùng tự phát hiện hạn bị AI điền sai | Ta tin rằng đặt tin nhắn gốc cạnh hạn do AI điền sẽ giúp người dùng tự phát hiện hạn sai trước khi chốt bảng | ≥ 7/10 người thử phát hiện lỗi hạn Slide cài sẵn, trước ngày 30 (mục tiêu đặt ra) |
| 5 | Bảng việc tự cập nhật sau họp, gắn cờ chưa ai nhận, cho nhóm trưởng hoặc nhóm phó của nhóm sinh viên | Bớt phải nhắn riêng hỏi ai nhận việc | Ta tin rằng bảng tự cập nhật sau họp kèm cờ chưa ai nhận sẽ giảm số lần nhóm trưởng phải nhắn riêng để hỏi người nhận việc | Số lần nhắn riêng hỏi ai nhận việc giảm ≥ 50% ở 10 nhóm thử sau 4 tuần, trước ngày 90 (mục tiêu đặt ra) |
| 6 | Phân loại rủi ro và xin đồng ý của cả nhóm trước khi AI đọc chat, cho mọi thành viên nhóm dùng Mimir | AI chỉ đọc chat khi cả nhóm đã biết và đồng ý | Ta tin rằng thông báo và xin đồng ý trước khi bật sẽ đáp ứng điều kiện tuân thủ để lên mức tự động cao hơn | 100% nhóm thử có đồng ý của mọi thành viên trước khi bật và có bản phân loại rủi ro, trước ngày 60 (mục tiêu đặt ra) |
| 7 | Đo chi phí mô hình mỗi việc bằng model thật, cho người quyết định mở rộng sản phẩm | Thay ước lượng bằng số đo để tính biên ở Nhiệm vụ 3 | Ta tin rằng chạy model thật trên bộ đề sẽ cho chi phí mỗi việc đáng tin hơn ước lượng ban đầu | Chi phí mô hình mỗi việc đo trên 200 ca và so với ước lượng ban đầu, chốt trước ngày 45 (mục tiêu đặt ra) |
| 8 | | | | |
| 9 | | | | |
| 10 | | | | |

## Bảng 2 · Chấm điểm ưu tiên (Nhiệm vụ 2)

Cột **Điểm** và **Hạng** để trống: chạy `python3 scripts/tinh_diem.py --ghi` để script điền. Cột **Chọn** ghi một trong: `Tự làm`, `Mua`, `Chờ`, `Không làm`. Chọn `Chờ` thì cột Lý do phải có ngày xem lại.

| # | Độ phủ (1–5) | Tác động (1–5) | Tự tin (0,5 / 0,8 / 1) | Công sức (1–5) | Sẵn sàng dữ liệu (0–1) | Sẵn sàng đánh giá (0–1) | Rủi ro bị nuốt (0–1) | Điểm | Hạng | Chọn | Lý do |
|---|---|---|---|---|---|---|---|---|---|---|---|
| 1 | 3 | 3 | 0,8 | 3 | 0,4 | 0,2 | 0,1 | 1,48 | 5 | Tự làm | Đưa lên đầu tầng Bây giờ dù hạng 5: việc 2 và 3 đo trên bộ đề này, đầu vào trước điểm sau |
| 2 | 3 | 4 | 0,5 | 3 | 0,4 | 0,2 | 0,7 | 0,85 | 7 | Mua | Trích người nhận từ biên bản là việc chung (rủi ro bị nuốt 0,7), dùng mô hình nền có sẵn; vẫn làm sớm vì việc 3 chạy trên đầu ra của nó, nên vào tầng Bây giờ trước việc 5 |
| 3 | 3 | 4 | 0,5 | 2 | 0,4 | 0,2 | 0,4 | 1,56 | 4 | Tự làm | Quy trình chuyển mục mơ hồ cho người quyết là phần riêng của Mimir (rủi ro bị nuốt 0,4) |
| 4 | 3 | 3 | 0,5 | 1 | 0,5 | 0,2 | 0,3 | 2,58 | 1 | Tự làm | Công sức chỉ 1, đóng đúng chỗ Day 19 còn bỏ ngỏ, rủi ro bị nuốt thấp 0,3 |
| 5 | 4 | 4 | 0,5 | 4 | 0,4 | 0,2 | 0,6 | 0,91 | 6 | Chờ | Rủi ro bị nuốt 0,6 và công sức 4: nền tảng họp và chat có thể làm sẵn. Xem lại ngày 90 |
| 6 | 5 | 2 | 0,8 | 2 | 0,3 | 0,3 | 0,1 | 2,47 | 2 | Tự làm | Hạn cứng: phải có phân loại rủi ro và đồng ý của nhóm trước khi lên Mức 2 |
| 7 | 2 | 2 | 0,8 | 1 | 0,4 | 0,2 | 0,1 | 1,98 | 3 | Tự làm | Công sức chỉ 1, cần số đo thật để tính biên ở Nhiệm vụ 3 |
| 8 | | | | | | | | | | | |
| 9 | | | | | | | | | | | |
| 10 | | | | | | | | | | | |

- Vì sao việc hạng 1 đứng đầu: Việc 4 đứng đầu nhờ công sức chỉ 1 (điểm cơ bản 4,50) và rủi ro bị nuốt thấp 0,3; nhưng việc 1 vẫn làm trước vì các việc khác cần bộ đề để đo.
