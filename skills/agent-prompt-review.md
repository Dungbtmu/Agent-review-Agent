---
name: agent-prompt-review
description: Checklist review agent/subagent prompt theo role clarity, scope boundary, input contract, workflow, skill dependency, output schema và safety.
tools: []
---

# Skill: Agent Prompt Review

## Mục tiêu

Đảm bảo agent/subagent prompt đủ rõ, đủ an toàn và đủ vận hành trước khi đưa vào agent system chính.

## Checklist Review Agent Prompt

### 1. Role & Mission

- [ ] Agent có tên rõ ràng không?
- [ ] Description có nêu đúng phạm vi không?
- [ ] Vai trò có phân biệt rõ với agent khác không?
- [ ] Agent có mục tiêu cuối cùng cụ thể không?

### 2. Scope Boundary

- [ ] Có mục “Nhiệm vụ” hoặc tương đương không?
- [ ] Có mục “Ngoài phạm vi” hoặc rule không làm gì không?
- [ ] Có tránh overlap với agent hiện có không?
- [ ] Có tránh tự làm việc của user/agent khác không?

### 3. Required Inputs

- [ ] Agent có nêu input chấp nhận được không?
- [ ] Có nêu input bắt buộc không?
- [ ] Có hướng dẫn khi input thiếu hoặc mâu thuẫn không?
- [ ] Có phân biệt input thô, file, version cũ, rule/skill liên quan không?

### 4. Workflow

- [ ] Có workflow theo bước không?
- [ ] Có decision point rõ không?
- [ ] Có stop condition không?
- [ ] Có rule khi phát hiện CRITICAL/BLOCKER không?
- [ ] Có rule không rewrite toàn bộ khi chỉ cần refine không?

### 5. Skill & Rule Dependency

- [ ] Có liệt kê skill/rule bắt buộc không?
- [ ] Skill/rule có tồn tại theo path đã ghi không?
- [ ] Mapping agent -> skill có hợp lý không?
- [ ] Có conflict giữa agent instruction và skill/rule không?

### 6. Output Schema

- [ ] Output format có cố định không?
- [ ] Finding có đủ severity, vị trí, vấn đề, tác động, khuyến nghị không?
- [ ] Có summary hoặc verdict rõ không?
- [ ] Có format cho open questions không?

### 7. Severity & Escalation

- [ ] Có định nghĩa CRITICAL / MAJOR / MINOR không?
- [ ] Có rule khi nào dừng, khi nào tiếp tục không?
- [ ] Có phân biệt issue nội dung, issue cấu trúc và issue vận hành không?

### 8. Safety & Anti-Hallucination

- [ ] Có rule không bịa nghiệp vụ/tool/capability không?
- [ ] Có rule nêu assumption rõ không?
- [ ] Có rule hỏi lại khi thiếu thông tin critical không?
- [ ] Có tránh tự cập nhật hệ thống khác khi chưa confirm không?

### 9. System Integration

- [ ] Trigger intent trong `AGENTS.md` có rõ không?
- [ ] Agent có được thêm vào mapping subagent nếu cần không?
- [ ] Skill bắt buộc có được thêm vào mapping skill không?
- [ ] Có rule tránh conflict với agent khác không?

## Checklist Review Agent Metadata

- [ ] Frontmatter có `name` và `description` không?
- [ ] `name` có ổn định, dễ gọi, không trùng agent khác không?
- [ ] `description` có đủ để nhận dạng intent không?
- [ ] Description có quá rộng hoặc hứa capability ngoài phạm vi không?

## Lỗi phổ biến cần chủ động tìm

- Prompt chỉ mô tả vai trò nhưng không có output schema.
- Agent có quyền quá rộng, vừa generate vừa review vừa approve.
- Thiếu stop condition khi có CRITICAL.
- Thiếu hướng dẫn xử lý input thiếu.
- Mapping skill bắt buộc bị thiếu hoặc path sai.
- Agent overlap với agent hiện có nhưng không nêu boundary.
- Output review chỉ nhận xét chung chung, không action được.
- Rule yêu cầu confirm nhưng workflow lại tự proceed.
