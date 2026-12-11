# Bài 3 · Thiết kế AI team

> Nộp 1 trang hoặc 1 slide gồm sơ đồ team và bảng thứ tự tuyển.

- **Giai đoạn dự án:** chuẩn bị chạy thử Mức 0 với 3 nhà xe từ 28/12/2026 (0–3 tháng). Trong 6 tháng lên Mức 1 rồi Mức 2 và mở thêm nhà xe. Team hiện có **3 người**.
- **Kiến trúc:** **Tập trung** ở hiện tại, chuyển sang **kết hợp** trong 6 tháng tới. **Lý do:**
  - *Nhu cầu phối hợp:* một sản phẩm, một bộ đề 200 ca, một chuẩn nhật ký che PII và một cổng đánh giá dùng chung cho cả 3 nhà xe. Hoàng (sản phẩm), Đức (mô hình/prompt) và Trung (dữ liệu/đánh giá) cần phối hợp khép kín trong cùng một vòng lặp sửa – chấm – phát hành.
  - *Lợi ích:* 3 người quyết nhanh và tách được khâu xây prompt (Đức) khỏi khâu kiểm thử độc lập trên bộ đề (Trung), tránh tự chấm bài mình; tiêu chuẩn "lỗi nghiêm trọng" và cổng Mức 1 thống nhất cho cả 3 nhà xe.
  - *Hạn chế cần quản lý:* team làm tập trung từ xa nên vẫn xa hiện trường ca trực, khó thấy nhân viên bấm gửi nháp mà không đọc. Nhóm bù bằng kỹ sư triển khai đặt tại nhà xe. Khi mở thêm nhà xe trong 6 tháng sẽ chuyển sang **kết hợp**: lõi AI + đánh giá dùng chung, mỗi cụm nhà xe có người triển khai.
- **Loại team theo Team Topologies:** **Stream-aligned**. Team 3 người sở hữu trọn một dòng giá trị từ lúc khách nhắn Zalo đến lúc câu trả lời đúng được duyệt gửi, và chưa có nền tảng dùng chung hay nhiều team khác để tách thành Platform hay Enabling team. **Mục tiêu team sở hữu:**
  - *Đầu ra:* số tin đặt vé được trả lời đúng trong 2 phút mỗi tuần trên mỗi nhà xe; tỷ lệ nháp phải sửa < 15% trên ≥ 500 tin thật; 0 lỗi nghiêm trọng tới khách.
  - *Phạm vi trách nhiệm:* prompt và mô hình, bộ đề 200 ca và quy trình kiểm thử, nhật ký đã che PII, kết nối Zalo OA, cổng lên mức. Không gồm việc giữ chỗ và bán vé, hai việc này vẫn do nhân viên nhà xe làm.

## Sơ đồ và vai trò

```mermaid
flowchart LR
    subgraph Team["Stream-aligned team · Trợ lý đặt vé"]
        PM["Hoàng · Trưởng nhóm sản phẩm · CÓ"]
        AI["Đức · Kỹ sư AI · CÓ"]
        EVAL["Trung · Kỹ sư Dữ liệu & Đánh giá · CÓ"]
        FDE["Kỹ sư triển khai tại nhà xe · THIẾU (ưu tiên 1)"]
        BE["Kỹ sư backend & tích hợp · CẦN trong 6 tháng (ưu tiên 3)"]
    end
    TT["Người phụ trách tuân thủ · THIẾU (ưu tiên 2, thuê ngoài)"]
    TC["Trưởng ca nhà xe · chấm bộ đề (hợp tác)"]
    NX["3 nhà xe thử: nhân viên trực bấm gửi"]
    ZL["Zalo OA và nhà cung cấp mô hình"]
    PM --> AI
    PM --> EVAL
    AI -->|nháp và nhật ký| NX
    EVAL -->|bộ đề 200 ca và báo cáo lỗi| AI
    FDE -->|tin thật và phản hồi hiện trường| EVAL
    FDE --- NX
    TC -->|định nghĩa lỗi, chấm chéo 200 ca| EVAL
    TT -->|câu báo AI, phân loại rủi ro| PM
    ZL --> BE
    BE --> AI
```

| Vai trò | Hiện tại: có / thiếu | Sau 6 tháng: cần có / còn thiếu | Trách nhiệm |
| --- | --- | --- | --- |
| Trưởng nhóm sản phẩm (Hoàng) | Có | Cần có | Phạm vi, ưu tiên, làm việc với stakeholder, ký cổng, báo cáo ngày 30/60/90 |
| Kỹ sư AI (Đức) | Có | Cần có | Prompt, mô hình, luật chặn từ khóa, sửa lỗi G3, tích hợp AI cho Mức 0 |
| Kỹ sư Dữ liệu & Đánh giá (Trung) | Có | Cần có | Che PII, xây và quản trị bộ đề 200 ca, tự động hóa script chấm, đối chiếu chấm chéo với trưởng ca, tổng hợp nhật ký & chỉ số |
| Kỹ sư triển khai tại nhà xe (FDE) | **Thiếu** | Cần có, 1 người cho mỗi cụm nhà xe | Ngồi cùng ca trực, quan sát việc duyệt nháp, gom tin thật, đào tạo nhân viên |
| Người phụ trách tuân thủ & dữ liệu cá nhân | **Thiếu** | Cần có (bán thời gian) | Câu báo AI, phân loại rủi ro, đồng ý xử lý dữ liệu trước Mức 2 |
| Người chấm bộ đề (trưởng ca) | Thiếu, đang xin hợp tác | Cần có, ~20 giờ ban đầu rồi chấm định kỳ | Chấm chéo 200 ca cùng Trung, định nghĩa lỗi nghiêm trọng |
| Kỹ sư backend & tích hợp | Chưa cần (Đức và Trung kiêm phần nhỏ) | **Còn thiếu** | Bảng giám sát theo giờ, tự chuyển người ở Mức 2, mở nhiều Zalo OA, sau này API sơ đồ ghế |

## Thứ tự bổ sung 3 vị trí

| Thứ tự | Vị trí | Tự tuyển / thuê ngoài / hợp tác | Vì sao cần lúc này |
| ---: | --- | --- | --- |
| 1 | Kỹ sư triển khai tại nhà xe (FDE) | Tự tuyển, hợp đồng 3 tháng chạy thử | Rủi ro lớn nhất là nhân viên bấm gửi nháp mà không đọc, chỉ người ở hiện trường mới quan sát được. Chạy thử bắt đầu 28/12/2026 giữa mùa vé Tết; cần người trực hiện trường gom đủ ≥ 500 tin thật chuyển cho Trung xây bộ đề và Đức sửa prompt. Cả 3 thành viên hiện tập trung làm từ xa, không thể trực ca tại cả 3 nhà xe. |
| 2 | Người phụ trách tuân thủ & dữ liệu cá nhân | Thuê ngoài (tư vấn tính theo giờ) | Có hạn cứng: câu báo AI phải có từ ngày chạy với khách thật (28/12/2026) và phân loại rủi ro phải ký trước 28/01/2027 để lên Mức 2. Cả 3 thành viên đều không có chuyên môn pháp lý, việc chưa cần người toàn thời gian và làm song song từ xa được nên xếp thứ 2. |
| 3 | Kỹ sư backend & tích hợp | Tự tuyển, trong 3–6 tháng | Chỉ cần khi lên Mức 2 và mở thêm nhà xe: bảng giám sát theo giờ, tự chuyển nhân viên, nhiều Zalo OA và API sơ đồ ghế. Ở Mức 0 với 3 nhà xe, Đức và Trung còn kiêm được kết nối và ghi nhật ký cơ bản; tuyển sớm hơn sẽ làm cạn ngân sách 60 triệu của tầng Bây giờ. |
