---
name: agent-system-review
description: Checklist review tổng thể agent system: AGENTS.md, folder structure, mapping agent/skill/rule, workflow, intent routing và version hygiene.
tools: []
---

# Skill: Agent System Review

## Mục tiêu

Đánh giá một agent system ở mức tổng thể để đảm bảo cấu trúc rõ, mapping đầy đủ, workflow vận hành được và không thiếu rule/skill quan trọng.

## Checklist Review System

### 1. Folder Structure

- [ ] Có entrypoint `AGENTS.md` hoặc tương đương không?
- [ ] Có tách `agents/`, `skills/`, `rules/`, `input/`, `output/` rõ không?
- [ ] File naming có nhất quán không?
- [ ] Có README mô tả mục tiêu và cách dùng không?

### 2. Agent Mapping

- [ ] Mỗi agent có file riêng không?
- [ ] `AGENTS.md` có mapping agent -> file -> trách nhiệm không?
- [ ] Trigger intent để gọi agent có rõ không?
- [ ] Có agent nào không được map hoặc map sai scope không?

### 3. Skill Mapping

- [ ] Skill bắt buộc theo task/agent có được khai báo không?
- [ ] Path skill có đúng không?
- [ ] Có skill nào orphan không được dùng không?
- [ ] Có task nào thiếu skill review/checklist không?

### 4. Rule Coverage

- [ ] Có rule persona không?
- [ ] Có rule severity không?
- [ ] Có output schema không?
- [ ] Có rule confirm/change control không?
- [ ] Có rule language/style nếu cần không?

### 5. Workflow & Routing

- [ ] Workflow tổng thể có rõ không?
- [ ] Có step review trước handoff/approve không?
- [ ] Có stop condition khi CRITICAL/BLOCKED không?
- [ ] Có tránh tự động chạy agent sai phạm vi không?

### 6. Version & Output Hygiene

- [ ] Output report lưu ở đâu?
- [ ] Có naming/version convention không?
- [ ] Có quy định không ghi đè bản cũ không?

## Lỗi phổ biến

- Có agent file nhưng không được khai báo trong AGENTS.md.
- Có skill bắt buộc trong agent prompt nhưng thiếu trong folder.
- Workflow nói chạy review nhưng không có review agent/skill.
- Output schema không thống nhất giữa rule và agent prompt.
- Không có rule confirm khi sửa hệ thống.

