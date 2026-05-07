# Rules – Rails – Ritual
**StockFund AI | Nguyễn Quốc Nam — 2A202600201**

> Workshop 1 Output — Risk được chọn: **AI đưa ra nhận định tài chính sai (Hallucination) dẫn đến nhà đầu tư ra quyết định thua lỗ**

---

## R1 — RULES (4 quy tắc cứng)

**Rule 1 — CẤM cụ thể:**
> NGHIÊM CẤM deploy bất kỳ prompt hoặc feature phân tích tài chính nào lên production mà không có Citation (số trang PDF gốc). Cấm dùng Claude/Gemini ở chế độ "free-form" không có schema output cố định khi output hiển thị trực tiếp cho user.

**Rule 2 — ALLOWED alternative:**
> Mọi output AI phân tích tài chính PHẢI đi qua **Structured Output Schema** (JSON với field: `claim`, `source_page`, `confidence_score`). Dùng Gemini 1.5 Pro hoặc Claude 3.5 Sonnet — cả hai đều hỗ trợ structured output, chi phí ~$0.01–$0.05/request.

**Rule 3 — Hậu quả vi phạm:**
> Nếu engineer/product push feature phân tích không có citation lên staging/production:
> - Lần 1: Founder talk trực tiếp trong 24h + revert feature ngay lập tức
> - Lần 2: Let go — không thương lượng. Sai lầm này có thể giết toàn bộ startup (legal liability + trust)

**Rule 4 — Update mechanism:**
> Mọi thay đổi về prompt template hoặc output schema phải được log tại Notion `/StockFund-AI/Compliance/AI-Output-Rules` với timestamp + người duyệt (founder). Review định kỳ: đầu mỗi tháng.

---

## R2 — RAILS (2 công cụ tự động chặn risk)

### Rail #1 — Helicone (AI Observability & Monitoring)
**Mục đích:** Log toàn bộ request/response của Gemini/Claude API. Alert ngay khi output không có `source_page` field hoặc `confidence_score < 0.6`.

| Thông số | Chi tiết |
|:---------|:---------|
| Tool | Helicone.ai |
| Tích hợp | Thêm 1 dòng proxy vào API call — 15 phút setup |
| Alert rule | Nếu `source_page = null` → gửi Slack alert ngay lập tức |
| Chi phí | **$0/tháng** (Free tier: 100K requests/tháng — đủ cho MVP) |

### Rail #2 — Output Validation Middleware (tự build, ~1 ngày)
**Mục đích:** Tầng middleware chặn response từ AI trước khi gửi về frontend. Nếu JSON output thiếu field bắt buộc → trả về error message chuẩn thay vì hallucination.

| Thông số | Chi tiết |
|:---------|:---------|
| Stack | Python FastAPI middleware function |
| Logic | `if not response.get("source_page"): raise ValidationError` |
| Fallback UX | Hiện thông báo: "Không tìm thấy nguồn dữ liệu — vui lòng thử lại hoặc kiểm tra PDF gốc" |
| Chi phí | **$0/tháng** (internal code, không cần third-party) |

**Tổng cost Rails: $0/tháng** ✅ (dưới ngưỡng $500/tháng)

---

## R3 — RITUAL (Hàng tuần)

### Ritual: "Monday Morning AI Audit" — 15 phút mỗi thứ Hai
**Thời điểm:** 9:00–9:15 sáng thứ Hai (trước standup)

**Checklist 3 bước:**
1. Mở Helicone dashboard → kiểm tra tỉ lệ output có `source_page` trong 7 ngày qua (target: 100%)
2. Pick ngẫu nhiên 3 phân tích từ tuần trước → đọc lại output + mở PDF gốc → verify số trang có khớp không
3. Nếu phát hiện lỗi → log vào Notion `/Bugs/AI-Citation-Issues` + fix trong ngày hôm đó

**1 câu hỏi founder hỏi customer (mỗi tuần):**
> *"Tuần này bạn có nhận ra lúc nào mà kết quả phân tích của StockFund AI trông không đáng tin không? Điều gì khiến bạn nghi ngờ?"*

**1 câu hỏi founder hỏi team:**
> *"Tuần này AI có tự bịa ra bất kỳ con số nào mà không có nguồn từ PDF không? Mình đã xem log chưa?"*

---

## Self-check

| Tiêu chí | Kết quả |
|:---------|:--------|
| Tổng cost Rails < $500/tháng? | ✅ $0/tháng |
| Ritual có implement được trong 1 tuần? | ✅ Chỉ cần setup Helicone (15 phút) + viết middleware (1 ngày) |
| Rules đủ rõ để founder mệt vẫn áp dụng được? | ✅ Rule 3 đặc biệt không cần suy nghĩ |

---

> **Tóm lại:** Risk lớn nhất của StockFund AI không phải là AI ngu — mà là AI tự tin nói sai. Citation là Rails đầu tiên, và Monday Morning Audit là Ritual bảo vệ trust — thứ duy nhất startup fintech không thể mua lại được.