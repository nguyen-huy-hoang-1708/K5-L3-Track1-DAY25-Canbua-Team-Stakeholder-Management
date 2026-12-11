# Bài 4 · Team Health & Growth Plan

> Nộp kế hoạch 1 trang. Mỗi người chấm 1–5; nhóm so điểm và bàn chỗ lệch lớn nhất. Dùng [phiếu nháp](../working/04-diem-ca-nhan.md) nếu cần.

Team 3 người: Nguyễn Huy Hoàng (trưởng nhóm sản phẩm), Trương Anh Đức (kỹ sư AI), Nguyễn Hoàng Trung (kỹ sư dữ liệu & đánh giá). Thời điểm chấm: 11/12/2026, còn 17 ngày tới ngày chạy thử Mức 0 (28/12/2026).

## Hiện trạng

| Khía cạnh | Điểm từng người (Hoàng · Đức · Trung) | Điểm trung bình | Thấp – cao | Ghi chú / bằng chứng |
| --- | :---: | ---: | :---: | --- |
| Chất lượng AI | 3 · 4 · 3 | 3,3 | 3 – 4 | v2 đạt 21/24 ca (88%), 0 lỗi nghiêm trọng (Day 21). Mới đo trên tin tự tạo, chưa có tin thật; lỗi G3 (ghi địa danh không phục vụ vào `to`) chưa sửa |
| Tiến độ | 4 · 2 · 2 | 2,7 | **2 – 4** | Lộ trình Day 23 đã có ngày giao 30/60/90. Tuy vậy Zalo OA chưa kết nối, hàng chờ nháp và nhật ký 100% lượt AI chưa xong, bộ đề mới 27/200 ca |
| Tinh thần team | 4 · 3 · 4 | 3,7 | 3 – 4 | 3 người trao đổi thẳng thắn, đã tách được mảng dữ liệu & đánh giá cho Trung; tuy nhiên Đức vẫn chịu áp lực cao ở kết nối Zalo OA sát hạn 28/12 |
| Tốc độ ra sản phẩm | 3 · 2 · 3 | 2,7 | 2 – 3 | Ngang Tiến độ, thấp nhất bảng. Mỗi lần Đức sửa prompt, Trung vẫn phải tổng hợp kết quả và đối chiếu lỗi thủ công; chưa có môi trường thử nối Zalo OA |

**Chỗ điểm lệch nhiều nhất và điều nhóm rút ra:** Tiến độ lệch 2 điểm (**Hoàng 4**, **Đức 2**, **Trung 2**). Hoàng nhìn theo lịch mốc 30/60/90 đã chốt trên giấy ở Day 23; Đức nhìn khối lượng kết nối Zalo OA, hàng chờ nháp và sửa lỗi G3 còn tồn trước 28/12; Trung nhìn bộ đề mới đạt 27/200 ca và chưa có tin thật che số điện thoại. Nhóm rút ra hai điều: (1) phải đo tiến độ bằng checklist điều kiện sẵn sàng chạy Mức 0 thay vì nhìn ngày trên lịch; (2) Hoàng cần đọc trực tiếp bảng lỗi từ script đánh giá của Trung để nắm đúng nút thắt kỹ thuật cùng Đức.

## Kế hoạch 30 ngày (14/12/2026 – 13/01/2027)

| 2–3 điều cần cải thiện | Việc thực hiện trong 30 ngày | Người phụ trách | Dấu hiệu hoàn thành |
| --- | --- | --- | --- |
| 1. Đo tiến độ bằng điều kiện sẵn sàng, không bằng lịch | Lập checklist 6 điều kiện chạy Mức 0: Zalo OA, hàng chờ nháp, nhật ký 100% lượt AI (che PII), câu báo AI ở tin đầu, sửa lỗi G3, lịch chạy 3 nhà xe. Rà checklist 15 phút mỗi thứ Hai và thứ Năm | Đức (Zalo OA, hàng chờ, G3); Trung (nhật ký, che PII); Hoàng (chủ trì buổi rà) | 6/6 điều kiện xong trước 26/12/2026; Mức 0 chạy đúng ngày 28/12/2026 |
| 2. Có thước đo đủ cỡ mẫu trước khi xét cổng | Gom tin thật đã che số điện thoại từ 3 nhà xe, mở rộng bộ đề từ 27 lên 200 ca (mỗi nhóm tình huống ≥ 25 ca), phối hợp trưởng ca chấm chéo | Hoàng (xin dữ liệu, chốt lịch trưởng ca); Trung (làm sạch PII, tổ chức chấm chéo) | Đủ 200 ca; tỷ lệ khớp giữa 2 người chấm ≥ 90%, xong trước 13/01/2027 |
| 3. Tăng tốc vòng lặp sửa – chấm và gỡ tải hiện trường | Tự động hóa script chấm hồi quy bộ đề 200 ca và xuất bảng lỗi theo nhóm để Đức sửa prompt không phải chờ tổng hợp tay; tuyển kỹ sư triển khai tại nhà xe | Trung (viết script chấm tự động); Đức (chạy script trước mỗi lần cập nhật prompt); Hoàng (tuyển FDE) | Từ tuần 3 (28/12/2026), mỗi lần sửa prompt có báo cáo lỗi trong ≤ 15 phút; có kỹ sư triển khai nhận việc trước 08/01/2027 |

- **Một năng lực cần nâng cho một vai trò:** **Hoàng (trưởng nhóm sản phẩm), trục Technical, từ L1 (AI Literate) hướng tới L2 (AI Practitioner).** Việc học trong 30 ngày: tuần 1–2 cùng Trung gán nhãn 50 ca đầu và làm quen script chấm tự động + cấu trúc nhật ký lỗi; từ tuần 3 tự chạy báo cáo chấm, đọc bảng phân loại lỗi và viết phần số liệu của báo cáo ngày 30. *(Đây là hoạt động phát triển trong 30 ngày, không phải cam kết đạt cấp ngay sau 30 ngày.)*
- **Một vị trí cần tuyển hoặc hỗ trợ:** **Kỹ sư triển khai tại nhà xe (FDE)**, tự tuyển theo hợp đồng 3 tháng. Lý do: điểm Tiến độ và Tốc độ ra sản phẩm (cùng 2,7) thấp nhất bảng; cả 3 thành viên hiện tập trung vào sản phẩm, mô hình và đánh giá từ xa, không ai ngồi tại 3 nhà xe mùa Tết để quan sát rủi ro nhân viên bấm gửi nháp mà không đọc và thu gom đủ ≥ 500 tin thật.
