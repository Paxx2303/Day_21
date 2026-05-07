# Risk Register V2 — StockFund AI (Comprehensive)
**Nguyễn Quốc Nam — 2A202600201**

> Lab Output — AI CRO Audit kết hợp với risk tự xác định
> 10+ risks toàn diện + mitigation plan đã được chọn
> Nguồn: Workshop 2 + AI CRO Audit Prompt + PRD Day 17 + Roadmap + Dependency Map

---

## Top 10 Risks — Tổng hợp

| # | Risk Name | Type | Score | Zone |
|:--|:----------|:-----|:-----:|:----:|
| 1 | AI Hallucination gây thua lỗ cho user | Customer-Facing AI | **20** | 🔴 KILL ZONE |
| 2 | Gemini API pricing tăng đột ngột | Vendor | **12** | 🟠 HIGH |
| 3 | PDF OCR accuracy thấp với BCTC tiếng Việt | Technical | **12** | 🟠 HIGH |
| 4 | UBCKNN yêu cầu giấy phép tư vấn đầu tư | Regulatory | **10** | 🟠 HIGH |
| 5 | Nguồn dữ liệu BCTC (CafeF/HOSE) block scraping | Vendor | **9** | 🟡 MEDIUM |
| 6 | Founder bandwidth / burnout | Founder | **9** | 🟡 MEDIUM |
| 7 | Willingness-to-pay thấp hơn giả định | Market | **8** | 🟡 MEDIUM |
| 8 | Competitor ra mắt tính năng tương tự trước | Competitive | **6** | 🟡 MEDIUM |
| 9 | Beta testers không đủ hoạt động để validate | Execution | **6** | 🟡 MEDIUM |
| 10 | Data breach — user tải lên BCTC nhạy cảm | Security | **6** | 🟡 MEDIUM |
| 11 | Google Gemini API downtime vào mùa BCTC | Vendor | **6** | 🟡 MEDIUM |
| 12 | Key employee (AI engineer) nghỉ việc | People | **4** | 🟢 LOW |

---

## Chi tiết Top 5 Risks (KILL ZONE + HIGH) — Với Mitigation Plan

---

### 🔴 Risk #1 — AI Hallucination (KILL ZONE | Score: 20)

**If–Then–Leading to:**
> **If** AI đưa ra nhận định tài chính sai (OCR lỗi, context lẫn giữa các PDF, model "sáng tác" số liệu),
> **Then** user đầu tư sai → thua lỗ → viral trên mạng xã hội + nguy cơ kiện tụng,
> **Leading to** mất 5–6 tháng runway (churn + legal cost + không acquire new users được)

| | Chi tiết |
|:-|:---------|
| **Likelihood** | 4/5 |
| **Impact** | 5/5 |

**3 Mitigation Plans — Đã chọn Plan A:**

| Plan | Mô tả | Chi phí | Thời gian |
|:-----|:------|:--------|:---------|
| **✅ Plan A (CHỌN)** | **Structured Output Schema + Citation bắt buộc:** Mọi claim phải kèm `source_page` + `confidence_score`. Output Validation Middleware chặn response không hợp lệ. Fallback UX rõ ràng khi không tìm thấy nguồn. | $0/tháng | 3–5 ngày |
| Plan B | Human-in-the-loop review: Mọi phân tích trước khi gửi user phải có 1 người review. | $0 thêm (founder time) | Ngay lập tức — nhưng không scalable |
| Plan C | Confidence threshold: Chỉ hiển thị kết quả khi AI score ≥ 0.8, còn lại hiện "Dữ liệu không đủ rõ". | $0/tháng | 2–3 ngày |

**Lý do chọn Plan A:** Scalable, $0 chi phí, trực tiếp giải quyết root cause (không phải giảm thiểu hậu quả). Đây đồng thời là core product differentiator (Traceable Source Mode).

---

### 🟠 Risk #2 — Gemini API Pricing Change (Score: 12)

**If–Then–Leading to:**
> **If** Google tăng giá Gemini 1.5 Pro gấp 3–5x,
> **Then** cost/report tăng từ $0.05 → $0.15–0.25, unit economics âm,
> **Leading to** mất 3–4 tháng runway để tìm và migrate sang model mới

| | Chi tiết |
|:-|:---------|
| **Likelihood** | 3/5 |
| **Impact** | 4/5 |

**3 Mitigation Plans — Đã chọn Plan A:**

| Plan | Mô tả | Chi phí | Thời gian |
|:-----|:------|:--------|:---------|
| **✅ Plan A (CHỌN)** | **Model-Agnostic Pipeline:** Ngay từ đầu build abstraction layer cho phép switch Gemini ↔ Claude ↔ GPT-4o trong 1 ngày. Prompt templates chuẩn hóa, output schema cố định. | $0 thêm | 5–7 ngày (build 1 lần) |
| Plan B | Negotiate Google Startup Credits: Apply Google for Startups cloud program → $200K credits | $0 | 2–4 tuần approval |
| Plan C | Chuyển sang Claude 3.5 Sonnet ngay: Rẻ hơn 60%, context 200K tokens đủ cho single-document | $0 thêm | 3–5 ngày migration |

**Lý do chọn Plan A:** Build 1 lần, bảo vệ vĩnh viễn, $0 chi phí. Plan B là optional upside nên thực hiện song song.

---

### 🟠 Risk #3 — PDF OCR Accuracy Thấp (Score: 12)

**If–Then–Leading to:**
> **If** PDF báo cáo tài chính tiếng Việt bị scan lỗi (OCR nhận nhầm số, bảng biểu bị vỡ format),
> **Then** AI extract số liệu sai → phân tích sai → Citation có nhưng số không khớp PDF gốc,
> **Leading to** mất 3–4 tháng runway do phải rebuild toàn bộ parsing pipeline + mất trust với beta users

| | Chi tiết |
|:-|:---------|
| **Likelihood** | 4/5 |
| **Impact** | 3/5 |

**3 Mitigation Plans — Đã chọn Plan A:**

| Plan | Mô tả | Chi phí | Thời gian |
|:-----|:------|:--------|:---------|
| **✅ Plan A (CHỌN)** | **Early Accuracy Test (20 reports trước khi commit):** Test PDF parser với 20 báo cáo đa ngành trong 2 tuần đầu. Nếu accuracy < 60% → thêm 1 tuần data cleaning pipeline trước khi đi tiếp. | $0 | 2 tuần đầu |
| Plan B | Dùng Google Document AI hoặc AWS Textract cho OCR: Accuracy cao hơn tự build, đặc biệt với bảng biểu phức tạp. | $50–150/tháng | 1 tuần integration |
| Plan C | Yêu cầu user upload BCTC từ nguồn chính thức HOSE/HNX (luôn có file text-layer, không phải scan): Loại bỏ OCR problem hoàn toàn. | $0 | 1 ngày (UX change) |

**Lý do chọn Plan A:** Phát hiện rủi ro sớm trước khi commit toàn bộ resource. Plan C là backup UX nếu Plan A fail.

---

### 🟠 Risk #4 — UBCKNN Regulatory (Score: 10)

**If–Then–Leading to:**
> **If** UBCKNN ra công văn mới yêu cầu giấy phép "tư vấn đầu tư chứng khoán" cho AI phân tích cổ phiếu,
> **Then** phải dừng hoạt động 3–6 tháng để xin giấy phép (vốn điều lệ tối thiểu 10 tỷ VND),
> **Leading to** mất 4–5 tháng runway do đình chỉ + legal cost

| | Chi tiết |
|:-|:---------|
| **Likelihood** | 2/5 |
| **Impact** | 5/5 |

**3 Mitigation Plans — Đã chọn Plan A:**

| Plan | Mô tả | Chi phí | Thời gian |
|:-----|:------|:--------|:---------|
| **✅ Plan A (CHỌN)** | **Positioning rõ ràng + Disclaimer toàn diện:** Product KHÔNG đưa khuyến nghị mua/bán — chỉ "tóm tắt dữ liệu công khai" + "giải thích chỉ số". Thêm disclaimer pháp lý tại mọi output. Thuê luật sư fintech review trước launch. | 3–5M VND (1 lần) | 3–5 ngày |
| Plan B | Pivot thành "công cụ giáo dục tài chính": Thay toàn bộ UX copy từ "phân tích" → "học cách đọc BCTC". | $0 | 1 tuần copy change |
| Plan C | Partnership với công ty chứng khoán có giấy phép: Họ cung cấp "vỏ pháp lý", mình cung cấp AI engine. | Chia doanh thu 20–30% | 1–2 tháng deal |

**Lý do chọn Plan A:** Nhanh nhất, rẻ nhất, vẫn giữ được product positioning. Plan C là long-term option khi có traction.

---

### 🟠 Risk #5 — Nguồn Dữ Liệu BCTC Bị Block (Score: 9)

**If–Then–Leading to:**
> **If** CafeF/Vietstock block automated scraping hoặc yêu cầu trả phí API,
> **Then** pipeline tải BCTC bị gián đoạn hoàn toàn, product không có dữ liệu để phân tích,
> **Leading to** mất 2–3 tháng runway do downtime service + khẩn cấp tìm Plan B

| | Chi tiết |
|:-|:---------|
| **Likelihood** | 3/5 |
| **Impact** | 3/5 |

**3 Mitigation Plans — Đã chọn Plan A:**

| Plan | Mô tả | Chi phí | Thời gian |
|:-----|:------|:--------|:---------|
| **✅ Plan A (CHỌN)** | **User-Upload First + API Backup:** Chuyển sang mô hình user tự tải PDF từ HOSE/HNX (luôn miễn phí). Đồng thời ký VietstockFinance API gói trả phí làm backup. | $50–100/tháng | 3–5 ngày |
| Plan B | Chỉ dùng nguồn chính thức HOSE/HNX (không scrape CafeF): HOSE/HNX theo quy định UBCKNN phải public miễn phí. | $0 | 1 tuần re-build crawler |
| Plan C | Build partnership với FiinGroup hoặc WiGroup (data vendor VN): Có API chính thức, dữ liệu sạch và đầy đủ hơn. | $200–500/tháng | 2–4 tuần deal |

**Lý do chọn Plan A:** Giải quyết ngay lập tức, cost thấp, UX user-upload thực ra ổn hơn vì user control được dữ liệu.

---

## Risks #6–12 (Summary)

| # | Risk | Likelihood | Impact | Score | Mitigation đã chọn |
|:--|:-----|:----------:|:------:|:-----:|:-------------------|
| 6 | Founder burnout | 3 | 3 | 9 | Documentation đầy đủ cho mọi process; pair programming với engineer để không có "single point of failure" |
| 7 | Willingness-to-pay thấp | 4 | 2 | 8 | Validate WTP với 50 users trước khi build — landing page + "pay $3 to join waitlist" test trong tuần tới |
| 8 | Competitor ra mắt tương tự | 3 | 2 | 6 | Focus vào VN-specific moat (Risk Pattern Library + tiếng Việt native). Generic player khó cạnh tranh ở đây |
| 9 | Beta testers không đủ engagement | 2 | 3 | 6 | Recruit từ StockTalk Facebook group (~50K members); offer 3 tháng Pro miễn phí cho 100 beta testers đầu tiên |
| 10 | Data breach (user tải BCTC nhạy cảm) | 2 | 3 | 6 | Không lưu file PDF sau khi phân tích xong (process-and-delete). HTTPS + encryption at rest cho metadata |
| 11 | Gemini downtime mùa BCTC | 2 | 3 | 6 | Model-agnostic pipeline (đã cover ở Risk #2) tự động fallback sang Claude nếu Gemini down |
| 12 | AI engineer nghỉ việc | 2 | 2 | 4 | Code review chéo hàng tuần; documentation Notion cho toàn bộ AI pipeline; không để 1 người biết 1 thứ |

---

## KILL ZONE Summary & Priority Actions

```
┌─────────────────────────────────────────────────────────────┐
│           StockFund AI — Risk Priority Matrix               │
├─────────────────────────────────────────────────────────────┤
│                                                             │
│  🔴 KILL ZONE (Score ≥ 15):                                 │
│     → Risk #1: AI Hallucination (20) — FIX TRƯỚC KHI BUILD │
│                                                             │
│  🟠 HIGH PRIORITY (Score 8–14):                             │
│     → Risk #2: API Pricing (12) — Build abstraction layer  │
│     → Risk #3: PDF OCR (12) — Test 20 reports tuần 1       │
│     → Risk #4: Regulatory (10) — Thuê luật sư trước launch │
│     → Risk #5: Data source (9) — User-upload flow ngay     │
│                                                             │
│  🟡 MEDIUM (Score 5–8): Monitor monthly                    │
│  🟢 LOW (Score < 5): Acknowledge, không action ngay        │
│                                                             │
│  Tổng chi phí mitigation Top 5: < $250/tháng               │
│  Thời gian implement: 3–7 ngày mỗi plan                    │
│                                                             │
└─────────────────────────────────────────────────────────────┘
```

> **Thông điệp cho VC:** Chúng em đã identify 12 risks, phân loại 1 KILL ZONE và 4 HIGH risks. Mỗi risk có 3 mitigation options và đã chọn 1 plan tối ưu. Tổng chi phí phòng thủ < $250/tháng. Rủi ro duy nhất có thể kill startup trong 72 giờ (AI Hallucination) đã được address bằng Citation System — thứ đồng thời là core product differentiator.