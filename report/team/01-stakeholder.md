# Bài 1 · Sơ đồ stakeholder và chiến lược

> Nộp 1 ảnh hoặc 1 trang. Cá nhân liệt kê ít nhất 6 stakeholder, sau đó nhóm thống nhất.

**Dự án:** Trợ lý đặt vé AI qua Zalo cho nhà xe (nhóm Canbua, 3 thành viên). AI đọc tin khách, trích 8 trường và soạn nháp câu trả lời, nhân viên trực đọc rồi bấm gửi (Mức 0). AI không bao giờ tự giữ chỗ. **Giai đoạn:** chuẩn bị chạy thử với 3 nhà xe từ 28/12/2026 (ngày 0 = 14/12/2026). Thái độ dưới đây là **nhận định của nhóm, chưa xác minh**; xác minh ở buổi gặp từng nhà xe trước 21/12/2026.

## Ma trận ảnh hưởng – quan tâm

Cơ sở xếp: **ảnh hưởng cao** = có quyền duyệt/dừng chạy thử, nắm ngân sách hoặc quyền dữ liệu/nền tảng, hoặc có thể chặn việc lên mức. **Quan tâm cao** = công việc hằng ngày hoặc trách nhiệm của họ thay đổi trực tiếp.

| | Quan tâm thấp | Quan tâm cao |
| --- | --- | --- |
| **Ảnh hưởng cao** | **Giữ hài lòng:** Chủ dịch vụ, người duyệt 60 triệu (ủng hộ · **Champion 2**) · Người phụ trách tuân thủ & dữ liệu cá nhân (**thận trọng 2**) · Nền tảng Zalo OA (trung lập; được: thêm doanh nghiệp dùng OA / mất: không đáng kể; có thể đổi chính sách API) | **Quản lý chặt:** Chủ 3 nhà xe thử (ủng hộ có điều kiện · **Champion 1**) · Trưởng ca tổng đài nhà xe (**thận trọng 1**) |
| **Ảnh hưởng thấp** | **Theo dõi:** Khách đi xe nhắn Zalo (trung lập; được: trả lời nhanh / mất: có thể nhận câu trả lời sai, dữ liệu bị xử lý) · Điều hành lịch chạy của nhà xe, nguồn dữ liệu lịch (trung lập; được: ít bị hỏi lại / mất: phải báo mỗi lần đổi lịch) · Nhà cung cấp mô hình AI (trung lập; được: tăng lượng gọi API / mất: không đáng kể ở quy mô 3 nhà xe) | **Thông tin đầy đủ:** Nhân viên trực Zalo, người dùng hằng ngày (trung lập–thận trọng; được: bớt gõ lại / mất: thêm việc đọc duyệt, lo bị thay thế) |

Ghi chú xếp ô: chủ dịch vụ nắm ngân sách nhưng chỉ xem kết quả ở ngày 30/60/90 nên ở ô "Giữ hài lòng". Trưởng ca nắm nút tắt tự gửi, chấm bộ đề và duyệt nháp hằng ngày nên vào ô "Quản lý chặt" dù chức vụ thấp hơn chủ nhà xe. Chưa phát hiện Blocker rõ ràng trước buổi gặp; nhóm chọn 2 người ảnh hưởng cao đang thận trọng để xử lý sớm. Khách đi xe bị tác động nhưng không theo dõi dự án nên ở ô "Theo dõi" và được báo "đang trò chuyện với AI" ở tin đầu.

## Đánh giá và chiến lược

| Người / vai trò | Nhóm · thái độ | Được / mất | Mối lo | Hành động tiếp theo | Khi nào |
| --- | --- | --- | --- | --- | --- |
| Chủ 3 nhà xe thử · **Champion 1** | Quản lý chặt · ủng hộ có điều kiện | Được: trả lời khách nhanh giờ cao điểm, giảm tải trực Tết / Mất: tốn 1.500 đ/hội thoại sau tháng thử, mất khách nếu AI hứa sai chuyến | AI nhận chuyến không có, khách ra bến không có vé giữa mùa Tết | Gặp trực tiếp từng nhà xe: trình phạm vi Mức 0 (AI chỉ soạn nháp), điều kiện dừng và tháng thử miễn phí. Xin lịch chạy và quyền Zalo OA | Trước 21/12/2026 |
| Chủ dịch vụ · **Champion 2** | Giữ hài lòng · ủng hộ | Được: có sản phẩm thu tiền / Mất: lỗ tối đa 60 triệu đ trong 3 tháng | Đốt tiền mà không biết lúc nào dừng | Chốt điều kiện dừng ở ngày 60 (12/02/2027): nháp phải sửa ≥ 25% trên ≥ 500 tin thật hoặc dưới 2/3 nhà xe chịu giá 1.500 đ/hội thoại; gửi báo cáo 1 trang ở ngày 30, 60, 90 gồm tỷ lệ sửa nháp, chi phí thật mỗi tin và số nhà xe chịu giá | Chốt tiêu chí trước 21/12/2026; báo cáo 13/01, 12/02, 14/03/2027 |
| Trưởng ca tổng đài · **thận trọng 1** | Quản lý chặt · thận trọng | Được: ca trực đỡ căng, có nhật ký truy lỗi / Mất: thêm 20 giờ chấm bộ đề, chịu trách nhiệm khi nhân viên bấm gửi nháp sai | Bị đổ lỗi khi lỗi lọt tới khách | Mời cùng kỹ sư dữ liệu & đánh giá chấm chéo bộ đề 200 ca và định nghĩa "lỗi nghiêm trọng". Trao nút tắt tự gửi. Hướng dẫn 30 phút cách đọc nháp | Tuần 21–25/12/2026 |
| Người phụ trách tuân thủ & dữ liệu cá nhân · **thận trọng 2** | Giữ hài lòng · thận trọng | Được: có hồ sơ rủi ro chuẩn / Mất: phải ký và chịu trách nhiệm pháp lý | Thiếu câu báo AI, lưu số điện thoại khách trái phép | Gửi bản nháp câu báo AI ở tin đầu và sơ đồ luồng dữ liệu (nhật ký che số điện thoại). Xin lịch họp 60 phút và ký phân loại rủi ro | Gửi 18/12/2026; ký trước 28/01/2027 |
| Nhân viên trực Zalo | Thông tin đầy đủ · trung lập–thận trọng | Được: bớt gõ lại câu trả lời / Mất: thêm việc đọc duyệt, lo bị thay thế | Nháp sai làm chậm thêm | Nói rõ Mức 0 vẫn cần họ bấm gửi. Mỗi tuần gom 5 nháp phải sửa nhiều nhất để bổ sung bộ đề và sửa prompt | Hằng tuần từ 28/12/2026 |
| Điều hành lịch chạy | Theo dõi · trung lập | Được: ít bị hỏi lại giờ chạy / Mất: phải báo khi đổi lịch | Thêm việc cập nhật | Gửi mẫu 1 dòng để báo đổi lịch. Rà lại lịch chạy mỗi tuần | Hằng tuần |
