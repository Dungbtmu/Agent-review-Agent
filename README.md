# Agent Review Agent System

Hệ thống này dùng để review chất lượng agent/prompt/skill/rule trước khi đưa vào một agent system chính, đồng thời đánh giá agent có hiệu quả thực tế không khi có runtime output, transcript, test result hoặc benchmark result.

Mục tiêu:

- Phát hiện prompt mơ hồ, scope quá rộng hoặc overlap với agent khác.
- Kiểm tra workflow, input handling, output schema và severity rules.
- Tìm conflict giữa agent, skill và rule.
- Đánh giá effectiveness của agent bằng evidence thực tế thay vì chỉ nhìn prompt.
- Đưa ra khuyến nghị sửa cụ thể, không tự rewrite khi chưa được yêu cầu.

## Cấu Trúc

```text
Agent Review Agent/
├── AGENTS.md
├── README.md
├── agents/
│   ├── agent-review-agent.md
│   ├── prompt-review-agent.md
│   ├── skill-review-agent.md
│   ├── rule-review-agent.md
│   ├── system-review-agent.md
│   ├── conflict-review-agent.md
│   └── effectiveness-review-agent.md
├── skills/
│   ├── agent-prompt-review.md
│   ├── agent-skill-review.md
│   ├── agent-rule-review.md
│   ├── agent-system-review.md
│   ├── agent-conflict-review.md
│   └── agent-effectiveness-review.md
├── rules/
│   ├── review-persona.md
│   ├── severity.md
│   ├── output-schema.md
│   ├── scope-boundary.md
│   ├── confirmation-policy.md
│   ├── artifact-type-routing.md
│   ├── conflict-policy.md
│   ├── language.md
│   ├── effectiveness-metrics.md
│   └── handoff-export-policy.md
├── input/
│   └── test-cases/
└── output/
```

## Cách Dùng

1. Đặt agent/prompt/skill/rule cần review vào `input/`.
2. Chạy Agent Review Agent với yêu cầu review rõ artifact.
3. Lưu review report vào `output/`.
4. Nếu report có CRITICAL, sửa artifact trước khi đưa vào hệ thống chính.

## Đánh Giá Hiệu Quả Agent

Để review một agent có hiệu quả không, chuẩn bị tối thiểu:

- Agent prompt hoặc mô tả agent cần đánh giá.
- Test case hoặc mục tiêu agent phải đạt.
- Runtime output, transcript, test result hoặc benchmark result.

Nếu chỉ có prompt hoặc chỉ có test case dự kiến, report phải kết luận `INSUFFICIENT EVIDENCE` và chỉ được đề xuất test plan/readiness improvement.

Test case mẫu nằm tại:

```text
input/test-cases/test-case-template.md
```

## Quy Ước Lưu Report

Report lưu tại `output/` theo format:

```text
output/[artifact-name]-review-v[N].md
```

Ví dụ:

```text
output/agent-review-agent-review-v1.md
output/ba-agent-system-review-v2.md
output/prompt-review-agent-conflict-review-v1.md
```

Không ghi đè version cũ. Nếu report mới cùng artifact, tăng `v[N]`.

## Export Report Sang Target Agent

Khi review một target agent system như `ba-agent`, Agent Review Agent có thể export report sang inbox của target agent nếu report có section:

```md
## Fix Handoff For Target Agent
```

Với `ba-agent`, inbox mặc định:

```text
../ba-agent/.claude/input/review-reports/
```

Agent Review Agent chỉ export/copy report. Nó không sửa `ba-agent` và không tự chạy `ba-agent-fix-agent`.

## Bộ Skill Review

| Skill | Dùng để review |
|---|---|
| `agent-prompt-review.md` | Agent/subagent prompt |
| `agent-skill-review.md` | Skill/checklist/workflow instruction |
| `agent-rule-review.md` | Rule hệ thống |
| `agent-system-review.md` | `AGENTS.md`, cấu trúc thư mục, mapping agent/skill/rule |
| `agent-conflict-review.md` | Conflict, overlap, dependency giữa nhiều artifact |
| `agent-effectiveness-review.md` | Hiệu quả thực tế của agent qua runtime output/transcript/test result |

## Bộ Agent Review

| Agent | Vai trò |
|---|---|
| `agent-review-agent.md` | Orchestrator chính, chọn reviewer và tổng hợp verdict |
| `prompt-review-agent.md` | Review agent/subagent prompt |
| `skill-review-agent.md` | Review skill/checklist/workflow instruction |
| `rule-review-agent.md` | Review rule hệ thống |
| `system-review-agent.md` | Review `AGENTS.md`, README, folder structure, mapping |
| `conflict-review-agent.md` | Review conflict, overlap, dependency giữa nhiều artifact |
| `effectiveness-review-agent.md` | Đánh giá agent có hiệu quả thực tế không |

## Bộ Rule

| Rule | Vai trò |
|---|---|
| `review-persona.md` | Persona và nguyên tắc reviewer độc lập |
| `severity.md` | Định nghĩa CRITICAL / MAJOR / MINOR và verdict |
| `output-schema.md` | Format review report |
| `scope-boundary.md` | Ranh giới in-scope/out-of-scope |
| `confirmation-policy.md` | Quy định khi nào phải hỏi user confirm |
| `artifact-type-routing.md` | Chọn skill theo loại artifact |
| `conflict-policy.md` | Precedence và xử lý conflict giữa artifact |
| `language.md` | Ngôn ngữ và style review report |
| `effectiveness-metrics.md` | Scorecard chấm hiệu quả runtime của agent |
| `handoff-export-policy.md` | Export report sang inbox của target agent |

## Trạng Thái

Phiên bản chuẩn hóa, tách skill review theo từng loại artifact.
