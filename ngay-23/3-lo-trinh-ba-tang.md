# 4 · Bảng Bây giờ / Tiếp theo / Sau này

> Điền theo [Nhiệm vụ 4](../docs/07-nhiem-vu-4-lo-trinh.md). Mỗi tầng 1–2 việc lấy từ [danh sách việc](1-danh-sach-viec.md) và [các mức tự động](2-muc-tu-dong.md).
>
> - **Bây giờ (0–3 tháng):** cam kết, có ngày giao. Đủ **8/8 dòng**.
> - **Tiếp theo (3–6 tháng):** định hướng. Có giả thuyết, chỉ số và **ngày ra quyết định**; chưa hứa ngày giao.
> - **Sau này (6–12 tháng):** khám phá. Ít chi tiết, **không ghi ngày**; ghi điều kiện để xem lại hoặc bỏ.

| Dòng | Bây giờ (0–3 tháng) | Tiếp theo (3–6 tháng) | Sau này (6–12 tháng) |
|---|---|---|---|
| 1. Việc chính | Gói Mức 0 lên Mức 1: bộ đề chuẩn (việc 1), AI đề xuất người nhận và hạn kèm nguồn (việc 2), hàng chờ mục mâu thuẫn (việc 3), tin gốc cạnh hạn (việc 4), tuân thủ và xin đồng ý (việc 6), đo chi phí mô hình (việc 7) | Mức 2: AI tự ghi các mục rõ vào bảng, mục mơ hồ hoặc mâu thuẫn vào hàng chờ, có nhật ký, hoàn tác và nút tắt trợ lý | Mức 3: tự nhắc hạn trong nhóm chat bằng tin nháp ngắn; xem lại việc 5 (đang Chờ) khi tầng Tiếp theo ra quyết định |
| 2. Giả thuyết | Ta tin rằng AI đề xuất người nhận và hạn kèm nguồn, đưa mục mơ hồ vào hàng chờ, sẽ giảm việc nhóm trưởng phải mò chat và nhắn riêng hỏi ai nhận việc | Ta tin rằng cho AI tự ghi mục rõ sẽ giảm công duyệt mà không làm tăng lỗi ghi sai | Ta tin rằng nhắc hạn tự động sẽ giảm việc phần việc phụ thuộc bị dừng chờ và nhóm nộp muộn |
| 3. Chỉ số và ngưỡng | Đúng người nhận và hạn ≥ 90% trên bộ đề 200 ca; ≥ 95% ca mâu thuẫn vào hàng chờ; ≥ 7/10 người thử phát hiện lỗi hạn cài sẵn; số lần nhắn riêng hỏi ai nhận việc giảm ≥ 50% ở 10 nhóm thử (mục tiêu đặt ra) | Người dùng sửa < 15% số mục AI đề xuất trên ≥ 200 việc ở nhóm thử; 0 mục sai người nhận không có cờ | Chọn chỉ số khi bắt đầu: số việc đúng người nhận và hạn sau 24 giờ so với nhóm không dùng |
| 4. Mức tự động | Mức 0 lên Mức 1 | Mức 1 lên Mức 2 | Mức 2 lên Mức 3 |
| 5. Cổng đánh giá | Mức 1 theo bảng A: ≥ 90% đúng trên 200 ca bộ đề và ≥ 95% ca mâu thuẫn có cờ; trưởng nhóm sản phẩm xác nhận | Mức 2 theo bảng A: sửa < 15% trên ≥ 200 việc (lỗi thật có thể đến ≈ 1,5%); trưởng nhóm sản phẩm cùng người phụ trách đánh giá xác nhận | Mức 3 theo bảng A: 4 tuần, cao hơn nhóm không dùng ≥ 20 điểm phần trăm, 0 tin nhắc sai trên ≥ 1.000 tin |
| 6. Điều kiện cần | Bộ đề 200 ca; nhật ký và nguồn trích dẫn; mọi thành viên đồng ý cho AI đọc chat; người duyệt là nhóm trưởng hoặc nhóm phó | Phân loại rủi ro xong; hàng chờ, hoàn tác, nút tắt trợ lý; có người trực hàng chờ và người có quyền tắt hệ thống | Bảng giám sát và giới hạn tần suất nhắc; mọi thành viên đồng ý nhận nhắc; người giám sát có quyền dừng ngay |
| 7. Căn cứ kinh tế | Mức 1 biên 88% (bảng C) nhưng chỉ đúng khi mỗi việc tiết kiệm ≥ 4,5 phút; việc 7 thay giả định bằng số đo; đây là ước lượng, không phải số từ CS9 | Mức 2 biên 92% (bảng C); mở rộng khi số đo thật của việc 7 vẫn cho biên ≥ 60% | Chỉ làm nếu tính lại bằng số đo thật mà biên vẫn ≥ 60% |
| 8. Điều kiện dừng | NẾU đến ngày 60 đúng người nhận và hạn dưới 80% trên bộ đề 200 ca, HOẶC hết ngày 90 số lần nhắn riêng hỏi ai nhận việc ở 10 nhóm thử giảm dưới 25%, THÌ không lên Mức 1, quay về Mức 0 và đổi hướng: kiểm chứng riêng xem chỗ tắc nằm ở lúc chốt người trong họp hay lúc tìm lại cam kết sau họp (hai giả thuyết của Day 17) | NẾU người dùng sửa ≥ 25% số mục AI tự ghi THÌ lùi về Mức 1 | Bỏ hoặc chuyển sang Mua nếu nền tảng họp hoặc chat ra tính năng gán việc từ biên bản đạt ≥ 90% trên bộ đề của Mimir; lùi về Mức 2 nếu một tin nhắc sai gây khiếu nại |

- Ngày giao của tầng Bây giờ: ngày 60 (bản Mức 1 chạy được cho nhóm thử)
- Ngày ra quyết định của tầng Tiếp theo: ngày 90
