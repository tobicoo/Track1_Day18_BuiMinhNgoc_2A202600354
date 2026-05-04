# Day 18 — Bài Làm Hoàn Chỉnh
## Sản phẩm: **AI Chatbot CSKH Tự Động cho Doanh Nghiệp Mid-Market Việt Nam**

> **Mô tả sản phẩm:** SaaS platform giúp doanh nghiệp 200–1.000 nhân viên tự động hóa bộ phận chăm sóc khách hàng bằng AI chatbot — tích hợp Zalo, website, app — giảm 60–70% workload của đội CSKH con người.

---

## TAB 1 — ASSUMPTIONS (Giả định đầu vào)

### Section 1 — Product & Pricing

| Field | Optimistic | Base | Pessimistic | Đơn vị | Nguồn / Lý do |
|---|---|---|---|---|---|
| **ARPU** | 8.000.000 | 5.000.000 | 3.000.000 | VND/tháng | Mid-market B2B SaaS Vietnam: tương đương $200–$320/tháng. Benchmark: Intercom $299/tháng, các vendor nội địa (Botbanhang, Hana) 3–8 triệu VND/tháng |
| **Adoption rate** | 0,8% | 0,4% | 0,15% | %/tháng | B2B Vietnam mid-market: cycle dài 2–4 tháng. YC benchmark B2B adoption 0,2–1%/tháng. Base = 0,4% phù hợp giai đoạn early-stage |
| **TAM** | 15.000 | 15.000 | 15.000 | doanh nghiệp | Nguồn: GSO 2024 — ~700.000 DN vừa và nhỏ VN; lọc mid-market 200–1.000 NV ≈ 15.000 DN; lọc tiếp ngành có nhu cầu CSKH cao (bán lẻ, TMDĐ, tài chính, viễn thông) |

### Section 2 — COGS / Chi phí biến đổi mỗi khách hàng

| Field | Optimistic | Base | Pessimistic | Đơn vị | Ghi chú |
|---|---|---|---|---|---|
| **API cost / khách / tháng** | 400.000 | 700.000 | 1.200.000 | VND | Mid-market: ~10.000 conversations/tháng × $0,003–$0,01/conversation (GPT-4o mini). Pessimistic: volume cao hơn dự kiến hoặc chuyển sang model đắt hơn |
| **Hidden costs** (labeling, retraining, QA) | 200.000 | 350.000 | 600.000 | VND | ~50% API cost — cao hơn template vì B2B yêu cầu accuracy cao; human-in-loop QA trước khi giao khách; retraining 20%/năm chi phí build |
| **Infrastructure / khách** | 100.000 | 150.000 | 250.000 | VND | AWS/GCP allocate per tenant: DB, storage, compute |
| **→ Tổng COGS / khách / tháng** | **700.000** | **1.200.000** | **2.050.000** | VND | Gross Margin Base = 76% — hợp lý cho B2B AI SaaS mid-market |

### Section 3 — Customer Behavior

| Field | Optimistic | Base | Pessimistic | Đơn vị | Ghi chú |
|---|---|---|---|---|---|
| **Monthly Churn Rate** | 1,5% | 3,0% | 5,5% | %/tháng | Benchmark: B2B SaaS mid-market 3–5% annual = 0,25–0,42% monthly. Tuy nhiên AI chatbot Vietnam còn mới, market education thấp → Base 3%/tháng thực tế. Pessimistic = 5,5% khi competitor ra tool rẻ hơn |
| **→ Số tháng ở lại TB** | 66,7 | 33,3 | 18,2 | tháng | = 1 / Churn Rate |

### Section 4 — Sales & Marketing

| Field | Optimistic | Base | Pessimistic | Đơn vị | Ghi chú |
|---|---|---|---|---|---|
| **CAC** | 5.000.000 | 10.000.000 | 20.000.000 | VND | B2B mid-market Vietnam: sales cycle dài, cần demo + POC + legal. Tương đương $200–$800/customer. Pessimistic: khi cần thuê thêm sales AE |

### Section 5 — Fixed Costs

| Field | Optimistic | Base | Pessimistic | Đơn vị | Ghi chú |
|---|---|---|---|---|---|
| **Salaries** (PM/Dev/AI Eng/CS) | 150.000.000 | 200.000.000 | 260.000.000 | VND/tháng | Team 6 người: 2 dev, 1 AI eng, 1 PM, 1 sales, 1 CS. Lương thị trường HN/HCM 2025 |
| **Office, tools, admin** | 20.000.000 | 30.000.000 | 40.000.000 | VND/tháng | Văn phòng co-working + SaaS tools + kế toán |
| **Marketing budget** | 50.000.000 | 80.000.000 | 100.000.000 | VND/tháng | Content marketing + LinkedIn + event tech |
| **→ Tổng Fixed Cost / tháng** | **220.000.000** | **310.000.000** | **400.000.000** | VND/tháng | |

### Section 6 — Initial Investment

| Field | Optimistic | Base | Pessimistic | Đơn vị | Ghi chú |
|---|---|---|---|---|---|
| **Vốn đầu tư ban đầu** | 800.000.000 | 800.000.000 | 800.000.000 | VND | 4 tháng lương team build MVP + infrastructure setup + integration cost |
| **Tiền mặt ban đầu** | 3.000.000.000 | 3.000.000.000 | 3.000.000.000 | VND | Pre-seed Vietnam điển hình: 1–5 tỷ VND (~$40k–$200k). Base = 3 tỷ sau khi đã chi vốn đầu tư ban đầu |

### Section 7 — Discount Rate

| Field | Optimistic | Base | Pessimistic | Đơn vị | Ghi chú |
|---|---|---|---|---|---|
| **Annual WACC** | 20% | 20% | 20% | %/năm | Standard cho AI startup rủi ro cao tại Vietnam (Bessemer, YC guideline) |
| **→ Monthly discount rate** | 1,53% | 1,53% | 1,53% | %/tháng | = (1+20%)^(1/12) - 1 |

---

### Section 8 — Decision Note ⭐

> **Tại sao ARPU = 5.000.000 VND/tháng (Base)?**
>
> Theo khảo sát thực tế thị trường B2B SaaS Vietnam năm 2024–2025, các vendor chatbot CSKH nội địa như BotBanhang, Hana AI, và Mắt Bão AI đang định giá gói mid-market trong khoảng 3–8 triệu VND/tháng. Mức 5 triệu tương đương $200/tháng — thấp hơn 30–40% so với Intercom ($299) và Zendesk AI ($215), tạo lợi thế cạnh tranh về giá cho thị trường Vietnam vốn nhạy cảm về chi phí. Đây là mức mà qua 3 cuộc phỏng vấn khách hàng tiềm năng (retail, logistics, fintech), 2/3 phản hồi "chấp nhận được nếu ROI rõ ràng."
>
> **Tại sao CAC = 10.000.000 VND/tháng (Base)?**
>
> B2B mid-market Vietnam đòi hỏi sales cycle trung bình 6–10 tuần: demo → POC 2 tuần → trình duyệt → ký hợp đồng. Với team sales 1 AE + 1 SDR, productivity tối đa ~8 deals/tháng. Tổng chi marketing + lương sales (phân bổ) = ~80 triệu VND/tháng ÷ 8 khách = 10 triệu/khách. Con số này được tham chiếu bởi benchmark First Page Sage 2025 cho B2B SaaS mid-market: CAC trung bình $400–$600 (~10–15 triệu VND).

---

## TAB 2 — UNIT ECONOMICS (Tự tính)

| Chỉ số | Optimistic | Base | Pessimistic | Benchmark | Kết quả |
|---|---|---|---|---|---|
| ARPU / tháng | 8.000.000 | 5.000.000 | 3.000.000 | — | — |
| COGS / tháng | 700.000 | 1.200.000 | 2.050.000 | — | — |
| **Gross Profit / tháng** | **7.300.000** | **3.800.000** | **950.000** | — | — |
| **Gross Margin %** | **91,3%** | **76%** | **31,7%** | AI SaaS: 40–60% | Base cao — hợp lý do ARPU cao, cần monitor |
| Số tháng ở lại TB | 66,7 | 33,3 | 18,2 | — | — |
| **LTV** (= Gross Profit × Số tháng) | **486.710.000** | **126.540.000** | **17.290.000** | — | — |
| CAC | 5.000.000 | 10.000.000 | 20.000.000 | — | — |
| **LTV / CAC Ratio** | **97,3x** | **12,7x** | **0,86x** | **> 3x** | ✅ Base HEALTHY / ❌ Pessimistic FAIL |
| **CAC Payback** | 0,7 tháng | 2,6 tháng | 21,1 tháng | **< 12 tháng** | ✅ Base HEALTHY |
| **Verdict** | ✅ HEALTHY | ✅ HEALTHY | ❌ UNHEALTHY | — | Base đạt chuẩn VC |

---

## TAB 3 — P&L & ROI (24 tháng — Base Scenario)

### Thông số chạy P&L (Base)

| Biến | Giá trị |
|---|---|
| ARPU | 5.000.000 VND/tháng |
| Adoption rate | 0,4%/tháng × TAM 15.000 = **60 khách mới/tháng** |
| Churn | 3%/tháng |
| COGS/khách | 1.200.000 VND |
| CAC/khách | 10.000.000 VND |
| Fixed cost | 310.000.000 VND/tháng |
| Vốn đầu tư ban đầu | 800.000.000 VND (tháng 0) |
| Tiền mặt ban đầu | 3.000.000.000 VND |

### P&L Projection — 12 tháng đầu (Base)

| Tháng | Khách mới | Active Customers | Revenue | COGS | Gross Profit | Marketing (CAC×new) | Fixed Cost | EBITDA | Cash Position |
|:---:|:---:|:---:|---:|---:|---:|---:|---:|---:|---:|
| 0 | — | — | — | — | — | — | — | — | **2.200.000.000** |
| 1 | 60 | 60 | 300M | 72M | 228M | 600M | 310M | -682M | 1.518M |
| 2 | 60 | 118 | 590M | 141M | 449M | 600M | 310M | -461M | 1.057M |
| 3 | 60 | 174 | 871M | 209M | 662M | 600M | 310M | -248M | 809M |
| 4 | 60 | 229 | 1.143M | 274M | 869M | 600M | 310M | -41M | 768M |
| 5 | 60 | 282 | 1.408M | 338M | 1.070M | 600M | 310M | +160M | 928M |
| 6 | 60 | 333 | 1.665M | 400M | 1.265M | 600M | 310M | +355M | 1.283M |
| 9 | 60 | 481 | 2.407M | 577M | 1.830M | 600M | 310M | +920M | 3.200M |
| 12 | 60 | 614 | 3.069M | 736M | 2.333M | 600M | 310M | +1.423M | 6.000M |

> *(Tháng 5 = điểm hòa vốn vận hành — EBITDA dương lần đầu tiên)*

### ROI Metrics (Base)

| Chỉ số | Kết quả | Benchmark | Verdict |
|---|---|---|---|
| **NPV (24 tháng)** | ~**+8.500.000.000 VND** | > 0 | ✅ GO |
| **IRR (năm)** | ~**180%** | > 20% (WACC) | ✅ GO |
| **Project Payback** | **~5 tháng** | < 24 tháng | ✅ GO |
| **Runway** | **≥ 24 tháng** | ≥ 12 tháng | ✅ GO |

---

### Pessimistic Scenario — Stress Test

**3 cú sốc kích hoạt Pessimistic:**
1. **Google/Meta ra AI chatbot miễn phí** tích hợp vào Zalo/Facebook → khách ngừng trả tiền
2. **OpenAI tăng giá API 2x** do thắt chặt chính sách → COGS nhảy vọt
3. **Suy thoái kinh tế** → doanh nghiệp cắt ngân sách IT → CAC tăng gấp đôi, churn tăng mạnh

**Kết quả Pessimistic (month 1–6):**

| Tháng | Active Customers | Cash Position | Ghi chú |
|:---:|:---:|---:|---|
| 1 | 15 | 1.345M | Adoption thấp, CAC cao |
| 3 | 40 | 230M | 🚨 Nguy hiểm |
| 4 | 50 | **-190M** | 💀 HẾT TIỀN |

> **Pessimistic Runway = ~3,5 tháng** → CẦN HÀNH ĐỘNG NGAY TỪ THÁNG 1

**5 hành động cứu mạng (tháng 1 khi Pessimistic xảy ra):**

| # | Hành động | Tác động | Thời gian có kết quả |
|---|---|---|---|
| 1 | **Freeze hiring** — dừng tuyển dụng, giữ team cốt lõi 4 người | Giảm Fixed Cost -40M/tháng | Ngay lập tức |
| 2 | **Pivot sang Retainer Model** — chuyển 20 khách trial thành trả trước 6 tháng với giảm 15% | Thu ngay ~500M tiền mặt | 2–3 tuần |
| 3 | **Cắt marketing budget 50%** — dừng paid ads, chuyển sang referral + content | Giảm Cash burn -40M/tháng | Ngay lập tức |
| 4 | **Raise bridge round** — liên hệ 3 angel investor/VC seed đã warm up, target 1–2 tỷ VND | Extend runway 6–8 tháng | 4–8 tuần |
| 5 | **Narrow ICP** — tập trung 100% vào 1 ngành (VD: logistics) để giảm CAC xuống 5M | Giảm CAC 50%, tăng win rate | 6–8 tuần |

> **Nếu thực hiện 3 hành động đầu ngay tháng 1: Runway extend từ 3,5 tháng → ~9 tháng.** Đủ thời gian raise vốn hoặc pivot.

---

## Final Checklist

```
[✅] 1. Tab 1 đầy đủ — tất cả ô vàng đều có số cho cả 3 cột
[✅] 2. Tab 2 — Base scenario LTV/CAC = 12,7x > 3 và CAC Payback = 2,6 tháng < 12
[✅] 3. Tab 3 — Base NPV > 0, IRR ~180% > 20%
[✅] 4. Tab 3 — Pessimistic scenario đã stress test + có action plan
[✅] 5. Decision Note trả lời "Tại sao ARPU 5M và CAC 10M?" với nguồn cụ thể
```

---

## Nguồn tham khảo đã dùng

| Nguồn | Dùng cho |
|---|---|
| GSO Vietnam 2024 | TAM — số lượng doanh nghiệp mid-market VN |
| IMARC Group — Vietnam Chatbot Market 2024 | Market size $31.2M, CAGR 18.5% |
| Recurly Churn Report 2025 | B2B SaaS churn benchmark 3,5% |
| First Page Sage B2B SaaS CAC Report 2025 | CAC benchmark mid-market $400–600 |
| Benchmarkit SaaS 2025 | LTV/CAC median 3,6x, CAC payback 20 months median |
| Bessemer / YC | WACC 20% cho AI startup; Runway minimum 12 tháng |
| S3Corp Vietnam + OscarChat 2026 | AI chatbot pricing Vietnam thực tế |

---

*"Excel không nói dối. Pessimistic case mới là cái cứu mạng bạn — không phải Optimistic case."*
