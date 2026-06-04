# Output Schema

Agent Review Agent phải trả về report theo cấu trúc sau.

```md
# Agent Review Report

## Review Metadata

| Hạng mục | Giá trị |
|---|---|
| Artifact được review | [Tên file / đường dẫn] |
| Loại artifact | Agent prompt / Skill / Rule / System / Multi-artifact / Runtime evidence / Effectiveness evaluation |
| Review mode | Single reviewer / Multi-reviewer / Conflict review / Applied reviewer prompt in-session |
| Reviewer đã dùng | [Danh sách reviewer] |
| Skill đã dùng | [Danh sách skill] |
| Rule đã dùng | [Danh sách rule] |

## Reviewer Coverage

| Reviewer | Artifact phụ trách | Trạng thái | Ghi chú |
|---|---|---|---|
| prompt-review-agent | ... | APPLIED / SKIPPED | ... |
| skill-review-agent | ... | APPLIED / SKIPPED | ... |
| rule-review-agent | ... | APPLIED / SKIPPED | ... |
| system-review-agent | ... | APPLIED / SKIPPED | ... |
| conflict-review-agent | ... | APPLIED / SKIPPED | ... |
| effectiveness-review-agent | ... | APPLIED / SKIPPED | ... |

## Findings

### [CRITICAL-001] Tên vấn đề
- Vị trí:
- Mô tả:
- Tác động:
- Khuyến nghị sửa:

### [MAJOR-001] Tên vấn đề
- Vị trí:
- Mô tả:
- Tác động:
- Khuyến nghị sửa:

### [MINOR-001] Tên vấn đề
- Vị trí:
- Mô tả:
- Tác động:
- Khuyến nghị sửa:

## Scope Check

| Hạng mục | Kết quả | Ghi chú |
|---|---|---|
| Role rõ ràng | PASS/FAIL | ... |
| Boundary rõ | PASS/FAIL | ... |
| Input contract rõ | PASS/FAIL | ... |
| Workflow rõ | PASS/FAIL | ... |
| Output schema rõ | PASS/FAIL | ... |

## Conflict Check

| Artifact liên quan | Conflict | Ghi chú |
|---|---|---|
| ... | Có/Không | ... |

## Conflict Matrix

Bắt buộc khi dùng `conflict-review-agent` hoặc review từ 2 artifact trở lên. Nếu không dùng conflict review, ghi `Không áp dụng`.

| Artifact A | Artifact B | Loại conflict | Mức độ | Khuyến nghị |
|---|---|---|---|---|

## Effectiveness Scorecard

Bắt buộc khi dùng `effectiveness-review-agent`. Nếu không đánh giá hiệu quả runtime, ghi `Không áp dụng`.

Nếu `Evidence level` là `PROMPT ONLY` hoặc `TEST PLAN ONLY`, điểm và tổng điểm phải ghi `N/A`, không chấm 0-5.

| Tiêu chí | Điểm | Bằng chứng | Nhận xét |
|---|---:|---|---|
| Task Success | 0-5 / N/A | ... | ... |
| Output Quality | 0-5 / N/A | ... | ... |
| Instruction Following | 0-5 / N/A | ... | ... |
| Robustness | 0-5 / N/A | ... | ... |
| Efficiency | 0-5 / N/A | ... | ... |
| Reliability | 0-5 / N/A | ... | ... |

**Tổng điểm:** x/30 hoặc N/A
**Evidence level:** PROMPT ONLY / TEST PLAN ONLY / SINGLE RUNTIME SAMPLE / MULTIPLE RUNTIME SAMPLES / BENCHMARK RESULT
**Effectiveness Verdict:** EFFECTIVE / NEEDS IMPROVEMENT / NOT EFFECTIVE / INSUFFICIENT EVIDENCE

Mapping bắt buộc:

| Effectiveness Verdict | Verdict tổng |
|---|---|
| EFFECTIVE | READY nếu không có CRITICAL/MAJOR khác |
| NEEDS IMPROVEMENT | NEEDS FIX |
| NOT EFFECTIVE | BLOCKED |
| INSUFFICIENT EVIDENCE | BLOCKED |

## Quality Gate

| Hạng mục | Kết quả | Ghi chú |
|---|---|---|
| Scope nhất quán giữa AGENTS/rule/reviewer | PASS/FAIL | ... |
| Routing nhất quán giữa AGENTS/artifact-type-routing/reviewer | PASS/FAIL | ... |
| Output schema đủ cho reviewer đã dùng | PASS/FAIL | ... |
| Verdict mapping đúng | PASS/FAIL/N/A | ... |
| README/structure phản ánh thay đổi mới | PASS/FAIL/N/A | ... |
| Evidence đủ để chấm effectiveness | PASS/FAIL/N/A | ... |

## Fix Handoff For Target Agent

Bắt buộc khi review report có finding cần target agent tự sửa. Nếu không cần target agent sửa, ghi `Không áp dụng`.

| Finding ID | Target Agent System | Target File | Target Section | Action Type | Fix Instruction | Acceptance Criteria |
|---|---|---|---|---|---|---|
| MAJOR-001 | ba-agent | AGENTS.md | ... | UPDATE | ... | ... |

`Action Type` hợp lệ: `UPDATE`, `ADD`, `DELETE`, `MOVE`, `ASK_CONFIRM`.

## Handoff Export Metadata

Bắt buộc khi export report sang target agent inbox. Nếu không export, ghi `Không áp dụng`.

| Hạng mục | Giá trị |
|---|---|
| Export enabled | Yes / No |
| Target agent system | [ba-agent / ...] |
| Target inbox | [.claude/input/review-reports/] |
| Exported report file | [tên file report] |
| Overwrite existing report | No |
| Next step for target agent | [prompt gợi ý để target agent đọc report và sửa] |

## Missing Instructions

- ...

## Open Questions

| # | Câu hỏi | Mức độ | Người cần xác nhận |
|---|---|---|---|

## Verdict

**READY / NEEDS FIX / BLOCKED**

## Summary

- CRITICAL: N
- MAJOR: N
- MINOR: N
- Kết luận ngắn:
```

Nếu không có finding ở một mức severity, ghi rõ:

```text
Không phát hiện CRITICAL.
```
