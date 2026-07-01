# Bricky — Growth & Retention Analytics

Bộ dashboard tĩnh (HTML thuần, không cần build) để phân tích **tăng trưởng & giữ chân người dùng** của app Bricky theo mô hình 7-state (New · Current · Reactivated · Resurrected · At-risk WAU · At-risk MAU · Dormant) và các chỉ số CURR/NURR/RURR/SURR.

## Nội dung

| File | Mô tả |
|---|---|
| `growth-dashboard.html` | **Dashboard tương tác.** Đọc `data/*.json`, phân mỗi user mỗi ngày vào 1 trong 7 trạng thái, vẽ DAU + transition rates. |
| `Bricky-Growth-Model.html` | Tài liệu tĩnh giải thích **phương pháp luận**: state machine, cách tính từng chỉ số, quy trình đặt mục tiêu. Mở trực tiếp được, không cần server. |
| `data/users.json` | Danh sách user — `id`, `email`, `created_at`. |
| `data/daily_stats.json` | Hoạt động theo ngày — `user_id`, `date`, `sentence_count`. |

## Yêu cầu

Chỉ cần **Python 3** (hoặc bất kỳ static file server nào). Không cần Node, không cần cài dependency.

## Cách chạy

`growth-dashboard.html` dùng `fetch()` để tải `data/`, nên **không mở được bằng `file://`** (trình duyệt chặn CORS). Phải phục vụ qua HTTP:

```bash
cd bricky-phantich
python3 -m http.server 8000
```

Rồi mở trình duyệt:

- Dashboard: <http://localhost:8000/growth-dashboard.html>
- Tài liệu mô hình: <http://localhost:8000/Bricky-Growth-Model.html>

> `Bricky-Growth-Model.html` không đọc data nên có thể double-click mở trực tiếp cũng được. Riêng `growth-dashboard.html` **bắt buộc** qua server.

### Thay thế (không có Python)

```bash
npx serve .        # Node
php -S localhost:8000   # PHP
```

## Cập nhật dữ liệu

Thay thế 2 file trong `data/` bằng dữ liệu export mới (giữ nguyên schema bên dưới) rồi refresh trang.

**`users.json`** — mảng object:
```json
{ "id": 1, "email": "test@gmail.com", "created_at": "2026-03-26 07:16:10.173000" }
```

**`daily_stats.json`** — mảng object (`sentence_count` là số câu làm trong ngày, chấp nhận string hoặc number):
```json
{ "user_id": 1, "date": "2026-03-27", "sentence_count": "25" }
```

Lưu ý:
- `date` dạng `YYYY-MM-DD`.
- Row trong `daily_stats.json` thuộc `user_id` không có trong `users.json` sẽ bị **bỏ qua** (dashboard báo số row bị skip).
- User không có row active nào được tính là *never active*.

## Ngưỡng phân trạng thái

Dựa trên khoảng cách (gap) giữa 2 ngày active liên tiếp:

- **1–6 ngày** → Current / At-risk WAU
- **7–29 ngày** → Reactivated / At-risk MAU
- **≥30 ngày** → Resurrected / Dormant
