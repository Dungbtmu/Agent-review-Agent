# Output Schema

Agent Review Agent phải trả về report theo cấu trúc sau.

```md
# Agent Review Report

## Review Metadata

| Hạng mục | Giá trị |
|---|---|
| Artifact được review | [Tên file / đường dẫn] |
| Loại artifact | Agent prompt / Skill / Rule / System / Multi-artifact |
| Review mode | Single reviewer / Multi-reviewer / Conflict review |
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
