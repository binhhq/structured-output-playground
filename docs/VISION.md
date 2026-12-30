# Từ đọc câu trả lời đến kiểm soát công việc của AI

## Vấn đề gốc

Một developer giao ba việc cho AI gồm phân tích yêu cầu, sửa code và sinh test. Họ nhận lại ba kết quả có vẻ hợp lý. Thứ tốn thời gian nhất là lần theo một yêu cầu qua cả ba kết quả để biết code có thực hiện đúng và test có thực sự phát hiện khi code sai hay không. Nếu agent hiểu sai yêu cầu ngay từ đầu, cả ba báo cáo có thể nhất quán với nhau mà vẫn sai.

Khi có thêm agent, người review phải tìm kiếm nhiều hơn, chuyển cửa sổ thường xuyên hơn và dễ bỏ qua những phần không xuất hiện trong câu trả lời. Một bản tóm tắt ngắn có thể che mất chính ngoại lệ cần xem. Một sơ đồ đẹp có thể khiến giả thuyết trông như sự thật.

**Đích đến** là một nơi để con người kiểm tra công việc của nhiều AI. Mọi kết luận quan trọng cần cho biết nó dựa trên đâu, phạm vi đã kiểm tra, phần nào còn thiếu và quyết định nào đang chờ con người. Người review luôn có đường quay về dữ liệu gốc.

## Người dùng và quyết định

| Người dùng | Câu hỏi cần trả lời | Kết quả cần mang đi |
|---|---|---|
| Developer review thay đổi do AI sinh | Hành vi nào đổi, trường hợp nào có thể hỏng? | Vị trí cần sửa, phép thử tái hiện và quyết định |
| BA hoặc QA | Nhánh nghiệp vụ nào thiếu, test nào chưa bao phủ? | Bảng điều kiện và danh sách khoảng trống |
| Kiến trúc sư | Một thay đổi ảnh hưởng service và luồng dữ liệu nào? | Đồ thị phụ thuộc có nguồn, cạnh chưa xác minh |
| Người xử lý sự cố | Những gì thực sự xảy ra, nguyên nhân nào mới là giả thuyết? | Timeline, bằng chứng phản bác và bước điều tra tiếp |
| Người phụ trách nhiều agent | Việc gì cần mình can thiệp trước, còn việc nào chưa được kiểm tra? | Hàng đợi, lý do ưu tiên và lịch sử quyết định |

Khởi đầu với developer review luồng xử lý và rủi ro retry. Bài toán nhỏ này buộc sản phẩm giải quyết ba vấn đề khó cùng lúc gồm liên kết nhiều góc nhìn, bằng chứng chưa đủ và thay đổi sau khi đã duyệt.

## Một ngày sử dụng sản phẩm trong tương lai

1. Ba agent gửi phiên bản kết quả có định danh nguồn. Hệ thống giữ từng bản gốc, đối chiếu với lần review trước và đánh dấu những kết luận bị ảnh hưởng.
2. Reviewer thấy một thay đổi về retry có tác động cao, hai cảnh báo mô tả cùng hiện tượng và một nhánh yêu cầu chưa có test. Màn hình giải thích vì sao từng mục được đưa lên đầu.
3. Chọn thay đổi để xem đường đi từ yêu cầu đến bước ghi dữ liệu, diff, kết quả chạy test và bằng chứng phản bác. Hai cảnh báo được nhóm lại, vẫn giữ nguồn của từng agent.
4. Reviewer phát hiện test chỉ kiểm tra response, chưa đếm số bản ghi. Họ gửi lại yêu cầu bổ sung test và tiêu chí đạt, có gắn đúng phiên bản.
5. Khi có kết quả mới, hệ thống mở lại các quyết định bị ảnh hưởng. Những mục ít rủi ro vẫn được lấy mẫu để kiểm tra lỗi lọt.
6. Nhóm xem thời gian review và tỷ lệ lỗi lọt theo loại tác vụ. Các ca sai đã được xác minh trở thành bộ hồi quy sau khi loại thông tin nhạy cảm.

## Giá trị dùng chung giữa nhiều công cụ

| Năng lực tái sử dụng | Mỗi công cụ chuyên biệt vẫn sở hữu |
|---|---|
| Nhận, kiểm tra và quản lý phiên bản kết quả | Cách trích xuất dữ liệu từ nguồn của nó |
| Điều hướng giữa biểu đồ, bảng, diff và bằng chứng | Quy tắc nghiệp vụ và phép kiểm tra độc lập |
| Ghi quyết định, lý do, yêu cầu bổ sung | Ai đủ thẩm quyền duyệt và hậu quả của quyết định |
| Đo thời gian, lỗi bỏ sót, mức độ can thiệp | Bộ ca chuẩn và mức rủi ro chấp nhận được |

Ví dụ, công cụ phân tích sự cố và công cụ review PR dùng chung cơ chế mở bằng chứng. Công cụ thứ nhất đưa người dùng tới một khoảng thời gian trong log. Công cụ thứ hai đưa họ tới một dòng trong một phiên bản code cụ thể.

## Nguyên tắc đưa ra quyết định sản phẩm

- **Ưu tiên câu hỏi của người duyệt.** Chỉ thêm một biểu đồ khi có thể chỉ rõ nó giúp trả lời điều gì nhanh hoặc chính xác hơn.
- **Tách điều quan sát được khỏi suy luận.** Có đoạn trích chưa đồng nghĩa đoạn trích chứng minh kết luận. Hiển thị cả dữ kiện mâu thuẫn.
- **Cho phép kết luận “chưa đủ dữ liệu”.** Không ép reviewer chọn đúng hoặc sai. Không tự suy ra “an toàn” từ danh sách phát hiện rỗng.
- **Giữ quyền kiểm soát của con người.** Chấp nhận một nhận định trong công cụ không có hiệu lực merge, triển khai hay thực thi thay đổi.
- **Đo chất lượng trước khi giảm số mục phải xem.** Luôn có cách mở toàn bộ danh sách. Chỉ thử phân luồng tự động sau khi đo được lỗi bỏ sót.
- **Tránh phụ thuộc nhà cung cấp.** Một đối tượng hợp lệ phải xem được dù được tạo từ Claude, ChatGPT, chương trình xác định hay do người dùng nhập tay.

## Thước đo thành công

Đo số phút review cho mỗi tác vụ hoàn thành đúng, đồng thời theo dõi lỗi nghiêm trọng bị bỏ sót, quyết định sai và công sức người dùng tự đánh giá. Nếu thao tác nhanh hơn nhưng bỏ sót lỗi quan trọng hơn, giữ quy trình kiểm tra hiện tại và điều tra nguyên nhân. Xem [thiết kế thử nghiệm](EVALUATION.md).

Giai đoạn đầu không xây chatbot đa dụng, IDE mới, bộ điều phối agent hay hệ thống tự phê duyệt. Mốc để chuyển từ playground thành thư viện dùng chung là có ít nhất hai luồng thực tế dùng được cùng hợp đồng, cùng thao tác review và cùng phép đo.
