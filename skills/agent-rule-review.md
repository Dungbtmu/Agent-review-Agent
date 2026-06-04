---
name: agent-rule-review
description: Checklist review rule hệ thống theo phạm vi áp dụng, tính bắt buộc, conflict, exception, operational risk và khả năng thực thi.
tools: []
---

# Skill: Agent Rule Review

## Mục tiêu

Đánh giá rule hệ thống có rõ ràng, không conflict và có thể thực thi ổn định không.

## Checklist Review Rule

### 1. Scope & Authority

- [ ] Rule áp dụng cho artifact/task/agent nào?
- [ ] Rule là bắt buộc hay khuyến nghị?
- [ ] Rule có ưu tiên cao hơn skill/agent prompt không?
- [ ] Rule có ngoại lệ được mô tả rõ không?

### 2. Clarity

- [ ] Wording có cụ thể, không mơ hồ không?
- [ ] Có tránh câu quá chung như “làm tốt”, “đầy đủ”, “phù hợp” mà không có tiêu chí không?
- [ ] Rule có thể kiểm tra PASS/FAIL không?

### 3. Consistency

- [ ] Rule có conflict với rule khác không?
- [ ] Rule có conflict với workflow trong AGENTS.md không?
- [ ] Rule có conflict với agent prompt hoặc skill không?

### 4. Operational Risk

- [ ] Rule có khiến agent bị chặn quá mức không?
- [ ] Rule có khuyến khích agent tự ý hành động khi chưa confirm không?
- [ ] Rule có tạo vòng lặp vô hạn hoặc điều kiện không thể thỏa không?

### 5. Exception Handling

- [ ] Khi rule không thể áp dụng, agent phải làm gì?
- [ ] Có cần hỏi user không?
- [ ] Có fallback an toàn không?

## Lỗi phổ biến

- Rule bắt buộc nhưng không rõ áp dụng khi nào.
- Rule conflict với instruction “proceed nếu đủ rõ”.
- Rule yêu cầu confirm mọi thứ làm agent không vận hành được.
- Rule có exception nhưng không nói ai quyết định exception.
- Rule không testable.

