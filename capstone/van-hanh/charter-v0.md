# Charter quản trị dữ liệu CaseCo · v0 · Nhóm …

> Charter này lớn dần qua 13 ngày. Chép các mục đã nộp ở Checkpoint 1 (Ngày 2–5) từ fork Ngày 5, kể cả phần sửa theo phản hồi. Ngày 6 điền mục "Bảo vệ dữ liệu cá nhân". Các mục khác để nguyên dòng "Điền ở Ngày …".

## Phạm vi và mục tiêu

Điền ở Ngày 12.

## Vai trò

Điền ở Ngày 5: chép bảng RACI nhóm làm ở Ngày 2 vào đây (bắt buộc cho Checkpoint 1). Ngày 12 rà lại.

## Glossary & catalog

- Ai sở hữu chương trình catalog (chức danh): …
- Baseline độ phủ "đủ cả ba" (owner, mô tả đã duyệt, dữ liệu cá nhân) trên các dòng catalog, ngày đo (lấy từ `python3 -m labkit`): …
- Mục tiêu sau 90 ngày (số, hạn và một chỉ số chất lượng đi kèm): …
- Quy tắc mô tả do AI viết: …
- Luồng duyệt thuật ngữ (ai đề xuất, ai duyệt, trạng thái nào): …
- Nhịp rà lại catalog và glossary: …
- Chỉ số này có thể bị "làm đẹp" thế nào, và nhóm chặn bằng cách nào: …

## Lineage và chất lượng dữ liệu

Điền ở Ngày 4 (chép từ fork Ngày 4).

> Thay dòng "Điền ở Ngày 4." bằng các ý dưới đây, mỗi ý một gạch đầu dòng, không để lại "…":
>
> - Owner chương trình chất lượng dữ liệu (chức danh): <một chức danh, không phải đơn vị hay Data Engineering>
> - CDE trọng yếu và số quy tắc của mỗi CDE: <từ capstone/chat-luong/quy-tac-cde.md>
> - Mức sự cố 1/2/3 và SLA khoanh vùng: <từ capstone/chat-luong/sla.csv>
> - Quy tắc nào chặn pipeline, quy tắc nào chỉ cảnh báo, và vì sao: <...>
> - Lineage cột và thay đổi nguồn nguy hiểm nhất: <link capstone/chat-luong/lineage-cot.md>
> - Hợp đồng với bên cung cấp: số ngày báo trước khi đổi kiểu hoặc đơn vị: <...>
> - Chi phí một lỗi theo quy tắc 1-10-100 (phòng ngừa, sửa, để lọt): <một ví dụ của CaseCo>
> - Kết quả do trợ lý AI nháp được duyệt thế nào (skill caseco-dq-rule, caseco-dq-incident): <...>
> - Nhịp rà quy tắc và ngưỡng: <...>

## Phân loại, truy cập và vòng đời

Điền ở Ngày 5.

> Thay dòng "Điền ở Ngày 5." bằng các ý dưới đây, mỗi ý một gạch đầu dòng, không để lại "…":
>
> - Bốn lớp dữ liệu của CaseCo và quy tắc xử lý tối thiểu của mỗi lớp (lưu, truyền, chia sẻ, dán vào công cụ AI): <...>
> - Cách lớp nội bộ khớp với phân loại pháp lý (dữ liệu cá nhân cơ bản, nhạy cảm; dữ liệu quan trọng, cốt lõi): <...>
> - Ai duyệt phân loại một trường mới, và trong bao lâu: <...>
> - Mô hình truy cập (RBAC, ABAC hay kết hợp) và một ví dụ điều kiện ABAC: <link ngay-05/ma-tran-truy-cap.csv>
> - Ai duyệt cấp quyền vào dữ liệu Hạn chế, và nhịp rà quyền: <...>
> - Kỹ thuật bảo vệ cho từng lớp khi lưu, khi hiển thị, khi đưa sang phân tích: <...>
> - Khóa token và khóa mã hóa do ai giữ, ở đâu: <...>
> - Lịch lưu giữ, người ký lệnh xóa, cách lưu bằng chứng xóa, và ai được đặt hoặc gỡ lệnh giữ pháp lý: <link ngay-05/lich-luu-giu.csv>
> - Một câu hỏi về căn cứ pháp lý đã gửi Pháp chế và đang chờ trả lời: <...>

## Bảo vệ dữ liệu cá nhân

- **Cơ sở theo mục đích.** Điểm đón và trả dùng để thực hiện chuyến theo Điều 19 khoản 1 điểm d Luật 91/2025. Tiếp thị SMS chỉ bật khi có đồng ý riêng theo Điều 9. Giữ chứng từ cần thiết theo Điều 19 khoản 1 điểm đ và Điều 41 Luật Kế toán. [Bảng cơ sở](../../ngay-06/co-so-phap-ly.csv)
- **Bằng chứng đồng ý.** Dùng lựa chọn trống cho từng mục đích. Lưu mã người dùng, mục đích, thời điểm, phiên bản nội dung và lịch sử thay đổi. Cho rút trong Cài đặt hoặc qua Hỗ trợ. Truyền trạng thái ngừng xử lý tới mọi bản sao và bên nhận liên quan.
- **Yêu cầu của chủ thể.** Nhận qua app, email hỗ trợ hoặc tổng đài. Xác minh bằng tài khoản hoặc kênh liên hệ đã có với dữ liệu tối thiểu. Trưởng chăm sóc khách hàng theo dõi hạn và đối chiếu lineage. Phản hồi trong 2 ngày làm việc và thực hiện theo Điều 5 Nghị định 356. Rút hoặc phản đối 15/20 ngày, xem/sửa/cung cấp 10/15 ngày, xóa 20/30 ngày, với hạn dài hơn khi phải có bên ngoài thực hiện theo điều kiện của nghị định. Thông báo căn cứ của dữ liệu buộc giữ. [Bản đồ mục đích](../../ngay-06/ban-do-muc-dich.csv)
- **Chuyển ra nước ngoài.** Đã nhận diện API FaceCheck, bản sao kho tài xế, bản sao vận hành app tại Singapore và tệp đối tượng trên nền tảng quảng cáo nước ngoài. SDK và tệp Excel bảo hiểm cần xác minh đích. Chưa có bằng chứng hồ sơ đã nộp. Hoàn thiện hồ sơ cho luồng thuộc diện áp dụng và xác minh hợp đồng, vị trí xử lý, nhà thầu phụ và thời hạn trước khi mở lại.
- **DPIA.** FaceCheck/SafeScore v0.9 kết luận dừng, rủi ro dự kiến cao nhất 6/9 do lộ sinh trắc. Trưởng vận hành tài xế là người ký đề xuất. Ghi âm khiếu nại chỉ được xem xét triển khai khi đạt các điều kiện trong bản nháp, owner đề xuất là Trưởng chăm sóc khách hàng. Hai bản chờ người có thẩm quyền ký. [Lab 6](../../ngay-06/dpia.md) · [Capstone](../dpia-nhap.md)
- **Chia sẻ và công bố.** Bài thử 12 dòng đạt k = 3 nhưng l = 1. Với bảng chi tiết đề xuất công bố, đặt ngưỡng nhóm tối thiểu k = 5 và l ≥ 2, đồng thời rà nguy cơ suy luận từ nhóm nhỏ, nguồn dữ liệu ngoài và các lần công bố trước. Nếu không đạt, gộp nhóm, bỏ trường hoặc chỉ chia sẻ thống kê tổng hợp. [Cấu hình bài thử](../../ngay-06/khai-quat.json)
- **Đầu mối bảo vệ dữ liệu.** Nhân sự bảo vệ dữ liệu cá nhân CaseCo nhận báo cáo nội bộ, điều phối ứng phó và thông báo chủ thể bị ảnh hưởng khi áp dụng. Báo cơ quan chuyên trách bảo vệ dữ liệu cá nhân thuộc Bộ Công an theo Điều 23 Luật 91 và Điều 28–29 Nghị định 356. Nhà cung cấp phải báo kịp thời cho CaseCo để đáp ứng thời hạn.
