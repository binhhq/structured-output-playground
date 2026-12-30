# Nghiệm thu kỹ thuật và đánh giá workload

## Kiểm thử M0–M1

Mỗi hàng cần ghi kết quả đạt, lỗi hoặc chưa chạy kèm cách tái hiện. Chỉ đánh dấu đạt khi đã kiểm tra.

| Ca | Thao tác | Kết quả mong đợi |
|---|---|---|
| T01 | Nạp example.json. Chọn A01/N3, A02, E01 rồi quay lại | Đúng node, đúng dòng 42, nhãn suy luận và nguồn chưa xác minh. Chọn node khác không giữ chi tiết sai |
| T02 | Ghi NEEDS_INFO kèm lý do, reload, nạp lại mẫu và xuất | A02 còn lý do, A01 vẫn PENDING. Báo cáo tách khỏi JSON ban đầu |
| T03 | Thử từ chối không lý do, sau đó nhập lý do, đổi quyết định và undo | Không ghi quyết định thiếu lý do. Hoàn tác khôi phục trạng thái và ghi chú trước |
| T04 | Đổi excerpt của E01 rồi đổi lại. Thử chỉ định dạng lại JSON | Bản đổi excerpt không được kế thừa phê duyệt. Bản cũ khôi phục đúng. Định dạng lại không đổi phiên |
| T05 | Mở mẫu đầy đủ, lọc và sort TABLE, so DIFF, đọc rule R2 | Phân biệt 0, false, null. Có dòng thêm/xóa, R2 trả kết quả đã có. Export giữ dữ liệu gốc |
| T06 | Dán JSON thiếu dấu đóng rồi sửa liên tục | Lỗi cú pháp có vị trí, khóa quyết định khi lỗi hoặc đang kiểm tra. Chỉ draft cuối được dùng |
| T07 | Chạy các ca biến đổi bên dưới | Đúng tầng lỗi, mã lỗi và đường dẫn hữu ích. Không crash hay tự xóa trường lạ |
| T08 | Thêm graph thứ hai có cùng N3, thêm finding thứ hai tại A01/N3 | Không nối nhầm graph, cả hai finding đều truy cập được |
| T09 | Dán HTML có sự kiện và URL giả lập vào excerpt, bấm xem và sao chép prompt | Chỉ thấy văn bản, không chạy script hoặc tải URL. Clipboard không có nội dung riêng đang mở |
| T10 | Dữ liệu rỗng, vượt giới hạn, storage bị chặn, xóa phiên | Thông báo rõ tình trạng. Phiên tạm vẫn xuất được. Xóa có xác nhận và không khôi phục lại quyết định đã xóa |
| T11 | Chỉ dùng bàn phím, thử màn hình 390px và desktop | Hoàn thành luồng chính, focus không mất, không dùng màu làm tín hiệu duy nhất |
| T12 | Cài từ lockfile, typecheck, test, build và chạy bản build | Ghi lệnh, môi trường và kết quả. App hoạt động với tài nguyên cục bộ, không gửi dữ liệu ra ngoài |

### Cách dùng bộ ca lỗi

Bắt đầu mỗi ca bằng bản sao mới của [mẫu đầy đủ](../examples/retry-review.json). Áp dụng lần lượt các thao tác JSON Patch trong **một** phần tử của [negative-cases.json](../examples/negative-cases.json) rồi kiểm tra. Không áp dụng nối tiếp nhiều ca lên cùng một tài liệu. expectedError là mã chuẩn hóa của app, không phải chuỗi lỗi thô từ Ajv. Một ca có thể gây thêm lỗi khác. Kiểm tra có lỗi mong đợi ở đúng tầng.

## Đo sản phẩm có thực sự giảm việc review

**Giả thuyết** — Liên kết trực tiếp giữa nhận định và bằng chứng giảm thời gian tìm nguồn. Việc hiển thị khoảng trống và phản chứng giúp reviewer phát hiện kết luận sai mà vẫn có lựa chọn yêu cầu thêm thông tin.

### Thiết kế thí điểm sau M1

- Chuẩn bị 12–20 bài giả lập có độ khó tương đương, gồm ca đúng, sai tinh vi, thiếu bằng chứng, nguồn mâu thuẫn và lỗi nghiêm trọng bị bỏ sót. Có ít nhất hai người độc lập chốt đáp án và lý do trước thử nghiệm. Không đưa đáp án vào màn hình người tham gia.
- A là báo cáo Markdown. B là cùng nội dung trình bày trực quan. C có thêm liên kết bằng chứng, kiểm tra tự động và trạng thái quyết định. Cả ba có quyền truy cập cùng dữ liệu nguồn. Có thể dựng B thủ công cho thí điểm.
- Mời developer và QA làm thử, đảo thứ tự A/B/C giữa người tham gia và luân phiên bộ bài. Mỗi người chỉ gặp một phiên bản của từng bài. Tách thời gian làm quen. Không lấy thời gian render làm thời gian review.
- Ghi mã bài, nhóm vai trò, giao diện, thời điểm bắt đầu/kết thúc, quyết định, lỗi tìm thấy, số lần đổi cửa sổ và mức nỗ lực tự chấm 1–7. Cho phép bỏ cuộc, ghi riêng số bài chưa hoàn thành. Không ghi nội dung riêng hoặc tự gửi telemetry.

| Chỉ số | Cách tính và cách đọc |
|---|---|
| Thời gian ra quyết định | Trung vị và p90 từ mở bài tới chốt, tách theo độ khó. Báo cả tỷ lệ hoàn thành |
| Chi phí mỗi bài đúng | Tổng phút đã dùng của mọi bài, kể cả bài sai và bỏ dở, chia số bài hoàn thành đúng |
| Tỷ lệ phát hiện lỗi | Số lỗi chuẩn được phát hiện chia tổng lỗi chuẩn, tách riêng mức nghiêm trọng |
| Tỷ lệ chấp nhận sai | Số bài sai nhưng được chấp nhận chia số bài sai được giao. Báo riêng số bài chưa quyết định |
| Xử lý thiếu bằng chứng | Số lần yêu cầu đúng thông tin còn thiếu chia số bài có đáp án cần bổ sung |
| Gánh nặng review | So sánh số lần đổi cửa sổ và điểm nỗ lực tự chấm theo từng người, kèm ý kiến định tính |

Mẫu số bằng 0 thì ghi “không đủ dữ liệu”. Công bố số đếm cùng tỷ lệ. Đặt trước ngưỡng thí điểm, chẳng hạn giảm 25% chi phí mỗi bài đúng so với A, không tăng tỷ lệ chấp nhận sai và không bỏ lọt thêm lỗi nghiêm trọng. Đây là mục tiêu thử nghiệm, chưa có số liệu thực tế. Nếu kết quả ít mẫu hoặc trái chiều, kiểm tra từng ca và chạy lại trước khi kết luận. Không dùng pilot nhỏ làm căn cứ tự động phê duyệt.
