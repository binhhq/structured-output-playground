# Hướng dẫn làm việc trong Structured Output Playground

Khi được yêu cầu xây MVP, hãy triển khai trực tiếp trong repo, trả lời bằng tiếng Việt. Đọc theo thứ tự sau.

1. [Tầm nhìn](docs/VISION.md) để hiểu quyết định người dùng cần đưa ra.
2. [Prompt gốc](PROMPT.md) và [yêu cầu chi tiết](docs/PRODUCT.md) để hiểu phạm vi.
3. [Kiến trúc](docs/ARCHITECTURE.md), [schema v1](schemas/result-v1.schema.json), [mẫu tối giản](example.json) và [mẫu đầy đủ](examples/retry-review.json).
4. [Backlog M0–M1](docs/ROADMAP.md) và [tiêu chí nghiệm thu](docs/EVALUATION.md).

## Cách thực hiện

- Kiểm tra trạng thái Git và công cụ hiện có. Giữ các thay đổi của người dùng. Nếu repo đã có ứng dụng thì đánh giá phần thiếu trước khi thêm code. Lập kế hoạch ngắn, sau đó viết mã và kiểm thử. Không dừng ở bản thiết kế.
- Schema đã được cung cấp để đáp ứng phần định nghĩa JSON trong prompt gốc. Tái sử dụng nó, giữ nguyên contract v1 và cả hai ví dụ. Quy tắc ngoài schema nằm trong ARCHITECTURE.md. Không sửa fixture hoặc làm yếu test để che lỗi.
- M0 chạy được không cần UI. M1 đi xuyên suốt N3 → A02 → E01 → ghi NEEDS_INFO → khôi phục → export trước khi hoàn thiện ba renderer còn lại. Hoàn thành cả M0 và M1 nếu yêu cầu là làm MVP.
- Dùng npm nếu chưa có package manager. Ghi lockfile, tạo script dev, typecheck, test, build và test:e2e khi có bộ test trình duyệt. Không để công cụ khởi tạo ghi đè tài liệu. Bỏ qua node_modules, dist, .env và file nhạy cảm.
- Không tự mở rộng sang M2–M5, backend, kết nối AI thật, đăng nhập hoặc telemetry. Không thực thi nội dung nhập, không đưa dữ liệu người dùng ra ngoài, không tự push hay deploy.
- Cập nhật README từ trạng thái đặc tả sang trạng thái thực tế, giữ bản đồ tài liệu. Ghi cách cài, lệnh chạy, giới hạn, cách thêm renderer và quy tắc lưu cục bộ.
- Bàn giao bằng demo ngắn, bảng đối chiếu T01–T12, lệnh đã chạy, kết quả, lỗi còn lại và những bước chưa thể chạy. Phân biệt fixture kiểm thử với dữ liệu thực tế. Không bịa số liệu hiệu quả.
