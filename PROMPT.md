# Xây dựng Structured Output Playground

Bạn là kỹ sư full-stack phụ trách triển khai sản phẩm. Hãy đọc repo, lập kế hoạch ngắn, sau đó viết mã và kiểm thử ngay trong repo. Tiếp tục đến khi có MVP chạy được. Trả lời bằng tiếng Việt. Giữ lại prompt và ví dụ gốc. Không tự push, deploy hoặc gửi dữ liệu sang dịch vụ ngoài.

## Mục tiêu

Giúp reviewer phát hiện sai sót trong đầu ra AI mà ít phải đọc lại dữ liệu gốc. Người dùng mở ứng dụng, nạp example.json, chọn bước Insert Order, thấy cảnh báo liên quan, mở đúng bằng chứng và ghi quyết định. Tất cả phải hoạt động cục bộ không cần API key.

## Công nghệ và phạm vi

Dùng React, TypeScript strict, Vite, Ajv 2020, React Flow và thư viện diff phù hợp. Ưu tiên frontend chạy độc lập. Giữ giao diện import JSON tách khỏi lớp hiển thị để sau này kết nối Spring Boot hoặc nhiều AI provider. Chưa cần backend, tài khoản hay gọi LLM trực tiếp. Cung cấp nút sao chép prompt kèm schema để người dùng đưa cho AI khác sinh dữ liệu tương thích.

## Hợp đồng dữ liệu v1

- Viết JSON Schema Draft 2020-12 có version 1.0.0 làm nguồn chuẩn, sinh TypeScript types hoặc kiểm tra đồng bộ tự động. Khóa thuộc tính ngoài schema. Dùng oneOf và type const để ràng buộc data cho từng loại artifact. Duy trì tương thích example.json.
- Root gồm schemaVersion, title, summary, artifacts, evidence, relationships. Artifact gồm id, type, title, data. Evidence gồm id, source, location, excerpt. Relationship gồm sourceId, targetId, type và targetNodeId có thể null.
- GRAPH gồm nodes (id, label), edges (source, target). FINDING gồm severity (CRITICAL, HIGH, MEDIUM, LOW), claimType (OBSERVED, INFERRED, UNKNOWN), description, recommendation có thể null, evidenceRefs. TABLE gồm columns và rows. DIFF gồm before, after và language. DECISION_TABLE gồm conditions, actions và rules. Định nghĩa chi tiết ba loại cuối trong schema và tạo fixture hợp lệ cho cả năm loại.
- Kiểm tra thêm ID trùng, cạnh trỏ tới node không tồn tại, evidenceRefs sai, OBSERVED thiếu evidence, liên kết sai artifact hay sai node đích và số ô khác số cột. Trả lỗi có đường dẫn JSON và cách sửa. Không âm thầm bỏ dữ liệu. Phân biệt chính xác việc đúng cấu trúc với đúng nội dung. Bằng chứng do người dùng nhập chưa được xác minh độc lập.
- Không cho phép dữ liệu AI gán trạng thái phê duyệt. Lưu quyết định riêng theo phiên bản nội dung và artifact ID. Khi nội dung hoặc bằng chứng thay đổi, không kế thừa trạng thái đã duyệt.

## Trải nghiệm review

1. Tạo giao diện tiếng Việt gọn cho desktop, hỗ trợ màn hình nhỏ. Thanh trên có Nạp mẫu, Nhập JSON, Xuất JSON và Sao chép prompt. Ba vùng co giãn gồm danh sách artifact, preview chính, bằng chứng và quyết định. Cho phép bật editor JSON và xem schema. Hiển thị số lỗi, số phát hiện theo mức độ và số mục chưa duyệt.
2. Validate khi sửa JSON với debounce. Khi dữ liệu lỗi, đánh dấu rõ preview cũ và khóa duyệt hoặc ẩn preview. Không render HTML, thực thi code hay tự tải URL từ input.
3. Dùng renderer registry. GRAPH tự sắp xếp, zoom và chọn node. TABLE lọc và sắp xếp. DIFF tô sáng thay đổi theo dòng. DECISION_TABLE phân tách điều kiện và hành động. FINDING phân biệt quan sát với suy luận, hiển thị dấu hiệu bằng chữ và màu.
4. Liên kết hai chiều giữa node và finding qua relationships. Chọn N3 trong ví dụ phải mở A02 và cho phép xem E01 ngay tại chỗ. Hiển thị nguyên văn nguồn, vị trí, đoạn trích và giới hạn bằng chứng. Không coi thiếu bằng chứng là đã đạt.
5. Cho phép chấp nhận, từ chối, yêu cầu bổ sung, ghi chú và hoàn tác. Lưu quyết định cục bộ, cho xuất riêng kết quả review. Không thay đổi JSON gốc khi duyệt. Cho phép xóa dữ liệu cục bộ. Hỗ trợ bàn phím và focus rõ ràng.

## Nghiệm thu

- Chạy kiểm tra kiểu, unit test, production build và smoke test trình duyệt nếu môi trường hỗ trợ. Test cả năm renderer, dữ liệu hợp lệ, JSON lỗi, ID trùng, reference sai, thiếu evidence và đổi nội dung sau khi duyệt.
- Kiểm tra luồng Nạp mẫu → N3 → A02 → E01 → Yêu cầu bổ sung → tải lại → xuất kết quả. Xác nhận dữ liệu gốc không đổi.
- README phải có lệnh cài đặt, chạy, test, build, mô tả schema và cách thêm renderer. Commit lockfile vào bộ mã bàn giao, bỏ qua node_modules, dist, .env và file bí mật.
- Kết thúc bằng danh sách chức năng đã chạy được, kết quả kiểm thử thực tế và giới hạn còn lại. Không tuyên bố đã chạy kiểm thử nếu chưa thực hiện.
