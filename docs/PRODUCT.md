# Yêu cầu sản phẩm cho bản chạy cục bộ

## Kịch bản nghiệm thu chính

Mở [ví dụ tối giản](../example.json). Chọn **Insert Order** (N3). Bảng bên phải mở **Rủi ro tạo lệnh trùng** (A02). Chọn E01 thấy dòng 42 của tệp giả lập. Dòng insert chứng minh có thao tác ghi trong đoạn mã, nhưng chưa cho biết có unique constraint, cơ chế chống trùng ở tầng khác hay hành vi khi hai request đến đồng thời.

Quyết định hợp lý trong ca này là **Yêu cầu bổ sung** với ghi chú “Gửi hai request cùng requestId đồng thời, kiểm tra số bản ghi thực tế sau commit và cung cấp định nghĩa ràng buộc”. Người dùng phải có thể ghi quyết định này mà không rời sơ đồ. Không tự chọn sẵn quyết định.

## Tổ chức màn hình

| Khu vực | Mặc định | Khi tương tác |
|---|---|---|
| Thanh công cụ | Tên, phiên bản schema, trạng thái kiểm tra, nạp mẫu, nhập và xuất | Mở JSON, xem schema, sao chép prompt, xóa dữ liệu |
| Cột trái | Danh sách theo loại, số mục chưa xử lý, số cảnh báo theo mức độ | Tìm kiếm, lọc trạng thái, xóa bộ lọc, chọn mục kế |
| Trung tâm | Nội dung của artifact đang chọn, tiêu đề và mô tả ngắn | Zoom, lọc, so sánh, xem bản gốc, chọn đối tượng |
| Cột phải | Các mục liên quan, nhận định, đoạn trích, trạng thái quyết định | Xem nguồn, đi ngược về node, ghi chú, quyết định, hoàn tác |
| Vùng lỗi | Chỉ hiện khi có lỗi | Chọn lỗi để đi tới trường dữ liệu sai, nêu lý do và cách khắc phục |

Trên màn hình hẹp, chuyển cột trái và phải thành ngăn mở theo yêu cầu. Đóng ngăn trả focus về vị trí vừa chọn. Không để hai thanh cuộn ngang lồng nhau. Dùng nhãn chữ cùng biểu tượng, giữ phím Tab và Enter hoạt động. Sơ đồ cần có danh sách node để thao tác bằng bàn phím.

## Yêu cầu theo luồng

| ID | Hành vi | Điều kiện đạt |
|---|---|---|
| R01 | Nạp mẫu, dán hoặc đọc file JSON | Không cần key hay tài khoản. Có thể sửa lỗi và nhập lại mà không mất bản đang duyệt |
| R02 | Phân biệt lỗi cú pháp, schema và tham chiếu | Hiện vị trí, giá trị mong đợi, cách sửa. Khóa duyệt khi đang validate hay gặp lỗi |
| R03 | Chọn renderer theo type | Cả năm loại trong mẫu đầy đủ đều có giao diện chuyên biệt và xem được dữ liệu thô |
| R04 | Chọn node và đi ngược từ finding | Không đổi đồ thị khi mở chi tiết bên phải. Nhiều finding cùng node hiện thành danh sách, không tự bỏ mục |
| R05 | Kiểm tra nguồn | Hiện từng excerpt nguyên văn cùng nguồn, vị trí, nhãn chưa xác minh và loại nhận định. Thiếu nguồn phải được nêu rõ |
| R06 | Quyết định từng artifact | Ghi riêng quyết định, ghi chú, thời điểm, phiên bản. Hoàn tác phục hồi đúng mục trước đó. Không có nút duyệt tất cả |
| R07 | Quay lại phiên làm việc | Nạp lại cùng dữ liệu khôi phục quyết định. Bản khác bắt đầu chưa duyệt. Xóa dữ liệu phải có xác nhận |
| R08 | Xuất kết quả | Tải riêng JSON nguồn và báo cáo review. Việc sort, filter hoặc duyệt không sửa dữ liệu gốc |
| R09 | Nhận dữ liệu từ AI bất kỳ | Sao chép hướng dẫn tạo JSON kèm schema, không kèm tài liệu đang mở. Khi clipboard lỗi cho phép chọn văn bản thủ công |
| R10 | Hiểu phạm vi | Hiển thị tổng số mục và số đang lọc. Không đánh đồng chưa tìm thấy lỗi, chưa kiểm tra và đã xác minh |

## Năm kiểu trình bày bắt buộc

| Loại | Câu hỏi người dùng | Tương tác và trường hợp biên |
|---|---|---|
| GRAPH | Luồng đi qua đâu, bước nào có cảnh báo? | Tự bố trí, zoom vừa khung, chọn node, hỗ trợ vòng lặp và node rời. Chỉ gắn cảnh báo có liên kết |
| FINDING | AI thấy gì, suy luận gì và dựa vào đâu? | Tách mức ảnh hưởng, loại nhận định, bằng chứng, đề xuất và quyết định. Không tạo điểm tin cậy giả |
| TABLE | Giá trị nào khác thường? | Lọc, sắp xếp đúng kiểu số, hiển thị rõ null, 0 và false. Không đổi thứ tự bản gốc |
| DIFF | Điều gì đã thay đổi? | Trước và sau, chỉ báo thêm/xóa theo dòng, số dòng, trường hợp hai bản giống nhau. Không chạy mã |
| DECISION_TABLE | Với điều kiện này thì hành động mong đợi là gì? | Tách cột điều kiện và hành động. Hiện mã rule. Không tự coi các dòng đã liệt kê là toàn bộ không gian trường hợp |

## Trạng thái và sự cố

- Lúc chưa có dữ liệu, mời nạp mẫu hoặc nhập JSON. Kết quả có mảng artifacts rỗng phải thông báo chưa có nội dung để đánh giá, không hiện “đã duyệt 100%”.
- Khi sửa JSON, giữ bản hợp lệ gần nhất tách khỏi bản nháp. Đánh dấu bản xem trước cũ và tắt mọi thao tác ghi quyết định cho tới khi bản mới hợp lệ. Bỏ kết quả validation trả về muộn của bản nháp trước.
- Với finding có nhiều nguồn, mở được từng nguồn. Khi chọn node không liên quan phải xóa chi tiết cũ. Nếu lọc ẩn mục đang liên kết, cho phép hiện mục đó và quay lại bộ lọc trước.
- Khi bộ nhớ trình duyệt bị chặn hoặc đầy, chuyển sang phiên tạm, cảnh báo chưa lưu và cho xuất báo cáo. Không hiển thị “đã lưu” nếu ghi thất bại.
- Mọi dữ liệu AI đều là văn bản hoặc kiểu JSON. Không chạy script, không mở URL tự động và không đọc tệp theo đường dẫn trong evidence.

## Quyết định của con người

| Trạng thái | Ý nghĩa |
|---|---|
| PENDING | Chưa quyết định |
| NEEDS_INFO | Cần thêm dữ liệu. Yêu cầu ghi rõ cần gì |
| ACCEPTED | Người duyệt đồng ý với nội dung của mục trong phạm vi đang xem |
| REJECTED | Người duyệt không chấp nhận nội dung. Yêu cầu ghi rõ lý do |

PENDING và NEEDS_INFO cùng tính vào số mục còn mở. Cho đổi quyết định và hoàn tác trong cùng phiên bản. Chấp nhận một cảnh báo nghĩa là đồng ý cảnh báo đáng ghi nhận, không có nghĩa lỗi đã được sửa. Không ghi đè vào kết quả AI.
