---
name: agent-conflict-review
description: Checklist review conflict, overlap và dependency giữa agent, skill, rule và system mapping.
tools: []
---

# Skill: Agent Conflict Review

## Mục tiêu

Phát hiện mâu thuẫn, overlap scope, dependency thiếu và instruction precedence chưa rõ giữa nhiều artifact trong agent system.

## Khi Nào Dùng

Dùng skill này khi:

- Review nhiều artifact cùng lúc.
- Thêm agent/skill/rule mới vào hệ thống hiện có.
- Có dấu hiệu hai agent cùng xử lý một intent.
- Có rule và prompt đưa ra hướng dẫn trái nhau.
- Có skill dependency nhưng chưa khai báo rõ.

## Checklist Conflict

### 1. Scope Overlap

- [ ] Hai agent có cùng trách nhiệm chính không?
- [ ] Một agent có vừa generate vừa review/approve không?
- [ ] Skill mới có trùng checklist với skill cũ không?
- [ ] Rule mới có lặp hoặc phủ định rule cũ không?

### 2. Instruction Conflict

- [ ] Agent prompt có conflict với AGENTS.md không?
- [ ] Skill có conflict với rule không?
- [ ] Rule confirm có conflict với workflow proceed không?
- [ ] Output schema trong agent và rule có khác nhau không?

### 3. Dependency Gap

- [ ] Agent yêu cầu skill nhưng skill không tồn tại không?
- [ ] Skill yêu cầu rule nhưng rule không tồn tại không?
- [ ] AGENTS.md thiếu mapping cho artifact mới không?
- [ ] Có dependency vòng lặp không?

### 4. Precedence

- [ ] Khi conflict xảy ra, artifact nào thắng?
- [ ] Rule hệ thống có được ưu tiên hơn agent prompt không?
- [ ] Có ghi rõ fallback khi precedence chưa rõ không?

### 5. Intent Routing

- [ ] User prompt có thể kích hoạt nhầm nhiều agent không?
- [ ] Trigger condition có đủ phân biệt không?
- [ ] Có rule hỏi lại khi intent ambiguous không?

## Output Bổ Sung

Khi dùng skill này, report phải có thêm bảng:

```md
## Conflict Matrix

| Artifact A | Artifact B | Loại conflict | Mức độ | Khuyến nghị |
|---|---|---|---|---|
```

## Lỗi phổ biến

- Review agent có quyền tự sửa artifact, conflict với rule chỉ review.
- Post-check agent đánh giá nghiệp vụ, overlap với QA agent.
- Skill review prompt cũng review rule/system quá rộng.
- Mapping skill bắt buộc chỉ nằm trong agent prompt, không nằm trong AGENTS.md.

