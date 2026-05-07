# Risk Register — StockFund AI
**Nguyễn Quốc Nam — 2A202600201**

> Workshop 2 Output — 3 risks chính, đánh giá theo tháng runway mất
> Nguồn: PRD Day 17 (Version B) + Roadmap Day 18 + Dependency Map

---

## 3 Risks chính

---

### Risk #1 — Vendor Risk: Gemini API Pricing Change

**Công thức If–Then–Leading to:**

> **If** Google tăng giá Gemini 1.5 Pro gấp 3–5 lần (đã xảy ra với GPT-4 năm 2023),
> **Then** chi phí xử lý mỗi PDF báo cáo tăng từ ~$0.05 lên ~$0.15–$0.25, khiến unit economics âm (CAC 85K VND không cover nổi API cost),
> **Leading to** mất **3–4 tháng runway** do phải burn reserve để duy trì service trong khi tìm Plan B (model-agnostic pipeline).

| Yếu tố | Đánh giá |
|:-------|:---------|
| **Likelihood** | 3/5 — Đã có tiền lệ với GPT-4. Google đang cạnh tranh khốc liệt, có thể thay đổi pricing |
| **Impact** | 4/5 — Trực tiếp phá vỡ unit economics; không fix nhanh = product không thể scale |
| **Score** | **3 × 4 = 12** |

---

### Risk #2 — Customer-Facing AI Risk: Hallucination gây thua lỗ cho user

**Công thức If–Then–Leading to:**

> **If** AI phân tích sai một chỉ số tài chính quan trọng (ví dụ: báo ROE +15% nhưng thực ra -15% do đọc sai bảng PDF tiếng Việt có OCR lỗi),
> **Then** user ra quyết định đầu tư sai → thua lỗ → screenshot viral trên StockTalk/Facebook → trust sụp đổ hoàn toàn,
> **Leading to** mất **5–6 tháng runway** do: (1) churn hàng loạt, (2) không thu được new users, (3) nguy cơ kiện tụng pháp lý từ phía user bị thiệt hại.

| Yếu tố | Đánh giá |
|:-------|:---------|
| **Likelihood** | 4/5 — PDF tiếng Việt có OCR lỗi cao, bảng biểu format không chuẩn — đã test thấy error rate ~20-30% ở early stage |
| **Impact** | 5/5 — Fintech trust là tài sản duy nhất; một scandal viral có thể kill startup trong 72 giờ |
| **Score** | **4 × 5 = 20** 🔴 KILL ZONE |

---

### Risk #3 — Founder Bandwidth Risk: Founder ốm / burn out khi solo

**Công thức If–Then–Leading to:**

> **If** founder (người duy nhất hiểu toàn bộ AI pipeline + product + fundraising) bị ốm nặng hoặc burn out trong giai đoạn build MVP (8.5 tuần tới),
> **Then** không ai có thể debug lỗi API, không ai respond investor, không ai onboard beta users — mọi thứ dừng lại,
> **Leading to** mất **2–3 tháng runway** do critical path (Task 1→3→4→6→7) bị delay 3–4 tuần, đẩy launch qua mùa BCTC tháng 5 (peak demand).

| Yếu tố | Đánh giá |
|:-------|:---------|
| **Likelihood** | 3/5 — Seed stage 5 người, workload cực cao; không có backup person cho AI pipeline |
| **Impact** | 3/5 — Delay 3-4 tuần + miss mùa BCTC = mất window tốt nhất trong năm |
| **Score** | **3 × 3 = 9** |

---

## Ma trận 2×2 — Risk Positioning

```
     5 │                          │  ★ RISK #2
       │                          │  Hallucination
  I  4 │                          │  (4×5=20)
  M    │────────────────────────── ─────────────
  P  3 │              RISK #3     │  RISK #1
  A    │              Founder BW  │  API Pricing
  C  2 │              (3×3=9)     │  (3×4=12)
  T    │                          │
     1 │                          │
       └──────────────────────────┴──────────────
              1      2      3      4      5
                         LIKELIHOOD
                    
       ◄── LOW ──────────────────── HIGH ──►
```

```
┌────────────────────────┬────────────────────────────────────┐
│      LOW IMPACT        │         HIGH IMPACT                │
│      LOW LIKELIHOOD    │         HIGH LIKELIHOOD            │
│                        │                                    │
│      (Watch)           │     🔴 KILL ZONE                   │
│                        │     Risk #2: AI Hallucination      │
│                        │     Score: 20                      │
├────────────────────────┼────────────────────────────────────┤
│      HIGH IMPACT       │         HIGH IMPACT                │
│      LOW LIKELIHOOD    │         LOW LIKELIHOOD             │
│                        │                                    │
│  Risk #1: API Price    │  Risk #3: Founder Burnout          │
│  Score: 12             │  Score: 9                          │
│  (Manage)              │  (Plan)                            │
└────────────────────────┴────────────────────────────────────┘
```

---

## KILL ZONE Risk = Risk #2 — AI Hallucination

**Lý do ưu tiên tuyệt đối:**
- Score cao nhất (20/25) — kết hợp likelihood cao (OCR lỗi là thực tế kỹ thuật) và impact cực cao (trust = tài sản duy nhất của fintech startup)
- Là risk duy nhất có thể kill startup trong **72 giờ** thay vì vài tháng
- Không thể "raise more money" để thoát — một khi viral thì hết
- Đây là lý do Citation System (Traceable Source) được ưu tiên #1 trong RICE Matrix (Score 2,400)

**Priority Action (tuần này):**
> Không deploy bất kỳ feature phân tích nào lên production cho đến khi có Citation System + Output Validation Middleware. Dù chậm schedule, không thương lượng.