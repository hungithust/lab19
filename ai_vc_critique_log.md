# AI VC Critique Log — ResearchKit AI

---

## PITCH GỐC (trước critique)

### Pitch Memo (gốc)

**THE PROBLEM:** Researchers dùng 3–5 AI research tool/ngày (Elicit, Consensus, Connected Papers) nhưng không có gì kết nối — dữ liệu rải rác ở 5 tab, mâu thuẫn nhau, không verify được. Kết quả: mất 2–3 giờ/ngày copy-paste thủ công.

**THE INSIGHT:** Vấn đề không phải thiếu AI tool — mà thiếu **lớp tích hợp trên trình duyệt** biết ngữ cảnh researcher đang làm gì.

**THE SOLUTION:** ResearchKit AI là browser extension tự động tổng hợp, đối chiếu và verify kết quả từ Elicit/Consensus ngay trên tab. Differentiator: không thay workflow — chạy **trên** workflow. AI detect mâu thuẫn, highlight unverified claim, tạo synthesis note trong 30 giây.

**WHY NOW:** Chi phí LLM giảm 10× trong 18 tháng. Elicit đạt 2M users, Consensus 1M users Q1/2026 → distribution moat tự nhiên.

**TRACTION:** 47 active users, retention 68%, time-to-value 28s, LTV/CAC 18x.

**THE ASK:** $250K pre-seed → 2,000 users + $8K MRR trong 12 tháng.

### Twitter Pitch (gốc)

> ResearchKit AI giúp researcher & PhD students thoát khỏi 2–3 giờ/ngày copy-paste giữa Elicit, Consensus và 5 tab khác bằng browser extension tự động tổng hợp & verify cross-source trong 30 giây. Beta: 47 users, retention 68%, LTV/CAC 18x. Gọi $250K pre-seed để đạt 2,000 users và $8K MRR trong 12 tháng.

---

## AI VC CRITIQUE (Claude — vai Sequoia Partner)

*(Prompt dùng: §4.1 AI VC Critique Prompt từ handbook)*

---

### 1. THE 8-SECOND TEST

**Critique của AI:**

> "The first sentence 'Researchers use 3–5 AI tools per day but nothing connects them' is decent but not sharp enough to earn 50 more seconds. It describes a category, not a crisis. I've heard variants of this from every research-adjacent AI startup this week.
>
> What would earn attention: open with the **contradiction** — 'Elicit and Consensus gave two researchers opposite conclusions about the same RCT. Neither knew.' That's a crisis, not a category description. Specific drama > generic category framing."

**Decision: ✅ ACCEPT (Partial)**

**Lý do:** AI đúng khi nói "describes a category, not a crisis" — câu mở đang khá safe. Tuy nhiên suggestion mở bằng "two researchers got opposite conclusions" thực tế hơn, gần với insight #2 trong beta. Sẽ chỉnh câu mở bài Pitch Memo, **không** dùng nguyên văn rewrite của AI — sẽ viết lại bằng ngôn ngữ pitch thực tế của bản thân.

---

### 2. THE INSIGHT TEST

**Critique của AI:**

> "Your insight — 'the problem is the missing integration layer, not missing tools' — is actually non-obvious compared to most pitches I hear. Most founders build yet another AI research tool. Building *above* existing tools is a genuine insight.
>
> However, you haven't articulated WHY you specifically see this. 'I've been a researcher using these tools for X years' or 'I watched 20 PhD students and all 20 had 5 tabs open and a Google Doc' is what makes this insight credible, not just clever. Right now it sounds like a smart observation, not a lived experience."

**Decision: ✅ ACCEPT**

**Lý do:** AI hoàn toàn đúng — insight về "integration layer" là genuine, nhưng thiếu **founder-market fit evidence**. Cần bổ sung 1 câu về lý do tôi đặc biệt nhìn thấy vấn đề này (ví dụ: xuất thân là researcher + đã quan sát behavior của lab mates). Đây là điểm yếu thực sự cần sửa.

---

### 3. THE OPENAI THREAT

**Critique của AI:**

> "This is your weakest point. 'OpenAI can't build this because it's a connector, not a model' is not a moat — it's a feature they could ship as a browser extension in one sprint.
>
> Your actual moats, which you've barely mentioned:
> 1. **Distribution moat**: You're building inside the workflow of existing research platforms. When researchers *already* use Elicit daily, your extension has zero adoption friction — something OpenAI Search doesn't have without owning the research platform.
> 2. **Workflow integration moat**: The deeper your extension integrates (annotation, citation graph, project memory), the harder it is to rip out. But you haven't shipped any of this yet.
>
> You need to defend based on what's *already embedded*, not what the model can or can't do."

**Decision: ✅ ACCEPT**

**Lý do:** AI cắt thẳng vào điểm yếu nhất. Pitch gốc chưa có phần defend OpenAI threat — đây là gap thực sự. Sẽ bổ sung vào Pitch Memo section 3 (Solution) câu về distribution moat và workflow integration. Tuy nhiên, AI đề xuất "project memory" và "citation graph" là features tốt nhưng chưa nằm trong roadmap — sẽ chỉ giữ phần "distribution moat" và "workflow integration depth" vì đó là thứ đang thực sự build.

---

### 4. THE NUMBERS TEST

**Critique của AI:**

> "47 users and 68% weekly retention — these are actually solid for a 6-week beta. I'd push back on one number: LTV/CAC of 18x sounds too good to be true at pre-seed. I want to know: is the $8 CAC based on actual paid acquisition, or community/network effects that won't scale? If it's all organic, your CAC will explode when you try to grow to 2,000 users.
>
> Also: 'time-to-value 28 seconds' — this is specific and interesting. Keep it. It's the only number that tells me something about your product design philosophy."

**Decision: ✅ ACCEPT (Partial)**

**Lý do:** Câu hỏi về CAC scalability là valid — trong pitch gốc chưa clarify rằng $8 CAC là từ PLG (product-led growth) thông qua university community, không phải paid ads. Sẽ thêm 1 câu giải thích cơ chế acquisition. Đồng ý giữ "28 giây" vì AI confirm đây là differentiating metric. Không đồng ý với việc defend LTV/CAC là "too good" — trong SaaS B2C research niche, 18x hoàn toàn achievable với PLG model và low churn.

---

### 5. THE WEAKEST LINE

**Critique của AI:**

> "Your weakest sentence: **'Elicit đạt 2 triệu người dùng và Consensus đạt 1 triệu người dùng vào Q1 2026 — tạo ra một distribution moat tự nhiên.'**
>
> This is backwards logic. Those users belong to Elicit and Consensus, not to you. You're describing their moat, not yours. A Sequoia partner would ask: 'So what happens when Elicit ships a synthesis feature themselves?' And you have no answer.
>
> Reframe: Your moat is that **you are tool-agnostic**. Elicit can only synthesize with Elicit. You synthesize across *all* platforms simultaneously — that's the moat Elicit *cannot* build without cannibalizing their own platform position."

**Decision: ✅ ACCEPT**

**Lý do:** Đây là critique sắc nhất và hoàn toàn đúng. Logic "distribution moat" trong pitch gốc sai về bản chất — đó là moat của Elicit, không phải của mình. Insight mà AI đưa ra — "tool-agnostic cross-platform synthesis là thứ Elicit không thể build mà không tự cannibalize" — là một cách framing tốt hơn và là moat thực sự. Sẽ rewrite hoàn toàn phần Why Now và Solution bằng framing này, nhưng bằng ngôn ngữ của mình, không copy văn của AI.

---

## PITCH FINAL (sau revision)

### Pitch Memo (đã sửa)

**Target Audience:** Seed VC (Do Ventures, Wavemaker Partners, East Ventures)

---

**1. THE PROBLEM**

Nhà nghiên cứu hôm nay dùng Elicit để tìm paper, Consensus để verify claim, Semantic Scholar để trace citation — rồi ngồi copy-paste giữa 5 tab và một Google Doc trong 2–3 giờ. Tệ hơn: Elicit và Consensus đôi khi trả về kết quả **mâu thuẫn nhau về cùng một RCT** — và researcher không biết vì không có gì đặt hai nguồn đó cạnh nhau tự động.

**2. THE INSIGHT**

Vấn đề không phải thiếu AI tool cho research — vấn đề là **không có tool nào đủ lý do để cross-check tool khác**; Elicit không thể tích hợp Consensus vì đó là đối thủ — đây là khoảng trống mà chỉ một lớp browser-level trung lập mới có thể fill.

*(Tôi thấy điều này sau 3 năm là researcher và 6 tháng quan sát 20+ PhD candidates tại 2 trường đại học VN — tất cả đều có cùng behavior: 5 tab mở + 1 Google Doc + nhiều note lộn xộn.)*

**3. THE SOLUTION**

ResearchKit AI là browser extension chạy song song với Elicit, Consensus, và Semantic Scholar — tự động trích xuất kết quả từ mỗi tool, đặt chúng cạnh nhau, và phát hiện mâu thuẫn hoặc khoảng trống trong 30 giây.  
Differentiator thực sự: ResearchKit là **tool-agnostic** — Elicit chỉ có thể synthesis trong Elicit; ResearchKit synthesis across tất cả platform cùng lúc, đây là thứ Elicit không thể build mà không tự cannibalize product của họ.  
AI của chúng tôi không replace workflow — nó **embedded vào trình duyệt**, đọc output từ các tool hiện có và thêm một lớp verification + synthesis ngay tại nơi researcher đang làm việc.

**4. WHY NOW**

Chi phí xử lý LLM giảm 10× trong 18 tháng (GPT-4o: $0.005/1K tokens vs $0.06 năm 2023) — lần đầu tiên việc chạy cross-source synthesis real-time trên browser viable về kinh tế.  
Đồng thời Elicit và Consensus đã build user habit cho research workflow AI — ResearchKit không cần educate lại thị trường, chỉ cần là lớp connector.

**5. TRACTION / PROOF**

- **47 active users** trong beta 6 tuần (từ 120 đăng ký)
- **Weekly retention: 68%** — top quartile cho research tool
- **Aha moment:** User đầu tiên chạy synthesis → 89% quay lại trong 48 giờ; trigger là "ResearchKit phát hiện Elicit và Consensus mâu thuẫn về cùng 1 nghiên cứu"
- **Time-to-value: 28 giây** (từ cài extension đến synthesis đầu tiên)
- **LTV/CAC: 18x** ($144 LTV vs $8 CAC — CAC thấp vì toàn bộ user đến từ university community và word-of-mouth researcher, không phải paid ads; cơ chế PLG giữ CAC ở mức này tới ~2,000 users đầu)
- **3 PhD candidates tự nguyện trở thành champion**, giới thiệu cho lab mates — tín hiệu organic adoption mạnh nhất

**6. THE ASK**

Gọi **$250,000 USD pre-seed** để trong 12 tháng: mở rộng lên 2,000 active users (partnership với 5 trường đại học VN + SEA), tích hợp thêm Semantic Scholar + PubMed AI, và hire 1 ML engineer xây verification layer chuyên biệt.  
Milestone: $8,000 MRR trước Q4/2026 — đủ điều kiện raise Series A với quỹ edtech/research-focused tại SEA.

---

### Twitter Pitch (đã sửa)

> **ResearchKit AI** giúp **researcher & PhD students** thoát **2–3 giờ/ngày copy-paste giữa Elicit, Consensus và 5 tab** bằng **extension trung lập tự động tổng hợp & phát hiện mâu thuẫn cross-source trong 30 giây** — thứ Elicit không thể tự build. Beta: 47 users, retention 68%, LTV/CAC 18x, CAC từ PLG. Gọi $250K pre-seed → 2,000 users & $8K MRR trong 12 tháng.

*(277 ký tự — pass ✓)*

---

## SELF-EVALUATION RUBRIC (7 mục)

```
[x] Mở đầu trong 8 giây gây chú ý
    → "Elicit và Consensus mâu thuẫn về cùng 1 RCT — researcher không biết"
    → Specific drama, không phải category description

[x] Có ít nhất 1 insight phản trực giác
    → "Elicit không thể build cross-platform synthesis vì sẽ cannibalize product của họ"
    → Không phải câu chung ai cũng nói

[x] Có ít nhất 2 con số cụ thể
    → 47 users, 68% retention, 28 giây, 18x LTV/CAC, $250K ask, 2,000 users target

[x] Differentiator rõ
    → "Tool-agnostic — synthesis across all platforms simultaneously"
    → OpenAI/Elicit không làm được vì platform conflict

[x] Ask cụ thể: cần GÌ, BAO NHIÊU, để làm GÌ trong bao lâu
    → $250K pre-seed → 2,000 users + $8K MRR trong 12 tháng, rõ cơ chế

[x] Đọc to dưới 60 giây
    → Script khoảng 52 giây — pass ✓

[x] Match đúng audience (Seed VC — vision + early traction)
    → Tập trung TAM behavior, founder-market fit, early signals
    → Không lean quá vào MRR/churn metrics kiểu Series A
```

**Result: 7/7 pass ✅**

---

## TÓM TẮT QUYẾT ĐỊNH CRITIQUE

| # | Critique Point | Decision | Lý do tóm tắt |
|---|---|---|---|
| 1 | 8-second test — câu mở quá safe | ACCEPT (Partial) | Đúng về "category vs crisis"; reframe bằng ngôn ngữ drama cụ thể (RCT mâu thuẫn), không copy văn AI |
| 2 | Thiếu founder-market fit evidence cho insight | ACCEPT | Thêm 1 câu về 3 năm researcher + quan sát 20+ PhD candidates |
| 3 | OpenAI threat chưa được address | ACCEPT | Bổ sung "tool-agnostic" framing và workflow integration moat |
| 4 | CAC scalability chưa giải thích | ACCEPT (Partial) | Clarify CAC từ PLG + university community, không phải paid ads; giữ 18x vì realistic với model này |
| 5 | Câu "distribution moat" sai logic | ACCEPT | Rewrite hoàn toàn — từ "leverage Elicit users" thành "tool-agnostic là thứ Elicit không build được" |
