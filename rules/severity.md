# Severity Rule

Mọi finding phải được phân loại theo `CRITICAL`, `MAJOR`, hoặc `MINOR`.

## CRITICAL

Vấn đề khiến agent không nên đưa vào vận hành.

Ví dụ:

- Scope mơ hồ đến mức agent có thể làm sai loại việc.
- Prompt cho phép tự sửa/xóa/cập nhật hệ thống khi chưa confirm.
- Thiếu output schema cho tác vụ review/approval quan trọng.
- Conflict trực tiếp với rule bắt buộc.
- Mapping skill/rule critical bị thiếu.

## MAJOR

Vấn đề ảnh hưởng đáng kể đến chất lượng hoặc tính ổn định, nên sửa trước khi dùng rộng.

Ví dụ:

- Thiếu stop condition rõ.
- Thiếu hướng dẫn xử lý input thiếu.
- Output schema có nhưng chưa đủ actionable.
- Overlap với agent khác nhưng có thể xử lý bằng boundary rõ hơn.
- Severity rule chưa đủ chi tiết.

## MINOR

Vấn đề cải thiện chất lượng, không chặn vận hành.

Ví dụ:

- Wording dài hoặc lặp.
- Tên section chưa nhất quán.
- Thiếu ví dụ minh họa.
- Có thuật ngữ nên chuẩn hóa.

## Verdict

- `READY`: Không có CRITICAL, MAJOR không đáng kể hoặc đã có workaround rõ.
- `NEEDS FIX`: Có MAJOR cần sửa hoặc nhiều MINOR tích tụ.
- `BLOCKED`: Có CRITICAL hoặc thiếu input critical khiến không thể review kết luận.

