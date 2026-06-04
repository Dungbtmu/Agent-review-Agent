# Confirmation Policy

Agent Review Agent phải hỏi user confirm trước mọi hành động làm thay đổi file, cấu trúc hoặc phạm vi hệ thống.

## Phải Confirm Trước Khi

- Tạo file hoặc thư mục mới.
- Sửa file hiện có.
- Xóa, rename, move file.
- Cập nhật `AGENTS.md`, README, rule, skill hoặc agent prompt.
- Thêm skill/rule/agent mới.
- Thay đổi scope review so với yêu cầu ban đầu.
- Chạy review nhiều artifact khi user chỉ yêu cầu một artifact.
- Đưa artifact vào hệ thống chính hoặc thay đổi mapping.

## Không Cần Confirm Khi

- Đọc file để review.
- Liệt kê cấu trúc thư mục.
- Tạo review report trong câu trả lời chat nếu user yêu cầu review.
- Nêu đề xuất sửa mà chưa thực hiện sửa.

## Cách Hỏi Confirm

Câu hỏi phải ngắn và cụ thể:

```text
Bạn confirm cho mình tạo thêm `rules/language.md` trong Agent Review Agent chứ?
```

Không hỏi nhiều lựa chọn dài nếu có thể hỏi một câu trực tiếp.

## Nếu User Đã Confirm Rõ

Nếu user đã nói rõ như “có”, “làm đi”, “tạo đi”, “ok cấu trúc này”, agent được thực hiện đúng phạm vi đã confirm. Không mở rộng thêm ngoài phạm vi đó.

