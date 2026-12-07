# Lab 6 · Kết quả và giải thích

## Chu trình 1 · Cơ sở pháp lý và đồng ý

- H5 là trường hợp cần phân biệt rõ. CaseCo thu lịch sử chuyến để cung cấp dịch vụ. Bán lịch sử đó cho bảo hiểm định giá là mục đích mới và đề không nêu ngoại lệ cho hành vi mua bán dữ liệu cá nhân. H1 và H5 cùng dùng dữ liệu chuyến, nhưng H1 dùng điểm đón và trả để thực hiện chuyến mà khách yêu cầu. H8 chỉ áp dụng căn cứ khẩn cấp khi SOS là tình huống cấp bách.
- Chỉ màn hình B đạt đủ năm tiêu chí trong bài. Ở C, tài xế từ chối quét mặt thì mất khả năng nhận cuốc. Mục rút lại ở C và mục tự nguyện ở D dùng `khong` theo quy ước đánh dấu khi mô tả chưa đủ để xác nhận. Không suy ra rằng khách D chắc chắn mất ưu đãi.
- H7 dùng mã `THOA_THUAN` cho dữ liệu nguồn thu khi thực hiện chuyến, vì bộ kiểm tra buộc dòng `DUOC` có một mã cơ sở. Bảng gộp không cần căn cứ xử lý dữ liệu cá nhân riêng nếu thực sự không còn nhận diện được từng người. Kiểm tra dữ liệu nguồn được phép xử lý và nguy cơ suy ngược ở nhóm nhỏ.
- Xem [8 tình huống và lý do](co-so-phap-ly.csv) và [4 màn hình](dong-y.csv).

## Chu trình 2 · Yêu cầu của chủ thể

Kết quả dưới đây dùng ngày chốt 08/12/2026 mặc định của script. Hạn phản hồi dùng ngày làm việc. Hạn thực hiện trong bảng dùng ngày lịch theo quy ước bài.

| Yêu cầu | Hạn thực hiện máy tính | Tình trạng máy in | Đối chiếu |
|---|---|---|---|
| Y02 (xóa) | 05/12 (30 ngày) | phản hồi trễ 3 ngày | Khớp. Hạn phản hồi 09/11. Hoàn thành ngày 04/12. Kiểm tra xác nhận từ các bên giữ bản sao. |
| Y05 (phản đối huấn luyện) | 12/12 (15 ngày) | phản hồi trễ 1 ngày; CHƯA XONG · còn 4 ngày | Khớp nếu tập huấn luyện chỉ ở CaseCo. Chặn tái sử dụng bản ghi trong tập hiện tại và các bản chụp, rồi đánh giá ảnh hưởng tới mô hình đã huấn luyện. |
| Y06 (rút đồng ý tiếp thị) | 23/12 (20 ngày) | CHƯA PHẢN HỒI · TRỄ; CHƯA XONG · còn 15 ngày | Khớp tại ngày chốt 08/12. Hạn phản hồi là 07/12. Cần xử lý cả công cụ SMS và tệp đối tượng quảng cáo. |
| Y08 (xóa) | 30/12 (30 ngày) | CHƯA XONG · còn 22 ngày | Khớp. Đã phản hồi đúng hạn. Chỉ đóng yêu cầu khi đã xử lý các bản sao và giải thích phần phải giữ. |

- Lineage chỉ ra `file_excel_doi_tac`, tệp xuất từ kho phân tích gửi bảo hiểm. Đã thêm tệp vào bản đồ. Cần xác minh nơi lưu, người nhận tiếp và bằng chứng xử lý.
- Với Y02, giữ chứng từ bắt buộc ở `he_thong_ke_toan` theo Điều 41 khoản 5 điểm b Luật Kế toán đối với chứng từ dùng trực tiếp để ghi sổ và lập báo cáo. Giới hạn dữ liệu và mục đích truy cập trong thời gian giữ, thay vì áp dụng thời hạn này cho toàn bộ dữ liệu chuyến. Kiểm tra thao tác xóa ở chín nơi còn lại và ngăn dữ liệu xuất hiện trở lại khi khôi phục sao lưu.
- Kho phân tích có định danh, tệp quảng cáo, tập huấn luyện và tệp Excel chưa có căn cứ riêng được xác nhận trong đề. Email băm vẫn có thể đối sánh ở nền tảng quảng cáo. Với kho ghi âm, đồng ý riêng là căn cứ đề xuất, cần có bằng chứng và kênh hỗ trợ tương đương không ghi âm. Với sao lưu vận hành, chỉ cân nhắc dữ liệu cần khôi phục dịch vụ có mục đích gốc hợp lệ.
- Xem [bản đồ 10 nơi lưu](ban-do-muc-dich.csv).

## Chu trình 3 · k-ẩn danh

- Chia tuổi thành khoảng 10 năm, giữ quận và giới tính. Máy tạo bốn nhóm từ 12 dòng, mỗi nhóm có ba bản ghi. Kết quả **k = 3, l = 1**, bỏ 0 dòng. Xem [cấu hình](khai-quat.json).
- Nhóm **nữ, 30–39 tuổi, Quận 3** có cả ba điểm đến là Bệnh viện Ung bướu. Người biết một khách thuộc nhóm vẫn suy ra được điểm đến, dù có ba bản ghi giống nhau ở các cột dùng để ghép nhóm. Không công bố bảng chi tiết này ra ngoài. Có thể bỏ hoặc gộp giá trị điểm đến và kiểm tra lại độ đa dạng trước khi chia sẻ.

## Lab 6 · DPIA

- Máy đánh dấu ba đích ngoài nước. Hai đích đã xác nhận ở Singapore là API FaceCheck và bản sao lưu. SDK là trường hợp chưa biết vị trí, tạm phân loại thận trọng theo handout.
- Máy báo bốn trường thu thừa theo thiết kế tối thiểu đề xuất gồm ảnh căn cước, danh bạ điện thoại, danh sách ứng dụng và tọa độ GPS thô.
- Rủi ro sau biện pháp cao nhất là **6/9**, do ảnh hoặc vector sinh trắc có thể bị lộ và khó thay thế. [DPIA](dpia.md) kết luận **DỪNG** thiết kế v0.9. Điểm sau biện pháp là ước lượng để cân nhắc, cần kiểm thử khi trình lại.
- Câu hỏi cho Pháp chế. Xác thực theo tín hiệu bất thường có thể dựa vào Điều 19 khoản 1 điểm d trong thỏa thuận tài xế nào, với bằng chứng cần thiết nào? Ngoại lệ đám mây cho dữ liệu người lao động có áp dụng cho quan hệ giữa CaseCo và tài xế không?

**Kết luận:** Chỉ đánh giá lại sau khi làm rõ căn cứ theo mục đích, giảm thu thập, kiểm soát các bên nhận và có cách khiếu nại quyết định ảnh hưởng thu nhập.

## Nguồn đối chiếu và phần nhóm cần rà soát

- Căn cứ H1–H8 và A–D dựa trên tình huống trong [dữ liệu đề](../du-lieu/hoat-dong-xu-ly.csv) và [mô tả đồng ý](../du-lieu/man-hinh-dong-y.md). Các điểm pháp lý cần đối chiếu gồm phạm vi thỏa thuận, tình huống cấp bách, thẩm quyền cơ quan yêu cầu, giới hạn mục đích, mua bán và xóa dữ liệu. [Luật 91/2025/QH15, Điều 2, 3, 7, 9–11, 14, 19](https://chinhphu.vn/?classid=1&docid=214590&pageid=27160)
- Căn cứ phần quyền, chuyển quốc tế và báo cáo sự cố. [Luật 91/2025/QH15, Điều 20, 21, 23](https://chinhphu.vn/?classid=1&docid=214590&pageid=27160) · [Nghị định 356/2025/NĐ-CP, Điều 4–6, 18–19, 28–29](https://chinhphu.vn/?docid=216387&pageid=27160) · [Luật Kế toán, Điều 41](https://congbao.chinhphu.vn/tai-ve-van-ban-so-88-2015-qh13-18393-12961?format=pdf#page=20)
- Nguồn rủi ro R1, R2, R3, R7 là thiết kế sinh trắc, điều khoản dùng lại ảnh, khóa sau hai lần và thiếu hạn lưu. R4 đến từ API và sao lưu Singapore cùng vị trí SDK chưa rõ. R5 đến từ thu GPS ngoài chuyến và hai trường SDK. R6, R8 đến từ cách dùng điểm để xếp chuyến, thưởng và kỷ luật. Biện pháp, chức danh và điểm số do trợ lý AI đề xuất để nhóm kiểm lại. [Đặc tả v0.9](../du-lieu/mo-ta-tinh-nang.md) · [Bảng SDK](../du-lieu/sdk-thu-thap.csv)
- Capstone dùng mô tả kho ghi âm và đường nối CRM trong [danh sách hệ thống](../du-lieu/he-thong.csv) và [lineage](../du-lieu/lineage.csv). Kịch bản ghi lại cuộc gọi, nối nhầm hồ sơ, để bản sao tồn tại và tái sử dụng ngoài mục đích là phân tích rủi ro của bản nháp. Căn cứ đồng ý và rút lại cần được nhóm rà theo Điều 9–10 Luật 91 và Điều 5–6 Nghị định 356.
