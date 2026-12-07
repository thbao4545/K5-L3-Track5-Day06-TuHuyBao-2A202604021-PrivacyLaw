# Capstone · Bản nháp DPIA cho ghi âm cuộc gọi khiếu nại

## 1 · Mô tả

- CaseCo ghi âm cuộc gọi khiếu nại để có thể đối chiếu nội dung khi xử lý vụ việc. CaseCo là bên kiểm soát. Phạm vi gồm khách gọi và nhân viên tổng đài. Bản đồ hệ thống ghi kho tại Việt Nam do CaseCo quản lý. Cần xác minh bên cung cấp hạ tầng tổng đài, quyền truy cập từ xa và bản sao vận hành trước khi coi toàn bộ luồng là nội bộ.
- Trưởng chăm sóc khách hàng là owner đề xuất. Catalog của bài có `ghi_am_tong_dai` và quan hệ với CRM. Chưa có bản RACI và phân loại cùng nhóm xác nhận chức danh.

## 2 · Luồng dữ liệu

| Từ | Tới | Trường | Việt Nam hay nước ngoài | Bên nhận |
|---|---|---|---|---|
| Cuộc gọi tổng đài | Kho ghi âm | Nội dung cuộc gọi, số điện thoại | Việt Nam theo danh mục | CaseCo |
| CRM | Kho ghi âm | Mã khách liên kết với bản ghi | Việt Nam theo danh mục | CaseCo |
| Kho ghi âm | Nhân viên được phân công xử lý khiếu nại | Bản ghi theo mã vụ việc | Việt Nam theo thiết kế đề xuất | CaseCo |

## 3 · Mục đích và cơ sở pháp lý

| Mục đích | Cơ sở | Trường cần |
|---|---|---|
| Tiếp nhận và giải quyết khiếu nại về chuyến đi | Luật 91 Điều 19 khoản 1 điểm d nếu cần để thực hiện thỏa thuận dịch vụ | Mã vụ việc, mã khách, ghi chú cần thiết |
| Ghi âm để đối chiếu nội dung khiếu nại | Luật 91 Điều 9. Xin đồng ý riêng trước khi bắt đầu ghi, có kênh hỗ trợ tương đương không ghi âm. Pháp chế rà riêng căn cứ xử lý giọng nói nhân viên. | Bản ghi của vụ việc và mã liên kết tối thiểu |
| Huấn luyện mô hình hoặc đánh giá nhân viên từ bản ghi | Ngoài phạm vi của đồng ý ghi âm khiếu nại. Vô hiệu hóa truy xuất cho các mục đích này đến khi có đánh giá riêng. | Không thu hoặc xuất cho mục đích này |

## 4 · Cần thiết

- Hỏi có thể chỉ ghi tóm tắt và gửi xác nhận cho khách hay không. Chỉ đề nghị ghi âm khi vụ việc cần đối chiếu chính xác và khách đồng ý. Tránh lưu số điện thoại trong chỉ mục kho ghi âm nếu mã vụ việc đủ tra cứu.
- Dừng ghi khi khách cung cấp dữ liệu thanh toán hay giấy tờ. Hạn lưu đề xuất là 30 ngày sau khi đóng vụ, rồi xóa bản ghi và bản sao. Vụ việc có nghĩa vụ giữ cụ thể phải được ghi căn cứ và hạn rà soát. Chỉ cấp quyền nghe theo vụ việc, lưu nhật ký và giới hạn tải xuống.

## 5 · Rủi ro cho người có dữ liệu

| Rủi ro | Khả năng (1–3) | Mức hại (1–3) | Biện pháp | Owner | Điểm sau |
|---|---:|---:|---|---|---:|
| Bản ghi chứa dữ liệu thanh toán hoặc chuyện riêng tư bị nghe trái phép | 3 | 3 | Tạm dừng khi đọc thông tin nhạy cảm, mã hóa, giới hạn theo vụ và kiểm tra truy cập | Trưởng chăm sóc khách hàng | 3 |
| Người gọi cần hỗ trợ nên chấp thuận trong thế bị ép | 3 | 2 | Chủ động hỏi trước khi ghi, cho chọn hỗ trợ không ghi với cùng chất lượng | Trưởng chăm sóc khách hàng | 2 |
| Nối bản ghi vào nhầm hồ sơ gây tiết lộ hoặc xử lý nhầm | 2 | 3 | Dùng mã vụ duy nhất và so khớp trước khi đính kèm | Trưởng chăm sóc khách hàng | 3 |
| Bản sao còn sau khi đã xóa ở tổng đài | 3 | 2 | Xóa theo hạn, kiểm thử bản sao và áp lại trạng thái xóa khi phục hồi | Trưởng chăm sóc khách hàng | 2 |
| Bản ghi được lấy để huấn luyện hoặc đánh giá nhân viên | 2 | 3 | Chặn xuất cho mục đích thứ cấp và kiểm tra nhật ký xuất | Trưởng chăm sóc khách hàng | 3 |

## 6 · Kết luận

- **Chấp nhận có điều kiện** đối với phương án ghi âm riêng cho vụ khiếu nại. Trước khi bật, xác nhận vai trò nhà cung cấp và địa điểm, căn cứ cho khách và nhân viên, kiểm thử kênh không ghi âm, quyền truy cập và việc xóa bản sao. Mức rủi ro dự kiến cao nhất sau biện pháp là 3/9.
- Soát chéo. Chủ sở hữu đề xuất là Trưởng chăm sóc khách hàng, nhất quán trong bản nháp và Charter. Cần xác nhận chức danh trong RACI, catalog và phân loại của nhóm trước khi ký.
- Người ký đề xuất là Trưởng chăm sóc khách hàng. Nhân sự bảo vệ dữ liệu cá nhân rà soát. Chờ chữ ký.
