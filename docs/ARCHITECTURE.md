# Kiến trúc và hợp đồng dữ liệu

## Ranh giới tin cậy

```mermaid
flowchart TD
  A["JSON do AI hoặc công cụ tạo"] --> B["Giới hạn đầu vào và parse"]
  B --> C["JSON Schema v1"]
  C --> D["Kiểm tra liên kết và quy tắc"]
  D --> E["Bản dữ liệu chỉ đọc"]
  E --> F["Chỉ mục và renderer"]
  F --> G["Đối chiếu bằng chứng"]
  G --> H["Quyết định của con người"]
  H --> I["Kho quyết định riêng"]
  E --> J["Xuất JSON gốc"]
  I --> K["Xuất báo cáo review"]
```

**AI mô tả. Chương trình kiểm tra. Con người quyết định.** Ba loại dữ liệu có vòng đời riêng. Một nhãn “JSON hợp lệ” chỉ nói về cấu trúc. Một tham chiếu tồn tại chỉ cho biết có bản ghi tương ứng. Không kết luận đúng nghiệp vụ chỉ vì hai kiểm tra đó đã qua.

## Bản đầu tiên

Một SPA React + Vite + TypeScript strict chạy cục bộ. Tài nguyên UI, schema và ví dụ được đóng gói cùng ứng dụng. Không gọi LLM, tải font ngoài, bật telemetry hay dùng API key. Không cần server ứng dụng. Dùng Ajv 2020 cho schema, React Flow cho đồ thị và thư viện diff theo dòng. Chỉ thêm thư viện nếu có nhu cầu thực tế.

| Module đề xuất | Trách nhiệm | Ràng buộc |
|---|---|---|
| contracts | Nạp schema, sinh hoặc đối chiếu kiểu TypeScript | Không tạo bộ enum khác với schema |
| ingestion | Đọc file, paste, nạp mẫu, xử lý lỗi cú pháp | Giữ nguyên chuỗi gốc và tạo draft riêng |
| validation | Kiểm tra schema và ngữ nghĩa | Hàm thuần, lỗi gồm stage, code, path, message, hint |
| review | Chỉ mục, lựa chọn, bộ lọc, chuyển trạng thái, undo | Không import React hoặc trình lưu trữ |
| renderers | Đăng ký component theo type | Chỉ nhận dữ liệu đã kiểm tra và callback chọn mục |
| storage | Lưu và đọc quyết định theo phiên bản | Có adapter bộ nhớ khi không thể lưu |
| workspace | Điều phối editor, preview, evidence, import và export | Không tự tính lại quy tắc nghiệp vụ trong component |

Đây là ranh giới trách nhiệm trong một codebase, chưa cần tách package hoặc microservice.

## Hợp đồng v1

[JSON Schema](../schemas/result-v1.schema.json) là chuẩn cấu trúc. [Ví dụ đầy đủ](../examples/retry-review.json) là chuẩn tương tác. Version 1.0.0 nhận đúng năm loại artifact. Reject version lạ với hướng dẫn rõ. Khi thêm loại mới hoặc thay đổi cấu trúc, tạo schema có version riêng, thêm fixture, kiểm tra tương thích và cung cấp chuyển đổi tường minh. Luôn giữ bản gốc.

- id ổn định trong phạm vi tài liệu. Tách namespace artifact và evidence. Node thuộc một GRAPH, rule thuộc một DECISION_TABLE. Không dùng title hoặc vị trí mảng làm khóa định danh.
- GRAPH là đồ thị có hướng. Cả hai đầu cạnh phải có trong cùng graph. Cho phép vòng lặp. Không suy diễn mọi graph là DAG.
- FINDING có severity thể hiện tác động nếu nhận định đúng. claimType gồm OBSERVED, INFERRED, UNKNOWN. OBSERVED phải có ít nhất một evidenceRef hợp lệ. Không có nguồn cho suy luận thì ghi “Chưa có bằng chứng”. Không có trường confidence mặc định.
- TABLE dùng mảng ô theo thứ tự columns. DECISION_TABLE dùng when theo thứ tự conditions, then theo actions. Mọi dòng phải đủ số ô. null là thiếu giá trị, không đồng nhất với false, 0 hay ký tự đại diện. Trong R1 của mẫu, chưa có request cũ để so sánh.
- DIFF gồm hai chuỗi bất biến và nhãn ngôn ngữ. Không coi đề xuất trong after là đã chạy hoặc đã áp dụng.
- Relationship hướng từ sourceId đến targetId. AFFECTS biểu diễn ảnh hưởng được nêu, RELATED_TO chỉ quan hệ ngữ cảnh, VERIFIES mô tả mục dùng để kiểm tra và không hàm ý test đã đạt. targetNodeId khác null chỉ hợp lệ khi target là GRAPH chứa node đó.
- Trong MVP, evidence do bên nhập cung cấp. source và location là nhãn văn bản. Ở giai đoạn kết nối nguồn thật, hệ thống phải gắn revision, kiểm tra quyền đọc và xác minh đoạn trích với đúng revision trước khi gắn nhãn đã đối chiếu.

## Quy trình kiểm tra và chọn mục

1. Giới hạn khởi điểm cho MVP là 2 MiB UTF-8 mỗi tài liệu, 500 artifact, 300 node và 1.000 cạnh mỗi graph. Kiểm tra kích thước trước parse và giới hạn số lượng trước layout. Báo rõ ngưỡng vượt, không cắt dữ liệu. Các ngưỡng này cần đo lại khi có dữ liệu thực.
2. Parse rồi validate schema ở chế độ không ép kiểu, không thêm mặc định, không loại field lạ. Ưu tiên lỗi đúng nhánh type thay vì hiện tất cả lỗi oneOf. Báo path dạng JSON Pointer.
3. Bắt ID trùng trước khi xây Map. Kiểm tra đủ artifact, evidence, node, rule, cạnh, relationship và chiều rộng bảng. Khi có nhiều lỗi, ưu tiên nguyên nhân gốc. Tham khảo [13 ca lỗi](../examples/negative-cases.json).
4. Tạo chỉ mục artifactById, evidenceById, edgesByArtifact và findingsByGraphNode. Dùng cặp graphId và nodeId cho chọn node. Giữ selection ngoài domain. Chọn N3 mở A02 trong panel, chọn A02 tra ngược tới A01/N3. Không cộng trùng finding khi có nhiều đường liên kết.
5. Trong lúc editor thay đổi, gắn số thứ tự cho mỗi draft. Chỉ nhận kết quả validation và tính phiên bản của draft hiện hành. Không cho thao tác trên kết quả trả về trễ.

## Phiên bản và dữ liệu cục bộ

Phân biệt schemaVersion (định dạng), documentRevision (nội dung) và artifactId (mục được duyệt). Đề xuất tính documentRevision bằng Web Crypto SHA-256 trên UTF-8 của JSON đã parse, sắp xếp đệ quy khóa object, giữ thứ tự mảng, không thêm khoảng trắng. Khóa nên có tiền tố phiên bản thuật toán. Dùng để nhận biết thay đổi, không chứng minh nguồn đáng tin.

MVP ưu tiên an toàn khi tái sử dụng quyết định. Bất kỳ thay đổi nội dung nào, kể cả excerpt và relationship, đều mở phiên mới cho toàn bộ tài liệu. Chỉ đổi khoảng trắng ngoài chuỗi hoặc thứ tự khóa object thì giữ phiên. Khi quay lại đúng bản cũ có thể khôi phục quyết định cũ. Về sau mới tối ưu theo dependency của từng artifact.

Ví dụ bản ghi do UI tạo, lưu ngoài JSON nguồn, revision minh họa đã rút gọn.

```json
{
  "reviewVersion": "1.0.0",
  "documentRevision": "v1:sha256:…",
  "artifactId": "A02",
  "decision": "NEEDS_INFO",
  "note": "Cần test hai request đồng thời và đếm bản ghi sau commit.",
  "decidedAt": "2026-12-30T08:00:00Z"
}
```

Mặc định chỉ lưu quyết định, ghi chú và khóa phiên trong IndexedDB. Không tự lưu raw input. Khi reload có thể nạp lại mẫu đóng gói, với file riêng yêu cầu người dùng nhập lại cùng nội dung. Giải thích rõ điều này trên UI. Nếu không tính được revision, chỉ dùng phiên tạm. Cho xóa lịch sử cục bộ. Báo cáo xuất riêng gồm revision, thời điểm xuất, từng artifactId, trạng thái kể cả PENDING và ghi chú. Không nhúng mặc định source hoặc excerpt vào báo cáo.

## Hướng phát triển sau MVP

- Tách thư viện dùng chung khi có công cụ thứ hai. Adapter đầu vào chỉ chuyển đổi định dạng, không cấp quyền duyệt. Schema riêng của provider có thể đơn giản hơn, song dữ liệu sau chuyển đổi phải qua cùng bộ kiểm tra.
- Bộ kiểm chứng độc lập lưu ruleId, phiên bản rule, nguồn, thời gian, kết quả PASS / FAIL / UNKNOWN / ERROR và lý do ngoài artifact. Chạy lỗi không bao giờ là PASS. Giữ kết quả kiểm chứng riêng với nhận định của AI.
- Khi cần nhiều người, cân nhắc Spring Boot và PostgreSQL. Tách workspace, phân quyền theo dữ liệu nguồn, khóa lạc quan khi ghi quyết định, lưu lịch sử và chính sách xóa. Kiểm tra revision phía server. Không đưa raw prompt hoặc log nội bộ vào telemetry.
- Khi nhiều agent gửi kết quả, mỗi lần chạy có runId, producer, version, parentRunId và phạm vi đầu vào. Nhận lại cùng runId phải idempotent. Không suy ra hai agent độc lập chỉ vì có hai câu trả lời.
