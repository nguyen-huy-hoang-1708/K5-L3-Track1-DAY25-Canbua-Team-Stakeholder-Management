# Bài 3 · Thiết kế AI team

> Nộp 1 trang hoặc 1 slide gồm sơ đồ team và bảng thứ tự tuyển.

- **Giai đoạn dự án:** chuẩn bị chạy thử Mức 0 với 3 nhà xe từ 28/12/2026 (0–3 tháng). Trong 6 tháng lên Mức 1 rồi Mức 2 và mở thêm nhà xe. Team hiện có 2 người.
- **Kiến trúc:** **Tập trung** ở hiện tại, chuyển sang **kết hợp** trong 6 tháng tới. **Lý do:**
  - *Nhu cầu phối hợp:* một sản phẩm, một bộ đề, một cổng đánh giá dùng chung cho cả 3 nhà xe. Prompt, bộ đề và luật chặn phải sửa ở một nơi.
  - *Lợi ích:* 2 người quyết nhanh, tiêu chuẩn "lỗi nghiêm trọng" và cổng Mức 1 thống nhất, không nhà xe nào chạy một phiên bản riêng.
  - *Hạn chế cần quản lý:* team ở xa hiện trường nên không thấy nhân viên bấm gửi mà không đọc. Nhóm bù bằng kỹ sư triển khai đặt tại nhà xe. Khi mở thêm nhà xe thì chuyển sang kết hợp: lõi AI chung, mỗi cụm nhà xe có người triển khai.
- **Loại team theo Team Topologies:** **Stream-aligned**. Team sở hữu trọn một dòng giá trị, đi từ lúc khách nhắn đến lúc câu trả lời đúng được gửi, và chưa có nền tảng hay team khác để phục vụ. **Mục tiêu team sở hữu:**
  - *Đầu ra:* số tin đặt vé được trả lời đúng trong 2 phút mỗi tuần trên mỗi nhà xe; nháp phải sửa < 15%; 0 lỗi nghiêm trọng tới khách.
  - *Phạm vi trách nhiệm:* prompt và mô hình, bộ đề, nhật ký, kết nối Zalo OA, cổng lên mức. Không gồm việc giữ chỗ và bán vé, hai việc này vẫn do nhân viên nhà xe làm.

## Sơ đồ và vai trò

```mermaid
flowchart LR
    subgraph Team["Stream-aligned team · Trợ lý đặt vé"]
        PM["Hoàng · Trưởng nhóm sản phẩm · CÓ"]
        AI["Đức · Kỹ sư AI · CÓ"]
        FDE["Kỹ sư triển khai tại nhà xe · THIẾU (ưu tiên 1)"]
        BE["Kỹ sư backend & tích hợp · CẦN trong 6 tháng (ưu tiên 3)"]
    end
    TT["Người phụ trách tuân thủ · THIẾU (ưu tiên 2, thuê ngoài)"]
    TC["Trưởng ca nhà xe · chấm bộ đề (hợp tác)"]
    NX["3 nhà xe thử: nhân viên trực bấm gửi"]
    ZL["Zalo OA và nhà cung cấp mô hình"]
    PM --> AI
    AI -->|nháp và nhật ký| NX
    FDE -->|quan sát, phản hồi lỗi| AI
    FDE --- NX
    TC -->|định nghĩa lỗi, chấm 200 ca| AI
    TT -->|câu báo AI, phân loại rủi ro| PM
    ZL --> BE
    BE --> AI
```

| Vai trò | Hiện tại: có / thiếu | Sau 6 tháng: cần có / còn thiếu | Trách nhiệm |
| --- | --- | --- | --- |
| Trưởng nhóm sản phẩm (Hoàng) | Có | Cần có | Phạm vi, ưu tiên, làm việc với stakeholder, ký cổng, báo cáo ngày 30/60/90 |
| Kỹ sư AI (Đức) | Có | Cần có | Prompt, luật chặn, bộ đề, chạy đánh giá, nhật ký |
| Kỹ sư triển khai tại nhà xe | **Thiếu** | Cần có, 1 người cho mỗi cụm nhà xe | Ngồi cùng ca trực, gom tin thật, đo tỷ lệ sửa, đào tạo nhân viên |
| Người phụ trách tuân thủ & dữ liệu cá nhân | **Thiếu** | Cần có (bán thời gian) | Câu báo AI, phân loại rủi ro, đồng ý xử lý dữ liệu trước Mức 2 |
| Người chấm bộ đề (trưởng ca) | Thiếu, đang xin hợp tác | Cần có, khoảng 20 giờ ban đầu rồi chấm định kỳ | Chấm 200 ca, định nghĩa lỗi nghiêm trọng |
| Kỹ sư backend & tích hợp | Chưa cần (Đức kiêm phần nhỏ) | **Còn thiếu** | Bảng giám sát theo giờ, tự chuyển người ở Mức 2, mở thêm nhà xe, sau này API sơ đồ ghế |

## Thứ tự bổ sung 3 vị trí

| Thứ tự | Vị trí | Tự tuyển / thuê ngoài / hợp tác | Vì sao cần lúc này |
| ---: | --- | --- | --- |
| 1 | Kỹ sư triển khai tại nhà xe | Tự tuyển, hợp đồng 3 tháng chạy thử | Rủi ro lớn nhất là nhân viên bấm gửi nháp mà không đọc, và chỉ người ở hiện trường mới thấy. Chạy thử bắt đầu 28/12/2026 giữa mùa vé Tết. Cần người gom ≥ 500 tin thật để đo cổng Mức 1. Đức là kỹ sư duy nhất, không thể vừa trực tại nhà xe vừa sửa prompt. |
| 2 | Người phụ trách tuân thủ & dữ liệu cá nhân | Thuê ngoài (tư vấn tính theo giờ) | Có hạn cứng: câu báo AI phải có từ ngày chạy với khách thật, phân loại rủi ro ký trước 28/01/2027. Việc này không cần người toàn thời gian, và team không có chuyên môn pháp lý. Xếp thứ 2 vì có thể làm song song từ xa. |
| 3 | Kỹ sư backend & tích hợp | Tự tuyển, trong 3–6 tháng | Chỉ cần khi lên Mức 2 và mở thêm nhà xe: giám sát theo giờ, tự chuyển người, nhiều Zalo OA. Ở Mức 0 Đức còn kiêm được. Tuyển sớm hơn sẽ tốn ngân sách 60 triệu của tầng Bây giờ. |
