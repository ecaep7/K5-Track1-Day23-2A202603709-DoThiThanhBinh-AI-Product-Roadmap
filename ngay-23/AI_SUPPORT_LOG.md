# Nhật ký hỗ trợ AI

Ghi rõ việc AI làm, bạn hoặc nhóm làm, và đã kiểm lại thế nào. Không dùng AI thì thay bảng bằng dòng `Không dùng AI trong bài này.` Xem [hướng dẫn](../docs/08-nhiem-vu-5-va-nop-bai.md#ai-log).

| Việc | AI làm gì? | Bạn làm gì? | Đã kiểm lại và sửa thế nào? |
|---|---|---|---|
| Đầu vào (NV0) | Đọc repo Mimir, đề xuất `Có` hoặc `Chưa` cho 6 dòng và 4 chỉ số, giải thích vì sao tên chỉ số Sao Bắc Đẩu là chỉ số giá trị cho khách | Chọn Mimir làm sản phẩm, xác nhận các dòng, tự sửa lớp ở README | Phát hiện lab Day 9, 13, 22 là sản phẩm khác (LogiX-VN, xe tự lái) nên không dùng làm số thật cho Mimir |
| Danh sách việc và chấm điểm (NV1–2) | Chọn và viết 7 việc thành giả thuyết, đề xuất 7 bộ điểm, đề xuất cột Chọn và Lý do | Nêu độ phủ 3 và tác động 4 của việc 2, duyệt các lựa chọn, quyết định giữ việc 1 làm đầu tiên | Chạy `tinh_diem.py` để điền Điểm và Hạng; xem lại thứ hạng và ghi lý do đổi thứ hạng ở việc 1 và việc 2 |
| Mức tự động và chi phí (NV3) | Đề xuất 4 mức theo ba Option của Day 19, các cổng đánh giá và 5 số đầu vào mục B | Đồng ý việc chính là việc 3, giảm cỡ mẫu Mức 2 từ 500 xuống 200, ước lượng 15 phút nhóm trưởng mất để dò ra ai nhận việc | Tính lại biên theo script; ghi rõ lỗi thật có thể đến ≈ 1,5% ở cỡ mẫu 200 và biên nhạy với giả định 15 phút |
| Bảng ba tầng và rà soát (NV4) | Soạn bảng ba tầng, 7 dòng rà soát, 3 lý do khám nghiệm trước | Duyệt các ngưỡng dừng, đồng ý ngày giao ngày 60 và ngày quyết định ngày 90 | Chạy `kiem_nop_bai.py`, sửa cụm "xem lại" mơ hồ ở điều kiện dừng thành hành động rõ |
| Slide cho lãnh đạo (NV5) | Viết 5 ô, dựng file PDF 1 trang | Yêu cầu rút gọn vì nhiều chữ, chọn cách rút gọn một trang thay vì thêm slide | Kiểm số khớp bảng ba tầng, mỗi ô dưới 60 chữ, mở file PDF đã được push lên GitHub |
