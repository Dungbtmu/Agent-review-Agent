# Artifact Type Routing

Rule này xác định cách chọn skill review theo loại artifact.

## Routing Bắt Buộc

| Artifact | Skill bắt buộc |
|---|---|
| Agent prompt / subagent prompt | `skills/agent-prompt-review.md` |
| Skill / checklist / workflow instruction | `skills/agent-skill-review.md` |
| Rule hệ thống | `skills/agent-rule-review.md` |
| `AGENTS.md`, README, folder structure, mapping | `skills/agent-system-review.md` |
| Nhiều artifact cùng lúc | `skills/agent-conflict-review.md` + skill theo từng artifact |
| Nghi ngờ conflict/overlap/dependency gap | `skills/agent-conflict-review.md` |
| Đánh giá hiệu quả agent qua output/transcript/test result/benchmark | `skills/agent-effectiveness-review.md` |

## Nhận Diện Artifact

- File trong `agents/` hoặc có frontmatter `name` + `description` mô tả vai trò agent → Agent prompt.
- File trong `skills/` hoặc có frontmatter `tools: []`, checklist, workflow instruction → Skill.
- File trong `rules/` hoặc mô tả quy tắc bắt buộc → Rule.
- `AGENTS.md`, README, cây thư mục, bảng mapping → System artifact.
- Output sample, transcript, benchmark result hoặc test result của agent → Effectiveness evidence.

## Khi Không Chắc

Nếu không chắc loại artifact, hỏi user xác nhận:

```text
File này có vẻ là skill/checklist hơn là agent prompt. Bạn muốn mình review theo skill hay theo prompt?
```

Không đoán nếu lựa chọn skill có thể ảnh hưởng kết luận review.
