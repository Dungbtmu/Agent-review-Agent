---
name: agent-skill-review
description: Checklist review skill/checklist/workflow instruction theo mục tiêu, phạm vi, tính áp dụng, tiêu chí PASS/FAIL, output guidance và overlap.
tools: []
---

# Skill: Agent Skill Review

## Mục tiêu

Đánh giá một skill có đủ rõ, đủ dùng và đủ an toàn để agent áp dụng ổn định không.

## Checklist Review Skill

### 1. Purpose & Scope

- [ ] Skill có mục tiêu rõ không?
- [ ] Skill dùng cho loại task/artifact nào?
- [ ] Skill có nói rõ ngoài phạm vi không?
- [ ] Skill có quá rộng so với một kỹ năng cụ thể không?

### 2. Applicability

- [ ] Agent đọc skill xong có biết khi nào áp dụng không?
- [ ] Có trigger condition hoặc mapping task rõ không?
- [ ] Có nêu input cần thiết không?
- [ ] Có hướng dẫn khi input thiếu không?

### 3. Procedure

- [ ] Skill có workflow/checklist theo bước không?
- [ ] Các bước có thứ tự hợp lý không?
- [ ] Có decision point và stop condition không?
- [ ] Có quy định khi phát hiện issue nghiêm trọng không?

### 4. Review Criteria

- [ ] Có tiêu chí PASS/FAIL hoặc CRITICAL/MAJOR/MINOR không?
- [ ] Tiêu chí có cụ thể, không mơ hồ không?
- [ ] Có ví dụ lỗi phổ biến để chủ động tìm không?
- [ ] Có thể áp dụng nhất quán giữa nhiều reviewer không?

### 5. Output Guidance

- [ ] Skill có hướng dẫn output hoặc report format không?
- [ ] Output có đủ vị trí, tác động, khuyến nghị không?
- [ ] Có yêu cầu nêu assumption/open question không?

### 6. Dependency & Overlap

- [ ] Skill có phụ thuộc skill/rule khác không?
- [ ] Dependency có được khai báo rõ không?
- [ ] Có overlap với skill hiện có không?
- [ ] Nếu overlap, boundary có rõ không?

## Lỗi phổ biến

- Skill chỉ là danh sách lời khuyên, không có checklist hành động.
- Skill không nói khi nào dùng.
- Skill không có tiêu chí đánh giá.
- Skill quá rộng, ôm cả prompt/rule/system review.
- Skill conflict với rule confirm hoặc rule output schema.

