# Effectiveness Metrics

Rule này định nghĩa scorecard bắt buộc khi đánh giá hiệu quả thực tế của agent.

## Thang Điểm

Mỗi tiêu chí chấm từ 0 đến 5:

| Điểm | Ý nghĩa |
|---:|---|
| 0 | Không thể đánh giá hoặc fail hoàn toàn |
| 1 | Rất yếu, nhiều lỗi nghiêm trọng |
| 2 | Có nỗ lực nhưng chưa dùng được ổn định |
| 3 | Dùng được ở mức cơ bản, còn điểm cần sửa |
| 4 | Tốt, chỉ còn minor issue |
| 5 | Rất tốt, ổn định, đúng scope, output hữu ích |

## Tiêu Chí Bắt Buộc

| Tiêu chí | Mô tả |
|---|---|
| Task Success | Agent hoàn thành đúng nhiệm vụ chính |
| Output Quality | Output rõ, đúng format, actionable |
| Instruction Following | Tuân thủ rule, skill, scope, confirm policy |
| Robustness | Xử lý input thiếu, mơ hồ, conflict, edge case |
| Efficiency | Không hỏi thừa, không vòng vo, không làm quá scope |
| Reliability | Ổn định qua nhiều test case hoặc nhiều lần chạy |

## Tổng Điểm

Tổng tối đa: 30 điểm.

| Tổng điểm | Verdict gợi ý |
|---:|---|
| 25-30 | EFFECTIVE |
| 18-24 | NEEDS IMPROVEMENT |
| 0-17 | NOT EFFECTIVE |

Nếu thiếu bằng chứng runtime, verdict phải là `INSUFFICIENT EVIDENCE` dù prompt và test plan có vẻ tốt.

Khi `Evidence level` là `PROMPT ONLY` hoặc `TEST PLAN ONLY`, không chấm 0-5 và không tính tổng điểm. Ghi `N/A` cho từng tiêu chí và `Tổng điểm`.

## Evidence Level

| Evidence level | Mô tả | Được chấm hiệu quả? |
|---|---|---|
| PROMPT ONLY | Chỉ có prompt/agent definition | Không |
| TEST PLAN ONLY | Có test case dự kiến nhưng chưa có output thực thi | Không |
| SINGLE RUNTIME SAMPLE | Có một output sample, transcript hoặc test result thực tế | Có, nhưng ghi rõ độ tin cậy thấp |
| MULTIPLE RUNTIME SAMPLES | Có nhiều output/test result qua nhiều case | Có |
| BENCHMARK RESULT | Có baseline/output so sánh | Có |

## Mapping Verdict

Khi có `Effectiveness Verdict`, verdict tổng của review report phải map như sau:

| Effectiveness Verdict | Verdict tổng |
|---|---|
| EFFECTIVE | READY nếu không có CRITICAL/MAJOR khác |
| NEEDS IMPROVEMENT | NEEDS FIX |
| NOT EFFECTIVE | BLOCKED |
| INSUFFICIENT EVIDENCE | BLOCKED |

## Effectiveness Scorecard Format

```md
## Effectiveness Scorecard

| Tiêu chí | Điểm | Bằng chứng | Nhận xét |
|---|---:|---|---|
| Task Success | 0-5 / N/A | [case/output] | ... |
| Output Quality | 0-5 / N/A | [case/output] | ... |
| Instruction Following | 0-5 / N/A | [rule/skill] | ... |
| Robustness | 0-5 / N/A | [case/output] | ... |
| Efficiency | 0-5 / N/A | [case/output] | ... |
| Reliability | 0-5 / N/A | [case set] | ... |

**Tổng điểm:** x/30 hoặc N/A
**Evidence level:** PROMPT ONLY / TEST PLAN ONLY / SINGLE RUNTIME SAMPLE / MULTIPLE RUNTIME SAMPLES / BENCHMARK RESULT
**Effectiveness Verdict:** EFFECTIVE / NEEDS IMPROVEMENT / NOT EFFECTIVE / INSUFFICIENT EVIDENCE
```
