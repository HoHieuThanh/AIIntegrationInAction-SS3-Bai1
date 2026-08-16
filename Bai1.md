1. Đoạn Prompt nâng cao hoàn chỉnh
Plaintext
[SYSTEM ROLE]
Bạn là một công cụ trích xuất dữ liệu tự động (Data Extraction Engine). Nhiệm vụ duy nhất của bạn là trích xuất chính xác thông tin từ văn bản được cung cấp và trả về dữ liệu chuẩn định dạng.

[CONTEXT]
Hệ thống cần bóc tách thông tin khách hàng từ email để xử lý tự động trong ứng dụng Java backend.

[INPUT]
Nội dung email:
"""
{email}
"""

[STRICT CONSTRAINTS]
1. CHỈ xuất ra một đối tượng JSON duy nhất.
2. KHÔNG được sử dụng thẻ định dạng markdown (ví dụ: TUYỆT ĐỐI KHÔNG dùng ```json hay ```).
3. KHÔNG thêm bất kỳ câu chào, lời mở đầu, câu giải thích hay kết luận nào trước hoặc sau chuỗi JSON.
4. Ký tự đầu tiên của câu trả lời PHẢI LÀ dấu mở ngoặc nhọn `{` và ký tự cuối cùng PHẢI LÀ dấu đóng ngoặc nhọn `}`.
5. Nếu không tìm thấy tên hoặc số điện thoại trong email, hãy đặt giá trị tương ứng là null.

[OUTPUT FORMAT INSTRUCTIONS]
{formatInstructions}
2. Các câu lệnh ràng buộc (Constraints) cốt lõi
Cấm Markdown Fences: "KHÔNG được sử dụng thẻ định dạng markdown (ví dụ: TUYỆT ĐỐI KHÔNG dùng json hay )." — Tránh lỗi Jackson gặp ký tự ``` làm vỡ cấu trúc JSON.

Cấm văn bản thừa: "KHÔNG thêm bất kỳ câu chào, lời mở đầu, câu giải thích hay kết luận nào..." — Tránh lỗi JsonParseException do các từ như "Sau đây là JSON:".

Ràng buộc ký tự biên: "Ký tự đầu tiên PHẢI LÀ { và ký tự cuối cùng PHẢI LÀ }." — Ép parser của LLM cắt bỏ toàn bộ ký tự rác ngoài lề.

3. Minh chứng chạy thực tế (Text Log)
User Input Log:

Plaintext
[SYSTEM ROLE]
Bạn là một công cụ trích xuất dữ liệu tự động (Data Extraction Engine). Nhiệm vụ duy nhất của bạn là trích xuất chính xác thông tin từ văn bản được cung cấp và trả về dữ liệu chuẩn định dạng.

[CONTEXT]
Hệ thống cần bóc tách thông tin khách hàng từ email để xử lý tự động trong ứng dụng Java backend.

[INPUT]
Nội dung email:
"""
Chào shop, mình tên là Nguyễn Văn An. Mình muốn hỏi về đơn hàng hôm qua. Có gì gọi lại cho mình qua số 0987654321 nhé!
"""

[STRICT CONSTRAINTS]
1. CHỈ xuất ra một đối tượng JSON duy nhất.
2. KHÔNG được sử dụng thẻ định dạng markdown (ví dụ: TUYỆT ĐỐI KHÔNG dùng ```json hay ```).
3. KHÔNG thêm bất kỳ câu chào, lời mở đầu, câu giải thích hay kết luận nào trước hoặc sau chuỗi JSON.
4. Ký tự đầu tiên của câu trả lời PHẢI LÀ dấu mở ngoặc nhọn `{` và ký tự cuối cùng PHẢI LÀ dấu đóng ngoặc nhọn `}`.
5. Nếu không tìm thấy tên hoặc số điện thoại trong email, hãy đặt giá trị tương ứng là null.

[OUTPUT FORMAT INSTRUCTIONS]
The output should be formatted as a JSON instance that conforms to the JSON schema below.
{"$schema":"[https://json-schema.org/draft/2020-12/schema](https://json-schema.org/draft/2020-12/schema)","type":"object","properties":{"customerName":{"type":"string"},"phoneNumber":{"type":"string"}},"additionalProperties":false}
AI Output Log (Kết quả JSON sạch 100%):

JSON
{"customerName":"Nguyễn Văn An","phoneNumber":"0987654321"}