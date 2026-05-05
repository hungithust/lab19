# PITCH MEMO — ResearchKit AI

**Target Audience:** Seed VC (Do Ventures, Wavemaker Partners, East Ventures)

---

## 1. THE PROBLEM (1-2 câu)

Nhà nghiên cứu hôm nay dùng Elicit để tìm paper, Consensus để verify claim, Semantic Scholar để trace citation — rồi ngồi copy-paste giữa 5 tab và một Google Doc trong 2–3 giờ.  
Tệ hơn: Elicit và Consensus đôi khi trả về kết quả **mâu thuẫn nhau về cùng một RCT** — và researcher không biết vì không có gì đặt hai nguồn đó cạnh nhau tự động.

---

## 2. THE INSIGHT (1 câu)

Vấn đề không phải thiếu AI tool cho research — mà là **không có tool nào đủ lý do để cross-check tool khác**: Elicit không thể tích hợp Consensus vì đó là đối thủ, tạo ra khoảng trống mà chỉ một lớp browser-level trung lập mới có thể fill.

*(Tôi thấy điều này sau 3 năm là researcher và 6 tháng quan sát 20+ PhD candidates tại 2 trường đại học VN — tất cả đều có cùng behavior: 5 tab mở + 1 Google Doc + note lộn xộn.)*

---

## 3. THE SOLUTION (3 câu)

ResearchKit AI là browser extension chạy song song với Elicit, Consensus, và Semantic Scholar — tự động trích xuất kết quả từ mỗi tool, đặt chúng cạnh nhau, và phát hiện mâu thuẫn hoặc khoảng trống trong 30 giây.  
Differentiator thực sự: ResearchKit là **tool-agnostic** — Elicit chỉ synthesis trong Elicit; ResearchKit synthesis across *tất cả* platform cùng lúc, đây là thứ Elicit không thể build mà không tự cannibalize product của họ.  
AI không replace workflow — nó **embedded vào trình duyệt**, đọc output từ các tool hiện có và thêm một lớp verification + synthesis ngay tại nơi researcher đang làm việc.

---

## 4. WHY NOW (1-2 câu)

Chi phí xử lý LLM giảm 10× trong 18 tháng (GPT-4o: $0.005/1K tokens vs $0.06 năm 2023) — lần đầu tiên việc chạy cross-source synthesis real-time trên browser viable về kinh tế.  
Elicit và Consensus đã build user habit cho research AI workflow — ResearchKit không cần educate lại thị trường, chỉ cần là lớp connector.

---

## 5. TRACTION / PROOF (số cụ thể)

- **47 active users** trong beta 6 tuần (từ 120 đăng ký)
- **Weekly retention: 68%** — top quartile cho research tool
- **Aha moment:** 89% users quay lại trong 48 giờ sau lần synthesis đầu tiên; trigger: "ResearchKit phát hiện Elicit và Consensus mâu thuẫn về cùng 1 nghiên cứu"
- **Time-to-value: 28 giây** (từ cài extension đến synthesis đầu tiên)
- **LTV/CAC = 18x** ($144 LTV vs $8 CAC từ PLG + university community; không phải paid ads)
- **3 PhD candidates** tự nguyện trở thành champion, giới thiệu cho lab mates

---

## 6. THE ASK (1-2 câu)

Đang gọi **$250,000 USD pre-seed** để trong 12 tháng tới: mở rộng từ 47 lên **2,000 active users** (partnership 5 trường đại học VN + SEA), tích hợp thêm Semantic Scholar + PubMed AI, và hire 1 ML engineer xây verification layer chuyên biệt.  
Milestone: **$8,000 MRR** trước Q4/2026 — đủ điều kiện raise Series A với quỹ edtech/research-focused tại SEA.
