# Incident Playbook — StockFund AI
**Nguyễn Quốc Nam — 2A202600201**

> Workshop 3 Output — Phải cụ thể đến mức founder mệt mỏi 9h sáng vẫn làm theo được
> Tình huống: AI đưa ra phân tích sai → user tweet screenshot → viral

---

## Tình huống kích hoạt playbook này

> **9h30 sáng. Có người tweet screenshot: StockFund AI vừa phân tích sai chỉ số ROE của [Công ty X], đưa ra nhận định "tích cực" trong khi thực ra doanh nghiệp đang lỗ. 200 retweets trong 30 phút. Đang viral trên StockTalk và Twitter/X VN.**

**Thời gian phản ứng mục tiêu: 60 phút từ lúc phát hiện đến khi có public response.**

---

## Bước 1 — VERIFY (3 phút | 9:30 → 9:33)

**Mục tiêu:** Xác định đây là bug thật hay photoshop/misunderstanding. KHÔNG phát ngôn gì khi chưa verify.

### Checklist verify nhanh:

**Step 1.1 — Kiểm tra log AI (90 giây):**
- Mở **Helicone dashboard** → Filter theo ngày hôm nay hoặc hôm qua → Search theo công ty X
- Tìm request ID tương ứng → Xem raw prompt + raw response
- Câu hỏi: *Output AI có đúng với screenshot không?*

**Step 1.2 — Cross-check với PDF gốc (60 giây):**
- Mở file PDF báo cáo mà user đã upload (lưu trong S3/storage với request ID tương ứng)
- Tìm chỉ số ROE tại số trang mà Citation System đã trích dẫn
- Câu hỏi: *Số liệu trong PDF có khớp với output AI không?*

**Step 1.3 — Verify screenshot (30 giây):**
- So sánh UI trong screenshot với version hiện tại của product
- Kiểm tra font, layout, timestamp — có dấu hiệu chỉnh sửa không?

### Kết quả verify:

| Trường hợp | Action tiếp theo |
|:-----------|:----------------|
| ✅ Bug thật — AI sai, log xác nhận | → Tiếp tục Bước 2 |
| ❌ Screenshot giả/chỉnh sửa | → Trả lời tweet nhẹ nhàng: "Chúng tôi đã kiểm tra log và không tìm thấy output này trong hệ thống. Bạn có thể cung cấp thêm thông tin không?" |
| ⚠️ Không verify được trong 3 phút | → Giả sử bug thật và tiếp tục Bước 2 ngay — không chờ |

---

## Bước 2 — STOP THE BLEEDING (5 phút | 9:33 → 9:38)

**Mục tiêu:** Ngăn thêm user bị ảnh hưởng. Hành động trước, giải thích sau.

### Lựa chọn: SOFT DISABLE tính năng phân tích cho công ty bị ảnh hưởng

**Lý do chọn Soft Disable (không phải Hard Shutdown toàn bộ):**
- Hard shutdown: Gây gián đoạn cho 100% users, kể cả những người đang dùng bình thường → amplify scandal
- Soft disable: Chỉ ảnh hưởng đến công ty X → hầu hết users không nhận ra → kiểm soát được

**Thực hiện Soft Disable (< 2 phút):**

```bash
# Trong admin dashboard hoặc database — chạy ngay lập tức:
# Set flag: disable_analysis = true cho company_ticker = "X"
# Hiển thị message thân thiện khi user cố phân tích: 
# "Tính năng phân tích tạm thời không khả dụng cho mã này. 
#  Chúng tôi đang kiểm tra dữ liệu. Vui lòng thử lại sau."
```

**Đồng thời — trong 3 phút còn lại:**
- Kiểm tra xem có user nào khác đã nhận phân tích sai tương tự không (search Helicone: same company + last 48h)
- Nếu có thêm user bị ảnh hưởng → Soft disable toàn bộ ngay và note lại danh sách để DM cá nhân

---

## Bước 3 — CUSTOMER COMMUNICATION (5 phút | 9:38 → 9:43)

**Mục tiêu:** DM cá nhân đến người tweet và mọi user bị ảnh hưởng. Trước khi post public response.

### Template DM — Giọng founder thật (không phải giọng corporate):

---

**[Gửi đến người tweet]**

> Chào [tên], tôi là Nam — founder của StockFund AI.
>
> Tôi vừa xem tweet của bạn và đã kiểm tra log ngay lập tức. Bạn đúng — AI của tôi đã đưa ra nhận định sai về [chỉ số] của [Công ty X]. Đây là lỗi của chúng tôi, không phải lỗi của bạn.
>
> Tôi đã tắt tính năng phân tích cho mã này trong lúc chúng tôi tìm hiểu nguyên nhân. Nếu bạn đã ra quyết định đầu tư dựa trên output đó, bạn có thể liên hệ trực tiếp cho tôi để chúng ta nói chuyện — tôi sẽ tìm cách hỗ trợ thực sự cho bạn.
>
> Cảm ơn bạn đã chỉ ra điều này. Tôi sẽ cập nhật công khai khi đã tìm ra nguyên nhân và cách fix.
>
> — Nam | 0912.xxx.xxx

---

**[Gửi đến các user khác đã nhận phân tích sai tương tự]**

> Chào [tên], tôi là Nam — founder của StockFund AI.
>
> Chúng tôi phát hiện một lỗi trong phân tích [Công ty X] mà bạn đã nhận vào [thời gian]. Phân tích đó có thể không chính xác. Xin đừng sử dụng làm cơ sở ra quyết định cho đến khi chúng tôi xác nhận lại.
>
> Chúng tôi đang fix và sẽ gửi lại kết quả chính xác cho bạn trong [X tiếng]. Xin lỗi vì sự bất tiện này.
>
> — Nam

---

**Lưu ý quan trọng khi gửi DM:**
- Gửi trong vòng 10 phút kể từ khi verify xong — người tweet cần thấy bạn đang xử lý, không phải im lặng
- KHÔNG hứa bất kỳ điều gì về bồi thường trước khi nói chuyện cụ thể
- KHÔNG xin lỗi quá mức — thừa nhận rõ ràng + hành động cụ thể quan trọng hơn xin lỗi

---

## Bước 4 — PUBLIC RESPONSE (2 phút | 9:43 → 9:45)

**Mục tiêu:** 1 tweet dưới 280 ký tự. Ngắn, rõ, không defensive.

### Tweet từ founder account:

---

> Chúng tôi vừa phát hiện lỗi trong phân tích [mã CK] — AI đưa ra kết quả không chính xác. Tôi đã tắt tính năng này ngay lập tức và đang liên hệ trực tiếp với users bị ảnh hưởng. Sẽ cập nhật khi có kết quả điều tra. Xin lỗi vì điều này.

*(258 ký tự)*

---

**Nguyên tắc cho tweet này:**
- KHÔNG giải thích kỹ thuật — không ai cần biết "do OCR error với bảng PDF"
- KHÔNG đổ lỗi cho AI model hay data source
- CÓ: Thừa nhận ngay + hành động đã làm + timeline cập nhật

---

## Post-Incident (Sau 24h)

**Checklist sau khi crisis qua:**

1. **Root cause analysis** (trong ngày): Tại sao Citation System không catch được lỗi này?
2. **Fix và re-enable** (trong 48h): Deploy fix → test lại với 10 báo cáo tương tự → re-enable tính năng
3. **Follow-up với users bị ảnh hưởng**: Gửi kết quả phân tích đúng + 1 tháng Pro miễn phí
4. **Post-mortem public** (trong 72h): Tweet thread ngắn: "Đây là điều xảy ra, đây là cách chúng tôi fix, đây là điều thay đổi để không xảy ra lại."
5. **Update Risk Register + Playbook**: Thêm trigger case mới vào playbook này

---

## Quick Reference Card (In ra để bàn)

```
┌──────────────────────────────────────────────────────────────┐
│           INCIDENT RESPONSE — STOCKFUND AI                  │
│                  Thời gian target: 60 phút                  │
├──────────────────────────────────────────────────────────────┤
│                                                              │
│  9:30  PHÁT HIỆN → KHÔNG TWEET GÌ                           │
│                                                              │
│  9:33  VERIFY: Helicone log + PDF gốc + Screenshot          │
│        → Bug thật? Tiếp tục. Fake? Reply nhẹ.               │
│                                                              │
│  9:38  SOFT DISABLE công ty bị ảnh hưởng (admin panel)      │
│        → Check thêm user nào bị ảnh hưởng không             │
│                                                              │
│  9:43  DM NGƯỜI TWEET + users bị ảnh hưởng                 │
│        → Thừa nhận + hành động đã làm + liên hệ trực tiếp  │
│                                                              │
│  9:45  TWEET PUBLIC (< 280 ký tự)                           │
│        → Thừa nhận + đã xử lý + sẽ cập nhật                │
│                                                              │
│  +24h  Root cause → Fix → Follow-up → Post-mortem           │
│                                                              │
│  Liên hệ khẩn: Nam — 0912.xxx.xxx                          │
└──────────────────────────────────────────────────────────────┘
```

---

> **Nguyên tắc tối thượng:** Trong crisis, tốc độ + sự thật thà quan trọng hơn sự hoàn hảo. 1 tweet thừa nhận sau 15 phút tốt hơn 1 thông cáo báo chí hoàn hảo sau 3 tiếng.