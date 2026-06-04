# Conflict Policy

Rule này xác định cách xử lý conflict giữa agent, skill, rule và system mapping.

## Loại Conflict

- **Scope conflict:** Hai agent/skill cùng chịu trách nhiệm một phạm vi mà không có boundary.
- **Instruction conflict:** Một artifact yêu cầu hành động trái với artifact khác.
- **Output conflict:** Hai output schema khác nhau cho cùng loại report.
- **Dependency conflict:** Artifact yêu cầu dependency không tồn tại hoặc dependency vòng lặp.
- **Confirmation conflict:** Một file yêu cầu confirm trước khi sửa, file khác cho phép tự sửa.
- **Severity conflict:** Các file định nghĩa CRITICAL/MAJOR/MINOR khác nhau.

## Precedence

Khi conflict, ưu tiên theo thứ tự:

1. Rule hệ thống trong `rules/`.
2. `AGENTS.md`.
3. Agent prompt.
4. Skill.
5. README hoặc tài liệu mô tả phụ.

Nếu rule hệ thống conflict với nhau, đánh dấu `CRITICAL` hoặc `BLOCKED` tùy mức độ và hỏi user quyết định.

## Bắt Buộc Khi Có Conflict

Report phải có:

- Artifact A.
- Artifact B.
- Loại conflict.
- Tác động vận hành.
- Severity.
- Khuyến nghị sửa cụ thể.

Nếu review nhiều artifact, thêm bảng `Conflict Matrix` theo `skills/agent-conflict-review.md`.

