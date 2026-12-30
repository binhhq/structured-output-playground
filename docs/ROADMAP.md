# Lộ trình từ playground tới nền tảng review nhiều agent

Các mốc là thứ tự thử nghiệm sản phẩm, không phải cam kết thời gian. **Chỉ triển khai M0 và M1 trong lượt giao việc đầu tiên.** Tài liệu mô tả các mốc sau để giữ đúng hướng thiết kế. Không dựng hạ tầng dự phòng trước khi có nhu cầu.

## M0 — Hợp đồng dữ liệu chạy được

| Thứ tự | Việc cần làm | Bằng chứng hoàn thành |
|---|---|---|
| 01 | Kiểm tra repo hiện hữu, khởi tạo Vite + React + TypeScript strict, cấu hình test | Chạy được dev, typecheck, test và build từ một bản cài sạch |
| 02 | Dùng schema có sẵn, đồng bộ kiểu dữ liệu, viết bộ đọc và kiểm tra | Hai tài liệu hợp lệ qua kiểm tra. Mọi ca lỗi có test tự động |
| 03 | Tạo chỉ mục quan hệ và revision | Tra hai chiều N3 ↔ A02, tìm E01, phân biệt hai graph có node trùng tên |
| 04 | Viết bộ quản lý quyết định độc lập với UI | Test trạng thái, lý do bắt buộc, undo, phục hồi và đổi phiên |

**Điều kiện qua mốc** — Chạy test không cần browser, API key hay dịch vụ AI. Khi gặp dữ liệu lạ, người tích hợp xác định được trường lỗi và cách sửa.

## M1 — Ứng dụng review cá nhân

| Thứ tự | Phạm vi | Tiêu chí đối chiếu |
|---|---|---|
| 05 | Nạp mẫu, GRAPH, FINDING, panel bằng chứng, ghi NEEDS_INFO cho A02 | R01, R04–R06, chứng minh được luồng chính trước khi làm đẹp |
| 06 | Editor, xem schema, xử lý bản nháp lỗi, sao chép prompt | R02, R09. Không thể duyệt nhầm bản cũ |
| 07 | TABLE, DIFF, DECISION_TABLE và danh sách có bộ lọc | R03, R10. Kiểm tra trên mẫu đủ năm loại |
| 08 | Lưu cục bộ, xuất riêng hai file, khôi phục và xóa | R07–R08. Test cả trường hợp trình duyệt từ chối lưu |
| 09 | Bàn phím, màn hình hẹp, lỗi input, tài liệu và kiểm thử toàn luồng | [Bảng nghiệm thu](EVALUATION.md) và báo cáo có lệnh tái hiện |

**Điều kiện bàn giao** — Demo trọn luồng bằng dữ liệu giả lập mà không gọi dịch vụ ngoài. Đánh dấu rõ hạng mục chưa kiểm thử. Dừng tại đây để người dùng trải nghiệm và đánh giá.

## Các mốc tiếp theo

| Mốc | Giá trị và phạm vi | Khi nào nên tiến tiếp |
|---|---|---|
| M2 · Kiểm chứng độc lập | Gắn revision nguồn, đối chiếu trích dẫn, nhập kết quả test do CI tạo, liên kết yêu cầu → diff → test. Thử một luồng review PR và một luồng bảng quy tắc QA | Phát hiện được trích dẫn sai, test cũ, assertion bị bỏ và yêu cầu thiếu test trên bộ ca chuẩn. Hai luồng dùng chung lõi |
| M3 · Review thay đổi | So sánh phiên bản theo ID, phân biệt thay đổi nội dung và trình bày, truy ngược ảnh hưởng, chỉ mở lại quyết định liên quan khi đủ dữ liệu | Đo thời gian và lỗi lọt so với duyệt toàn bộ. Khi thiếu quan hệ phụ thuộc phải quay về duyệt lại toàn bộ |
| M4 · Hàng đợi nhiều agent | Nhóm cảnh báo trùng, ưu tiên theo tác động, thiếu bằng chứng và mâu thuẫn. Lấy mẫu nhóm ít rủi ro. Mở được toàn bộ kết quả | Chạy chế độ quan sát song song với review hiện tại, đánh giá lỗi lọt theo nhóm trước khi thay đổi lượng việc giao cho người |
| M5 · Review theo nhóm | Phân quyền, giao việc, tranh luận, giải quyết bất đồng, lịch sử kiểm tra. Kết nối công cụ hiện có qua API hoặc SDK | Kiểm thử phân quyền, xung đột đồng thời, truy vết và xóa dữ liệu. Có nhu cầu nhiều người thật và chính sách lưu trữ |

## Ba thử nghiệm mở rộng có thể đổi hướng sản phẩm

1. **Review PR** — So sánh diff code với diff test. Nếu AI bỏ assertion để test thành công, phải chỉ ra phần kiểm tra biến mất. Kết quả CI xanh đơn độc không trả lời câu hỏi này.
2. **Review nghiệp vụ** — Nhập danh sách điều kiện độc lập từ BA. Đánh dấu nhánh thiếu, trùng hoặc mâu thuẫn. Khi chưa có danh sách chuẩn, ghi “Chưa biết độ bao phủ”.
3. **Điều tra sự cố** — Đặt sự kiện triển khai, timeout và lag trên cùng timeline, ghi rõ múi giờ và khoảng trống log. Cho xem giả thuyết thay thế. Thứ tự sự kiện không đủ chứng minh nguyên nhân.

Nếu một thử nghiệm không giúp người dùng ra quyết định tốt hơn, thu hẹp hoặc bỏ tính năng trước khi mở rộng bộ renderer. Chưa tự động merge, deploy, gửi phản hồi cho agent khác hay thực thi mã do AI cung cấp ở bất kỳ mốc nào trong kế hoạch này.
