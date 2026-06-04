# Handoff Export Policy

Rule này quy định cách Agent Review Agent export review report sang target agent system.

## Mục tiêu

Cho phép target agent, ví dụ `ba-agent`, nhận report từ Agent Review Agent qua một inbox cố định để target agent tự đọc và sửa theo handoff contract.

## Điều Kiện Được Export

Chỉ export report khi thỏa đủ các điều kiện:

- User yêu cầu review một target agent system cụ thể.
- Review report có section `## Fix Handoff For Target Agent`.
- Target agent system có inbox nhận report, mặc định là `.claude/input/review-reports/`.
- Report có tên file rõ ràng và không ghi đè report cũ.

Nếu thiếu `Fix Handoff For Target Agent`, chỉ trả report trong chat hoặc lưu ở `output/`, không export sang target agent.

## Target Inbox

Với `ba-agent`, target inbox mặc định:

```text
/Users/buidung/Documents/workspace/aeh/eduecosystem/ba-agent/.claude/input/review-reports/
```

Sử dụng absolute path khi ghi file để tránh phụ thuộc vào working directory.

Nếu target inbox chưa tồn tại:

- Được tạo folder inbox nếu user đã yêu cầu export report.
- Không tạo folder khác ngoài inbox.

## Cách Export

Sau khi report hoàn chỉnh và đã qua quality gate:

1. Xác định tên file theo naming convention — kiểm tra inbox có file cùng tên chưa; nếu có, tăng `v[N]`.
2. **Dùng Write tool** ghi toàn bộ nội dung review report (bao gồm `## Fix Handoff For Target Agent` và `## Handoff Export Metadata`) vào đường dẫn đầy đủ.
3. Thông báo cho user: "Đã export report tại `[path]`. Dùng `ba-agent-fix-agent` để apply."

## Naming

Tên report export nên theo format:

```text
[target-agent-system]-[review-type]-review-v[N].md
```

Ví dụ:

```text
ba-agent-system-review-v1.md
ba-agent-system-review-v2.md
```

Không ghi đè file cũ. Nếu file đã tồn tại, tăng `v[N]`.

## Không Được Làm

- Không sửa file của target agent.
- Không tự gọi target fix agent.
- Không xóa hoặc ghi đè report cũ.
- Không export report nếu chỉ có findings chung chung mà không có `Fix Handoff For Target Agent`.
- Không export sang path ngoài target inbox.

## Metadata Bắt Buộc

Khi export, report phải có section:

```md
## Handoff Export Metadata
```

Trong đó ghi:

- Export enabled.
- Target agent system.
- Target inbox.
- Exported report file.
- Overwrite existing report = No.
- Next step for target agent.

## Next Step Prompt

Với `ba-agent`, next step nên ghi:

```text
Dùng ba-agent-fix-agent đọc .claude/input/review-reports/[report-file] và sửa theo Fix Handoff For Target Agent.
```
