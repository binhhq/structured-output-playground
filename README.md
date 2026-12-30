# Structured Output Playground

**Giúp người kiểm tra kết quả AI tìm đúng chỗ cần xem, đối chiếu bằng chứng và quyết định nhanh hơn mà vẫn phát hiện được lỗi quan trọng.**

Ví dụ, một agent cảnh báo “retry tạo lệnh trùng”. Người review chọn bước ghi lệnh trên sơ đồ, đọc đoạn mã liên quan và thấy chưa có dữ liệu về ràng buộc duy nhất trong database. Họ có thể yêu cầu một phép thử cụ thể thay vì phải đọc lại toàn bộ báo cáo hoặc tin ngay vào cảnh báo.

**Trạng thái** — Repo chứa đặc tả sản phẩm, hợp đồng dữ liệu v1, ví dụ và hướng dẫn triển khai. Ứng dụng chưa được xây dựng. Ví dụ sử dụng dữ liệu giả lập.

## Bắt đầu với Claude Code

Mở thư mục gốc của bản clone mới nhất trên nhánh main. Gửi yêu cầu sau.

> Đọc CLAUDE.md, PROMPT.md và các tài liệu được dẫn chiếu. Thực hiện toàn bộ M0 và M1 theo docs/ROADMAP.md trong repo này. Bắt đầu bằng luồng N3 → A02 → E01, sau đó hoàn thiện cả năm renderer. Viết code, chạy kiểm thử và build, cập nhật README và báo cáo tiêu chí nào còn thiếu. Dừng trước M2. Không push hay deploy.

## Bản đồ tài liệu

| Muốn biết | Đọc |
|---|---|
| Bài toán, người dùng và tầm nhìn nhiều công cụ | [Tầm nhìn sản phẩm](docs/VISION.md) |
| Người review thao tác thế nào, xử lý ngoại lệ ra sao | [Yêu cầu sản phẩm và UX](docs/PRODUCT.md) |
| Phân tách dữ liệu, kiểm chứng và quyết định | [Kiến trúc và hợp đồng](docs/ARCHITECTURE.md) |
| Xây phần nào trước, khi nào mở rộng | [Lộ trình và backlog](docs/ROADMAP.md) |
| Cách nghiệm thu và đo hiệu quả so với Markdown | [Kế hoạch đánh giá](docs/EVALUATION.md) |
| Giao việc cho agent | [CLAUDE.md](CLAUDE.md) và [prompt MVP gốc](PROMPT.md) |

## Dữ liệu để bắt đầu

- [Schema v1](schemas/result-v1.schema.json) quy định cấu trúc dữ liệu AI được phép tạo.
- [Ví dụ tối giản](example.json) liên kết một bước xử lý với cảnh báo và bằng chứng.
- [Ví dụ đầy đủ](examples/retry-review.json) bổ sung bảng, thay đổi mã và bảng quyết định.
- [Ca kiểm thử lỗi](examples/negative-cases.json) mô tả các phép biến đổi độc lập trên ví dụ đầy đủ. Mỗi phép biến đổi phải bị chặn đúng tầng.

Đây là repo công khai. Chỉ đưa dữ liệu giả lập vào ví dụ, ảnh chụp, log kiểm thử và báo cáo.
