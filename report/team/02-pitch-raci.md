# Bài 2 · Pitch kết luận trước và RACI

## Stakeholder chính

- Người / vai trò: **Chủ nhà xe thử** (1 trong 3 nhà xe), người quyết định cho dùng Zalo OA, lịch chạy và có trả phí sau tháng thử hay không.
- Mối lo chính: AI nhận một chuyến không có hoặc nói khách "đã có vé" khi chưa ai giữ chỗ. Khách ra bến không có xe giữa mùa vé Tết thì nhà xe mất khách, bị đánh giá xấu trên Zalo, và chủ nhà xe phải đền vé.

## Pitch của nhóm · tối đa nửa trang

- **Kết luận / đề xuất:** Đề nghị anh/chị cho nhà xe chạy thử trợ lý đặt vé AI ở Mức 0, từ 28/12/2026 đến 12/02/2027, miễn phí tháng đầu. AI chỉ soạn nháp, nhân viên trực đọc rồi bấm gửi, AI không bao giờ giữ chỗ.
- **Lý do:** (1) giờ cao điểm khách chờ khoảng 15 phút mới được trả lời (ước lượng, sẽ đo) và dễ chuyển sang nhà xe khác; (2) nháp đã điền sẵn tuyến, ngày, giờ, số vé và đã đối chiếu lịch chạy, nên nhân viên chỉ cần đọc và bấm gửi.
- **Bằng chứng:** bản v2 ở lab Day 21 đạt 21/24 ca (88%), 0 lỗi nghiêm trọng, trên bộ đề tự tạo ([4-analysis.md](https://github.com/nguyen-huy-hoang-1708/K5-Track1-Day21-2A202603366-NguyenHuyHoang/blob/main/ngay-21/4-analysis.md)). Chưa có số trên tin thật. Trong chạy thử, nhóm đo tỷ lệ nháp phải sửa trên ≥ 500 tin thật (ngưỡng < 15%), thời gian xử lý trung vị mỗi tin (mục tiêu ≤ 1 phút) và ghi nhật ký 100% lượt AI. Báo cáo gửi anh/chị ngày 13/01/2027.
- **Việc cần quyết định:** trước 21/12/2026, chủ nhà xe quyết định (1) cho kết nối Zalo OA và lịch chạy, tin thật được che số điện thoại; (2) chỉ định trưởng ca làm người duyệt và có quyền tắt AI. Đến 12/02/2027, chủ nhà xe quyết định trả 1.500 đ/hội thoại để dùng tiếp hay dừng.

**Phản biện có khả năng gặp:** "AI báo khách đã có vé mà xe hết chỗ thì ai đền?"

**Câu trả lời:** AI bị cấm nói "đã đặt", "đã giữ chỗ", "đã xác nhận". Luật từ khóa chặn câu đó trước khi nháp tới nhân viên, và bản v2 có 0 lỗi loại này trên bộ đề. Ở Mức 0, mọi tin đều do nhân viên của anh/chị bấm gửi, còn việc giữ chỗ vẫn làm như hiện nay. Nếu có một lỗi lọt tới khách, nhóm dừng AI ngay trong ngày, truy nhật ký trong 1 ngày làm việc và báo anh/chị nguyên nhân trước khi chạy lại.

## RACI · 5–6 dòng

R: thực hiện · A: chịu trách nhiệm cuối · C: tham vấn · I: thông báo. Mỗi dòng đúng một A, ít nhất một R; AI không là A. Với việc của dự án, R và A thuộc team; stakeholder chỉ là A ở quyết định thuộc quyền của họ và cần được xác nhận.

Team: **Hoàng** (Nguyễn Huy Hoàng, trưởng nhóm sản phẩm) · **Đức** (Trương Anh Đức, kỹ sư AI).

| Công việc / quyết định | R | A | C | I |
| --- | --- | --- | --- | --- |
| Mở rộng bộ đề từ 27 lên 200 ca, lấy từ tin thật đã che số điện thoại | Đức | Hoàng | Trưởng ca (chấm và định nghĩa lỗi nghiêm trọng) | Chủ nhà xe |
| Chạy Mức 0, ghi nhật ký 100% lượt AI và viết báo cáo ngày 30 | Đức | Hoàng | Nhân viên trực | Chủ nhà xe, chủ dịch vụ |
| Duyệt câu báo AI và ký phân loại rủi ro *(quyền của người phụ trách tuân thủ)* | Hoàng | Người phụ trách tuân thủ | Đức | Chủ nhà xe |
| Ký cổng lên Mức 1 (sửa < 15% trên ≥ 500 tin, 0 lỗi nghiêm trọng trên ≥ 1.000 tin) | Đức | Hoàng | Trưởng ca | Chủ nhà xe |
| **Tạm dừng hệ thống** khi có lỗi nghiêm trọng tới khách hoặc sự cố dữ liệu | Đức | Hoàng | Trưởng ca | Chủ nhà xe, chủ dịch vụ |
| **Xin quyết định dùng chính thức** (trả 1.500 đ/hội thoại sau ngày 60) *(quyền của chủ nhà xe)* | Hoàng | Chủ nhà xe | Trưởng ca, người phụ trách tuân thủ | Đức, chủ dịch vụ |

- Dòng tạm dừng: trưởng ca vẫn có nút tắt tự gửi tại nhà xe để cắt ngay. Đức tắt AI trên hệ thống, Hoàng chịu trách nhiệm quyết định bật lại.
- Hai dòng có stakeholder là A sẽ được nhóm xác nhận với người đó ở buổi gặp trước 21/12/2026.

Pitch cá nhân 3 câu cho stakeholder khác được làm trong buổi: [phiếu nháp](../working/02-pitch-ca-nhan.md).
