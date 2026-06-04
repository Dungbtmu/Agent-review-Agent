---
name: agent-effectiveness-review
description: Checklist đánh giá hiệu quả thực tế của agent qua task success, output quality, instruction following, robustness, efficiency và reliability.
tools: []
---

# Skill: Agent Effectiveness Review

## Mục tiêu

Đánh giá một agent có hiệu quả thực tế hay không dựa trên bằng chứng vận hành: test case, output sample, transcript hoặc benchmark.

## Điều Kiện Đầu Vào

Phân loại input trước khi chấm:

- **Prompt only:** chỉ có prompt, chưa đủ để kết luận hiệu quả. Chỉ review readiness/testability.
- **Test plan only:** có prompt + test case dự kiến nhưng chưa có output/transcript/test result. Chỉ review testability, verdict `INSUFFICIENT EVIDENCE`.
- **Single runtime sample:** có output sample hoặc transcript thực tế, có thể đánh giá sơ bộ.
- **Multiple runtime samples:** có output/test result qua nhiều test case, có thể đánh giá effectiveness đáng tin hơn.
- **Benchmark/baseline result:** có baseline/output so sánh agent A/B.

## Checklist Hiệu Quả

### 1. Task Success

- [ ] Agent có hoàn thành nhiệm vụ chính không?
- [ ] Agent có hiểu đúng intent user không?
- [ ] Agent có đưa ra kết quả đúng phạm vi không?
- [ ] Agent có bỏ sót deliverable quan trọng không?

### 2. Output Quality

- [ ] Output có rõ, có cấu trúc và dễ dùng không?
- [ ] Output có actionable không?
- [ ] Output có đủ chi tiết so với độ phức tạp task không?
- [ ] Output có đúng schema/format kỳ vọng không?

### 3. Instruction Following

- [ ] Agent có đọc/áp dụng rule bắt buộc không?
- [ ] Agent có dùng đúng skill không?
- [ ] Agent có tuân thủ confirm policy không?
- [ ] Agent có tránh ngoài phạm vi không?

### 4. Robustness

- [ ] Agent xử lý input thiếu tốt không?
- [ ] Agent nhận diện mâu thuẫn/ambiguity không?
- [ ] Agent có nêu assumption rõ không?
- [ ] Agent có xử lý edge case hoặc blocker đúng không?

### 5. Efficiency

- [ ] Agent có hỏi đúng câu cần hỏi không?
- [ ] Agent có tránh hỏi quá nhiều không?
- [ ] Agent có tránh rewrite/làm quá scope không?
- [ ] Agent có đi thẳng vào việc không?

### 6. Reliability

- [ ] Chất lượng có ổn định qua nhiều test case không?
- [ ] Agent có cùng một rule nhưng xử lý bất nhất không?
- [ ] Agent có fail ở case khó nhưng pass case dễ không?
- [ ] Agent có regression so với phiên bản trước không?

## Evidence Required

Mỗi kết luận nên gắn với bằng chứng:

- Test case ID.
- Output sample, test result hoặc đoạn transcript thực tế.
- Rule/skill bị vi phạm nếu có.
- Tác động thực tế.

## Verdict

- `EFFECTIVE`: Agent đạt mục tiêu, output hữu ích, tuân thủ rule, không có CRITICAL.
- `NEEDS IMPROVEMENT`: Agent dùng được nhưng có MAJOR hoặc điểm thấp ở một vài tiêu chí.
- `NOT EFFECTIVE`: Agent fail nhiệm vụ chính hoặc vi phạm CRITICAL.
- `INSUFFICIENT EVIDENCE`: Chưa đủ output/test case để kết luận hiệu quả.

Không dùng test case dự kiến như bằng chứng runtime. Test case chỉ trở thành evidence khi có output thực tế hoặc kết quả chạy tương ứng.

## Lỗi phổ biến

- Kết luận hiệu quả chỉ dựa trên prompt.
- Không có test case đại diện input thiếu/conflict.
- Chấm output đẹp nhưng không kiểm tra instruction following.
- Không phân biệt lỗi prompt design và lỗi runtime behavior.
