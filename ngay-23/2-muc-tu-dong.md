# 3 · Các mức tự động và cổng đánh giá

> Điền theo [Nhiệm vụ 3](../docs/06-nhiem-vu-3-muc-tu-dong.md). Mức được định nghĩa theo **người làm gì**, không theo độ "thông minh" của AI. Cổng đánh giá đủ 4 phần: **chỉ số, ngưỡng, cỡ mẫu, người xác nhận**.

## A · Bốn mức tự động của sản phẩm

Cột "% việc có người duyệt" ghi số phần trăm, ví dụ `25%`. Mức 0 là điểm xuất phát nên không cần cổng.

| Mức | AI làm gì | Người làm gì | Cổng để lên mức này | Điều kiện cần: dữ liệu, hạ tầng, tuân thủ, con người | % việc có người duyệt | Ai duyệt |
|---|---|---|---|---|---|---|
| Mức 0 · Gợi ý | Tìm và hiển thị đoạn biên bản, chat liên quan đến đầu việc (Option A của Day 19) | Tự đọc, tự điền người nhận và hạn vào bảng, quyết mọi việc | Không cần: điểm xuất phát | Dữ liệu: biên bản và chat nhóm tải vào được. Hạ tầng: ô tìm kiếm. Tuân thủ: báo người dùng đang tương tác với AI. Con người: nhóm trưởng hoặc nhóm phó | 100% | Nhóm trưởng hoặc nhóm phó của nhóm dùng |
| Mức 1 · Hỗ trợ có duyệt | Đề xuất người nhận, hạn và trạng thái kèm nguồn trích dẫn; chỉ ghi vào bảng sau khi người dùng duyệt (Option B) | Chấp nhận, sửa hoặc bỏ từng đề xuất; mục có cờ phải mở nguồn | Đúng người nhận và hạn ≥ 90% trên 200 ca của bộ đề, và ≥ 95% ca mâu thuẫn hoặc mơ hồ có gắn cờ. Người xác nhận: trưởng nhóm sản phẩm, ghi ngày và bộ đề đã dùng (mục tiêu đặt ra) | Dữ liệu: bộ đề 200 ca (việc 1). Hạ tầng: nhật ký từng lượt, nguồn trích dẫn. Tuân thủ: mọi thành viên đồng ý cho AI đọc chat (việc 6). Con người: người duyệt là nhóm trưởng hoặc nhóm phó | 100% | Nhóm trưởng hoặc nhóm phó của nhóm dùng |
| Mức 2 · Tự động một phần | Tự ghi vào bảng các mục rõ; mục mơ hồ hoặc mâu thuẫn chuyển vào hàng chờ kèm cả hai nguồn; có nhật ký và hoàn tác (Option C) | Xử lý hàng chờ; kiểm mẫu ngẫu nhiên các mục AI đã ghi | Người dùng sửa < 15% số mục AI đề xuất trên ≥ 200 việc ở nhóm thử, và 0 mục sai người nhận không có cờ (200 việc không lỗi thì lỗi thật có thể đến ≈ 1,5%). Người xác nhận: trưởng nhóm sản phẩm cùng người phụ trách đánh giá (mục tiêu đặt ra) | Dữ liệu: bộ đề 200 ca cập nhật thêm các ca lỗi từ nhóm thử. Hạ tầng: hàng chờ, nhật ký, nút hoàn tác, nút tắt trợ lý. Tuân thủ: phân loại rủi ro đã xong. Con người: có người trực hàng chờ và người có quyền tắt hệ thống | 40% | Nhóm trưởng xử lý hàng chờ; đội Mimir kiểm mẫu |
| Mức 3 · Tự động có giám sát | Như Mức 2, thêm tự nhắc hạn trong nhóm chat bằng tin nháp ngắn | Theo dõi bảng số liệu, xử lý ngoại lệ, có nút dừng nhắc | Nhóm dùng Mức 2 ít nhất 4 tuần có số việc đúng người nhận và hạn sau 24 giờ cao hơn nhóm không dùng ≥ 20 điểm phần trăm; 0 tin nhắc sai trên ≥ 1.000 tin đã gửi (lỗi thật dưới ≈ 0,3%); khiếu nại < 1%. Người xác nhận: trưởng nhóm sản phẩm cùng người phụ trách tuân thủ (mục tiêu đặt ra) | Dữ liệu: tập giữ kín để kiểm tra. Hạ tầng: bảng giám sát, giới hạn tần suất nhắc. Tuân thủ: mọi thành viên đồng ý nhận nhắc. Con người: người giám sát có quyền dừng ngay | 20% | Người giám sát của đội Mimir; nhóm trưởng xử lý ngoại lệ |

## B · Số đầu vào để tính chi phí mỗi việc

Ghi số, đơn vị đồng (hoặc đổi tất cả sang cùng một đơn vị). Viết `80.000`, `80k` hoặc `80 nghìn`; đừng viết `80` khi ý là 80 nghìn. "Việc" là một đơn vị công việc AI xử lý, ví dụ một hội thoại, một hồ sơ.

- Chi phí mô hình mỗi việc: 300 đ
- Chi phí hạ tầng, công cụ khác mỗi việc: 100 đ
- Số phút mỗi lần duyệt: 1 phút
- Chi phí một giờ của người duyệt: 30.000 đ
- Doanh thu hoặc giá trị mỗi việc: 7.500 đ
- Nguồn các số trên: ước lượng của tôi, không lấy từ file CS9 hay số đo (Mimir chưa có CS9). Chi phí mô hình dựa trên giả định khoảng 15.000 token cho một buổi họp 5 việc; giá trị mỗi việc 7.500 đ = 15 phút nhóm trưởng mất để dò ra ai nhận một việc đã trôi ÷ 60 × 30.000 đ, trong đó 15 phút là ước lượng của tôi, Day 17 chỉ ghi nhóm trưởng phải mò lại tin cũ chứ không ghi số phút; 30.000 đ một giờ là giả định giá trị một giờ của sinh viên. Người duyệt là nhóm trưởng của khách nên chi phí duyệt không làm Mimir tốn thêm tiền (giả định). Việc 7 sẽ thay chi phí mô hình bằng số đo

## C · Chi phí mỗi việc và biên lợi nhuận theo mức

Để trống: chạy `python3 scripts/tinh_diem.py --ghi`. Công thức: chi phí = mô hình + hạ tầng + % duyệt × (phút ÷ 60 × chi phí giờ); biên = 1 − chi phí ÷ doanh thu.

| Mức | % duyệt | Chi phí mỗi việc | Biên lợi nhuận |
|---|---|---|---|
| Mức 0 | 100% | 900 | 88% |
| Mức 1 | 100% | 900 | 88% |
| Mức 2 | 40% | 600 | 92% |
| Mức 3 | 20% | 500 | 93% |

- Kết luận từ bảng C: Biên ≥ 60% có ngay từ Mức 0 (88%), nên chi phí không phải rào cản và không buộc phải lên mức cao sớm. Tuy nhiên biên này phụ thuộc gần hết vào giả định 15 phút tiết kiệm mỗi việc: nếu thực tế chỉ mất dưới khoảng 4,5 phút thì giá trị mỗi việc dưới 2.250 đ và biên ở Mức 0–1 xuống dưới 60%. Vì vậy Mức 0–1 chỉ là bước ngắn để đo thật; lên Mức 2 khi đã qua cổng, và việc 7 sẽ thay giả định này bằng số đo.
