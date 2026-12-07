# DPIA · FaceCheck và SafeScore

## 1 · Mô tả

- FaceCheck xác thực tài xế đầu mỗi ca để chống cho mượn tài khoản. SafeScore ghi tín hiệu lái xe và tính điểm hằng tuần để phục vụ xếp chuyến, thưởng và kỷ luật. Phạm vi đánh giá là đề xuất v0.9 sau quý 3/2026. Đề không nêu ngày vận hành.
- CaseCo quyết định mục đích và phương tiện xử lý. FaceCheck Pte. Ltd. xử lý xác thực theo chỉ dẫn. Nếu dùng ảnh để cải thiện mô hình riêng, FaceCheck tự quyết định mục đích đó. Nhà cung cấp đám mây xử lý sao lưu. Vai trò, nơi xử lý và nhà thầu phụ của SDK chưa được xác nhận.
- Phạm vi có thể gồm toàn bộ tài xế hoạt động sử dụng app. Chưa có mẫu số để ước lượng số người. 41 vụ cho mượn tài khoản và 3 khiếu nại quý 3 là số sự việc, không phải số tài xế bị ảnh hưởng.

## 2 · Mục đích, loại dữ liệu và luồng

- Xem [bảng mục đích](muc-dich.csv), [bảng luồng](luong-du-lieu.csv) và [sơ đồ](../ket-qua/dpia-tom-tat.md). Các mũi tên mô tả thiết kế hiện tại. Việc FaceCheck có quyền dùng lại ảnh được ghi ở P6 như một mục đích dự kiến, chưa có bằng chứng đã thực hiện.
- Dữ liệu nhạy cảm máy nhận diện gồm `anh_cccd` (ảnh giấy tờ tùy thân), `anh_khuon_mat` và `vector_khuon_mat` (dùng để nhận diện sinh trắc), `toa_do_gps` (vị trí qua dịch vụ định vị) và `danh_sach_ung_dung` (có thể theo dõi hành vi sử dụng trong bối cảnh này, theo danh mục lab). Đối chiếu Điều 4 Nghị định 356. Danh bạ còn chứa dữ liệu của người ngoài cuộc.
- P1–P6 chưa có căn cứ đủ cho thiết kế v0.9. P7 chỉ ghi căn cứ dự kiến cho bản sao tối thiểu của dữ liệu gốc được phép xử lý. Không dùng chấp thuận bị gắn với quyền nhận chuyến làm cơ sở.

## 3 · Cần thiết và cân xứng

1. **Tần suất quét.** 41 vụ chưa chứng minh quét mọi ca hiệu quả hơn xác thực thiết bị hoặc xác minh tăng cường theo dấu hiệu bất thường. Ưu tiên thiết bị đã đăng ký và kênh xác minh thủ công. Nếu thử sinh trắc, so tỷ lệ phát hiện, từ chối nhầm và mất ca với phương án ít xâm phạm.
2. **Ảnh căn cước.** Không gửi lại mỗi ca. Ưu tiên xác minh lúc đăng ký tại CaseCo và dùng mã xác minh khi kiểm tra lại. Chỉ cân nhắc gửi lần đầu nếu chứng minh cần thiết và có căn cứ.
3. **Tín hiệu lái xe.** Dừng thu khi ngoài chuyến. Đánh giá ngưỡng và tần suất thấp hơn, ưu tiên tính sự kiện trên thiết bị và gửi thống kê theo chuyến. Nếu cần đối chiếu giới hạn tốc độ, xử lý vị trí tức thời trên thiết bị. Tách mục tiêu an toàn khỏi xếp chuyến, thưởng và kỷ luật.
4. **Trường thu thừa.** Loại `anh_cccd` khỏi yêu cầu lặp lại và bản sao của tính năng. Ngừng truyền `toa_do_gps` thô. Tắt thu `danh_ba_dien_thoai` và `danh_sach_ung_dung`, kiểm tra dữ liệu đã thu và yêu cầu bên nhận xóa.
5. **Điều khoản nhà cung cấp.** Yêu cầu bỏ quyền dùng ảnh cải thiện mô hình và rút thời hạn 90 ngày về mức cần cho một lần xác thực. Đòi bằng chứng xóa và quyền kiểm tra. Chọn nhà cung cấp khác nếu điều khoản không được sửa.

## 4 · Chuyển ra nước ngoài

- Hai chặng được đặc tả xác nhận là gửi ảnh mặt và căn cước tới API FaceCheck tại Singapore và sao lưu kho tài xế hằng đêm tại Singapore. SDK là chặng thứ ba máy gắn cờ do chưa rõ vùng lưu hoặc nơi truy cập. Tắt SDK và kiểm tra đích truyền, vị trí lưu và nhà thầu phụ.
- Trước khi mở luồng, hoàn thiện hồ sơ đánh giá chuyển xuyên biên giới, hợp đồng và sơ đồ. Điều 20 khoản 2 Luật 91 và Điều 18 Nghị định 356 quy định gửi hồ sơ cho cơ quan chuyên trách bảo vệ dữ liệu cá nhân thuộc Bộ Công an trong 60 ngày kể từ ngày đầu chuyển, với báo cáo Mẫu 09 và Mẫu 01a hoặc 01b theo vai trò. Pháp chế cần kiểm tra liệu ngoại lệ lưu dữ liệu người lao động trên đám mây ở Điều 20 khoản 6 điểm b có áp dụng cho bản sao của tài xế, theo quan hệ thực tế với CaseCo. Ngoại lệ này không mặc nhiên áp dụng cho API xác thực.
- Hồ sơ DPIA xử lý dữ liệu là hồ sơ riêng theo Điều 21 Luật 91 và Điều 19 Nghị định 356. Khi thuộc diện phải nộp, gửi trong 60 ngày kể từ ngày đầu xử lý, kèm báo cáo Mẫu 10 và Mẫu 02a hoặc 02b theo vai trò. Hiện các hồ sơ trong bài là bản nháp mô phỏng.

## 5 · Quyền của tài xế

- Trước khi xử lý, thông báo dễ hiểu về trường, mục đích riêng, bên kiểm soát và bên nhận, nơi xử lý, thời hạn lưu, ảnh hưởng của điểm đối với thu nhập, các quyền và kênh khiếu nại. Nếu dùng đồng ý thì phải có lựa chọn thực chất và lưu bằng chứng theo từng mục đích.
- Tài xế yêu cầu xem hoặc sửa dữ liệu, phản đối điểm hoặc khiếu nại khóa nhầm qua mục Hỗ trợ tài xế. Trưởng vận hành tài xế chịu trách nhiệm bố trí người xem lại, cho phép xác thực thay thế và tạm dừng quyết định bất lợi khi cần xác minh. Cung cấp căn cứ của quyết định và cách khiếu nại tiếp.
- Giới hạn đề xuất nếu thiết kế mới được duyệt: ảnh phiên xóa chậm nhất 24 giờ, ưu tiên xóa ngay sau xác thực. Không lưu vector phiên. Nếu sau này có căn cứ và thật sự cần mẫu đăng ký, xóa khi thay mẫu, hết mục đích hoặc chấm dứt tài khoản. GPS thô chỉ xử lý tức thời trên thiết bị. Sự kiện tổng hợp phục vụ xem lại lưu tối đa 30 ngày theo đề xuất. Yêu cầu xóa áp dụng cả ở các bên xử lý và khi khôi phục bản sao lưu. Giữ theo nghĩa vụ cụ thể phải tách riêng, hạn chế truy cập và ghi căn cứ.
- Có đường dẫn rút đồng ý hoặc phản đối trong Cài đặt và kênh hỗ trợ. Khi nhận yêu cầu đúng thủ tục, phản hồi trong 2 ngày làm việc. Thực hiện trong 15 ngày hoặc 20 ngày nếu phải yêu cầu bên xử lý hay bên thứ ba ngừng, theo Điều 5 Nghị định 356 và các ngoại lệ áp dụng. Gửi yêu cầu ngay cho FaceCheck, xác nhận ngừng sử dụng và xóa khi có căn cứ xóa, lưu bằng chứng thực hiện.
- Khi lộ ảnh hoặc vector sinh trắc hay GPS, FaceCheck phải báo kịp thời cho CaseCo. SLA đề xuất là báo ngay, tối đa 4 giờ từ khi phát hiện, kèm phạm vi, thời điểm và bước cô lập. CaseCo thông báo tài xế bị ảnh hưởng trong 72 giờ từ khi phát hiện. Báo cơ quan chuyên trách theo Điều 23 Luật 91 và Điều 28 Nghị định 356, dùng Mẫu 08 và theo hạn tối đa 72 giờ khi thuộc trường hợp Điều 23 khoản 1. Lưu hồ sơ ít nhất 5 năm sau khi khắc phục xong theo Điều 29.

## 6 · Kết luận

**Kết luận:** DUNG

- Dừng thiết kế v0.9. Chỉ trình lại sau khi xác nhận căn cứ theo từng mục đích, bỏ SDK và điều khoản tái sử dụng, thử phương án xác thực ít xâm phạm, bỏ khóa tự động và việc dùng điểm để giảm cuốc hoặc kỷ luật, kiểm tra hiệu quả xóa và kiểm soát toàn bộ các chặng chuyển.
- Rủi ro dự kiến cao nhất sau biện pháp là R1, 2 × 3 = 6. Ảnh hoặc vector bị lộ có hậu quả lớn vì tài xế không dễ thay đổi đặc điểm sinh trắc. Điểm sau biện pháp là dự báo, cần bằng chứng kiểm thử trước khi đánh giá lại. Các rủi ro về thu nhập và căn cứ xử lý cũng chưa được giải quyết.
- Người ký đề xuất: Trưởng vận hành tài xế. Người rà soát: Nhân sự bảo vệ dữ liệu cá nhân CaseCo. Bản nháp ngày 07/12/2026, chờ ký và ý kiến Pháp chế.
