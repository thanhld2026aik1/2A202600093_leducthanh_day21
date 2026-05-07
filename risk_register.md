# risk_register.md

## Workshop 2 — Risk Register  
## Project: Tối ưu Learning Path — Personalized Skill Journey

---

## 0. Assumptions

### Product context

```text
Product: AI Personalized Learning Path Optimizer
Vietnamese name: Tối ưu Learning Path — Personalized Skill Journey

Core loop:
Profile → Assess → Plan → Learn → Evaluate → Adjust → Repeat
```

### Main AI components

```text
- RAG từ tài liệu học 15 ngày
- Question Generator
- Question Bank
- AI Grading
- Skill Scoring Engine
- Learning Path Recommendation
- Adaptive Learning Loop
```

### Burn rate assumption

Vì chưa có số burn rate chính thức trong file Day 18 của dự án, dùng giả định workshop:

```text
Burn rate giả định: 20.000.000 VND / tháng
Runway giả định: 6 tháng
```

### Impact scoring

| Runway lost | Impact score |
|---:|---:|
| < 1 tháng | 1 |
| 1–2 tháng | 2 |
| 3 tháng | 3 |
| 3–6 tháng | 4 |
| > 6 tháng | 5 |

### Risk score rule

```text
Score = Likelihood × Impact

Score ≥ 15 = KILL ZONE
Score 5–14 = Mitigate / Watch
Score 1–4 = Accept
```

---

# 1. Risk Register Summary

| # | Risk | Type | Likelihood | Impact | Score | Zone |
|---:|---|---|---:|---:|---:|---|
| 1 | AI grading sai skill gap | Customer-facing AI Risk | 4 | 4 | 16 | **KILL ZONE** |
| 2 | Vendor API tăng giá / rate limit | Vendor Risk | 3 | 4 | 12 | Mitigate |
| 3 | Founder / Tech Lead là single point of failure | Founder-bandwidth Risk | 4 | 3 | 12 | Mitigate |

---

# 2. Risk 1 — AI grading sai skill gap

## Type

```text
Customer-facing AI Risk
```

## Risk statement

```text
If AI grading đánh giá sai câu trả lời của học viên vì rubric chưa đủ rõ, gold answer thiếu chuẩn hóa, hoặc LLM chấm quá tự tin,

Then hệ thống cập nhật sai Skill Mastery Profile và đề xuất sai learning path,

Leading to học viên học sai nội dung trong 1–2 tuần, mất niềm tin vào hệ thống cá nhân hóa, tăng churn, và mất khoảng 2 tháng runway để sửa scoring engine, review question bank, chỉnh rubric, và rebuild trust.
```

## Vì sao risk này quan trọng?

Đây là risk nguy hiểm nhất vì nó đánh thẳng vào core value của sản phẩm.

Dự án không chỉ sinh câu hỏi. Nó dùng answer của học viên để:

```text
User Answer
→ Grading AI
→ Skill Scoring
→ Learning Path Engine
→ Plan mới
```

Nếu grading sai, toàn bộ adaptive loop bị nhiễu:

```text
Assess sai
→ Skill gap sai
→ Plan sai
→ Learn sai
→ Evaluate sai tiếp
→ Adjust sai tiếp
```

Một vòng lặp adaptive bị sai mà vẫn tự tin sẽ làm sản phẩm mất niềm tin nhanh hơn cả việc user gặp chatbot nói năng như đang đoán mò có học phí.

## Scoring

| Metric | Score | Reason |
|---|---:|---|
| Likelihood | 4 | MVP dùng AI grading + rubric + question bank, khả năng chấm sai cao nếu chưa có benchmark |
| Impact | 4 | Mất trust, phải sửa engine, question bank, rubric và feedback UX |
| Total Score | 16 | KILL ZONE |

## Zone

```text
KILL ZONE — mitigate ngay tuần này
```

## Mitigation

### Mitigation 1 — Confidence Gate

```text
Không update Skill Mastery Profile nếu confidence_score < 0.75.
```

### Mitigation 2 — Evidence-based Feedback

Mỗi feedback phải có:

```text
- question_id
- rubric_id
- concept_id
- skill_id
- evidence từ answer của user
- score
- confidence_score
```

### Mitigation 3 — Confirmation Question

Nếu câu trả lời ambiguous:

```text
Không kết luận skill gap ngay.
Hỏi thêm 1 câu tương tự để xác nhận.
```

### Mitigation 4 — Human Review Queue

Các case sau phải đưa vào review:

```text
- AI confidence cao nhưng user bấm “Tôi không đồng ý”
- Skill score giảm mạnh sau 1 câu
- Learning path thay đổi lớn chỉ vì 1 session
```

## Owner

```text
Product Owner + AI Engine Owner
```

## Review ritual

```text
Friday 30’ AI Grading Risk Review
```

---

# 3. Risk 2 — Vendor API tăng giá / rate limit

## Type

```text
Vendor Risk
```

## Risk statement

```text
If OpenAI / Anthropic / Gemini tăng giá, giảm rate limit, thay đổi ToS, hoặc timeout trong giờ học cao điểm,

Then hệ thống AI grading, feedback generation và question generation bị chậm, lỗi, hoặc chi phí mỗi learning session tăng mạnh,

Leading to unit economics xấu đi, user bị gián đoạn session, roadmap phải dừng để tối ưu model routing, và mất khoảng 2–3 tháng runway nếu không có fallback.
```

## Vì sao risk này quan trọng?

Dự án Learning Path phụ thuộc vào nhiều tác vụ AI:

```text
- Generate question
- Grade answer
- Explain mistake
- Recommend next concept
- Adjust learning path
```

Nếu mọi thứ đều gọi model đắt hoặc vendor bị giới hạn, sản phẩm sẽ rơi vào tình huống rất startup kinh điển:

```text
User càng dùng nhiều
→ hệ thống càng tốn tiền
→ tăng trưởng càng giống tự đốt nhà để sưởi ấm
```

## Scoring

| Metric | Score | Reason |
|---|---:|---|
| Likelihood | 3 | Vendor thay đổi giá/rate limit không xảy ra mỗi tuần, nhưng rất thực tế |
| Impact | 4 | Nếu không có routing/fallback, chi phí và UX đều bị ảnh hưởng |
| Total Score | 12 | Mitigate |

## Zone

```text
Mitigate — cần Plan B trước khi scale
```

## Mitigation

### Mitigation 1 — Model Routing

```text
- MCQ / Short Answer đơn giản → model rẻ
- Explain / Debug / Design → model mạnh hơn
- Final assessment → model mạnh + confidence check
```

### Mitigation 2 — Cache & Batch

```text
- Cache feedback template theo concept/rubric
- Batch grading các câu không cần real-time
- Không gọi LLM lại nếu answer giống pattern đã có
```

### Mitigation 3 — Rule-based Fallback

Nếu vendor lỗi:

```text
- Vẫn cho user làm bài
- Tạm dùng rule-based scoring
- Hiển thị: "AI feedback chi tiết sẽ được cập nhật sau"
```

### Mitigation 4 — Multi-vendor abstraction

```text
Tạo LLM Provider Interface:

provider = openai | anthropic | gemini | local_model
```

Không hard-code toàn bộ sản phẩm vào một vendor. Ký sinh thì cũng phải biết đường thoát hiểm, chứ không phải ôm API key như ôm chân bàn khi động đất.

## Owner

```text
Tech Lead / AI Infrastructure Owner
```

## Review ritual

```text
Monthly AI Cost + Vendor Risk Review
```

---

# 4. Risk 3 — Founder / Tech Lead là single point of failure

## Type

```text
Founder-bandwidth Risk
```

## Risk statement

```text
If Founder hoặc Tech Lead là người duy nhất hiểu Skill Graph, Rubric Schema, Grading Prompt, AI Engine và Learning Path Logic,

Then khi người đó bận, ốm, thi, hoặc overload, critical bug trong grading/recommendation không ai xử lý kịp,

Leading to AI chấm sai kéo dài nhiều ngày, learning path bị đề xuất sai, roadmap NOW bị delay, và mất khoảng 1 tháng runway do sửa lỗi chậm + giảm trust từ user pilot.
```

## Vì sao risk này quan trọng?

Founder-bandwidth là blindspot kinh điển. Ai cũng nghĩ mình khỏe, mình nhớ hết, mình xử lý được. Và rồi một ngày founder bận, ốm, laptop lỗi, hoặc bị kéo sang việc khác, cả hệ thống đứng nhìn nhau như đàn chim cánh cụt trước cái máy pha cà phê.

## Scoring

| Metric | Score | Reason |
|---|---:|---|
| Likelihood | 4 | Dự án đang nhiều phần do founder/owner nắm context |
| Impact | 3 | Không chết ngay, nhưng incident kéo dài và roadmap delay |
| Total Score | 12 | Mitigate |

## Zone

```text
Mitigate — cần giảm single point of failure trong 1 tuần
```

## Mitigation

### Mitigation 1 — AI Engine Runbook

Tạo file:

```text
/docs/runbooks/ai_engine_debug_runbook.md
```

Nội dung bắt buộc:

```text
- Cách trace 1 user answer
- Cách xem grading log
- Cách tìm rubric_id
- Cách rollback prompt version
- Cách disable recommendation update
```

### Mitigation 2 — Prompt & Rubric Versioning

```text
grading_prompt_v1.0
grading_prompt_v1.1
rubric_short_v1
rubric_debug_v1
rubric_design_v1
```

Không cho prompt sống như sinh vật hoang dã trong Notion.

### Mitigation 3 — Backup Reviewer

Ít nhất 1 người khác có thể:

```text
- Đọc grading log
- Hiểu vì sao score bị sai
- Rollback prompt
- Tắt auto-update learning path
```

### Mitigation 4 — Weekly Knowledge Transfer

Mỗi tuần 30 phút:

```text
Founder/Tech Lead giải thích 1 phần engine:
- Week 1: Grading flow
- Week 2: Skill scoring
- Week 3: Path recommendation
- Week 4: Fallback UX
```

## Owner

```text
Founder + Tech Lead
```

## Review ritual

```text
Weekly 30’ Engine Handoff
```

---

# 5. 2x2 Risk Matrix

```text
Impact
High
  |
  |        [Risk 1]
  |        AI grading sai skill gap
  |        KILL ZONE
  |
  |        [Risk 2]
  |        Vendor API tăng giá / rate limit
  |
  |        [Risk 3]
  |        Founder/Tech Lead single point of failure
  |
Low ------------------------------------------------ Likelihood
      Low                         High
```

## KILL ZONE risk

```text
Risk 1 — AI grading sai skill gap
Score = 16
Priority cho Workshop 3 / Incident Playbook
```

Risk này phải được đưa sang Block 3 để viết playbook:

```text
Tình huống:
9h30 sáng. Một học viên tweet / post screenshot:
"AI Learning Path chấm tôi yếu RAG, bắt học lại Day 7–8, nhưng feedback sai hoàn toàn."
200 shares trong 30 phút.
```

---

# 6. Risk Register bản nộp gọn

```markdown
# risk_register.md

## Project
Tối ưu Learning Path — Personalized Skill Journey

## Burn Rate Assumption
Burn rate giả định: 20.000.000 VND / tháng  
Runway giả định: 6 tháng

---

## Risk 1 — AI grading sai skill gap

- Type: Customer-facing AI Risk
- If: AI grading đánh giá sai câu trả lời của học viên vì rubric chưa đủ rõ, gold answer thiếu chuẩn hóa, hoặc LLM chấm quá tự tin.
- Then: Hệ thống cập nhật sai Skill Mastery Profile và đề xuất sai learning path.
- Leading to: Học viên học sai nội dung trong 1–2 tuần, mất niềm tin vào hệ thống cá nhân hóa, tăng churn, và mất khoảng 2 tháng runway để sửa scoring engine, review question bank, chỉnh rubric và rebuild trust.
- Likelihood: 4
- Impact: 4
- Score: 16
- Zone: KILL ZONE
- Mitigation:
  - Bắt buộc rubric_id, evidence, confidence_score.
  - Không update Skill Mastery Profile nếu confidence_score < 0.75.
  - Hỏi thêm confirmation question khi answer ambiguous.
  - Đưa case user phản hồi “AI chấm sai” vào Human Review Queue.

---

## Risk 2 — Vendor API tăng giá / rate limit

- Type: Vendor Risk
- If: OpenAI / Anthropic / Gemini tăng giá, giảm rate limit, thay đổi ToS, hoặc timeout trong giờ học cao điểm.
- Then: Hệ thống AI grading, feedback generation và question generation bị chậm, lỗi, hoặc chi phí mỗi learning session tăng mạnh.
- Leading to: Unit economics xấu đi, user bị gián đoạn session, roadmap phải dừng để tối ưu model routing, và mất khoảng 2–3 tháng runway nếu không có fallback.
- Likelihood: 3
- Impact: 4
- Score: 12
- Zone: Mitigate
- Mitigation:
  - Model routing theo độ khó câu hỏi.
  - Cache feedback template theo concept/rubric.
  - Batch grading các tác vụ không cần real-time.
  - Rule-based fallback khi vendor lỗi.
  - LLM Provider Interface để đổi vendor.

---

## Risk 3 — Founder / Tech Lead là single point of failure

- Type: Founder-bandwidth Risk
- If: Founder hoặc Tech Lead là người duy nhất hiểu Skill Graph, Rubric Schema, Grading Prompt, AI Engine và Learning Path Logic.
- Then: Khi người đó bận, ốm, thi, hoặc overload, critical bug trong grading/recommendation không ai xử lý kịp.
- Leading to: AI chấm sai kéo dài nhiều ngày, learning path bị đề xuất sai, roadmap NOW bị delay, và mất khoảng 1 tháng runway do sửa lỗi chậm + giảm trust từ user pilot.
- Likelihood: 4
- Impact: 3
- Score: 12
- Zone: Mitigate
- Mitigation:
  - Tạo AI Engine Debug Runbook.
  - Versioning grading prompt và rubric.
  - Có ít nhất 1 backup reviewer.
  - Weekly 30’ Engine Handoff.
```

---

# 7. Checkpoint Workshop 2

| Yêu cầu | Trạng thái |
|---|---|
| Có 1 Vendor risk | Pass |
| Có 1 Customer-facing AI risk | Pass |
| Có 1 Founder-bandwidth risk | Pass |
| Mỗi risk theo If / Then / Leading to | Pass |
| Impact đo bằng tháng runway | Pass |
| Có Likelihood / Impact / Score | Pass |
| Có ít nhất 1 KILL ZONE risk | Pass |
| Có mitigation cụ thể | Pass |

---

## Kết luận

Workshop 2 đạt chuẩn. Risk cần đưa sang Workshop 3 là **AI grading sai skill gap**, vì đây là KILL ZONE risk và đánh trực tiếp vào lõi sản phẩm.
