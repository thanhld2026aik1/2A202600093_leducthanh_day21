# rules_rails_ritual.md

## Workshop 1 — Build 3R’s  
## Project: Tối ưu Learning Path — Personalized Skill Journey

---

## 0. Risk lớn nhất được chọn

### Risk name

**AI đánh giá sai skill gap và đề xuất learning path sai nhưng trình bày quá tự tin.**

### Vì sao đây là risk lớn nhất?

Dự án này không chỉ trả lời câu hỏi học tập. Nó **đánh giá năng lực**, **xác định skill gap**, **đề xuất lộ trình học**, rồi **điều chỉnh path theo thời gian thực**. Nếu AI chấm sai hoặc gợi ý sai, user sẽ mất niềm tin rất nhanh.

Risk này nguy hiểm hơn “AI trả lời sai một câu hỏi” vì nó ảnh hưởng trực tiếp đến core value của sản phẩm:

```text
Assess sai
→ Skill gap sai
→ Plan sai
→ User học sai phần cần học
→ Evaluate sai tiếp
→ Adaptive loop bị nhiễu
→ User mất niềm tin / churn
```

Nói cách khác: nếu phần này sai, sản phẩm không còn là “Personalized Learning Path Optimizer”, mà thành “máy chỉ đường lạc nhưng nói giọng rất tự tin”.

---

## 1. Kế thừa từ Day 16–20

| Ngày | Nội dung đã có | Workshop 1 Day 21 kế thừa như thế nào |
|---|---|---|
| Day 16 | Customer + Need | Học viên AI thực chiến có learning path cố định, không biết skill gap |
| Day 17 | PRD + Fallback UX | AI phải có fallback khi không chắc; user được quyền chỉnh path |
| Day 18 | Cost / Unit Economics | Rails phải nhẹ, dưới $500/tháng, không chơi hệ enterprise đốt tiền cho sang |
| Day 19 | Trust / Early Adopter | User phải tin hệ thống chấm đúng, giải thích được, không phán bừa |
| Day 20 | Roadmap / Dependency | Governance phải gắn vào roadmap NOW, đặc biệt khi bắt đầu AI grading thật |

Day 21 yêu cầu 3R’s gồm:

- **Rules:** luật vận hành ngắn, rõ, founder viết, dễ đọc.
- **Rails:** stack kỹ thuật tự động chặn lỗi, log, audit, fallback.
- **Ritual:** hành vi định kỳ của founder/team để phát hiện risk sớm.

---

# R1 — RULES

## AI Learning Safety Rules — v1

**Last updated:** YYYY-MM-DD  
**Owner:** Founder / Product Owner  
**Applies to:** AI grading, skill assessment, learning path recommendation, feedback generation

---

## 1. Cấm cụ thể

```text
KHÔNG được để AI tự động kết luận mastery level, skill gap, hoặc learning path cuối cùng nếu response không có đủ 3 điều kiện:

1. Có rubric_id rõ ràng
2. Có evidence từ answer/session của user
3. Có confidence_score >= threshold đã định nghĩa
```

Ví dụ cấm:

```text
Sai:
"Bạn yếu RAG, nên học lại Day 7–8."

Đúng:
"Dựa trên 3 câu sai về chunking và retrieval, hệ thống gợi ý bạn ôn lại Day 7 phần Chunking. Confidence: 0.82. Bạn có thể giữ, chỉnh hoặc bỏ gợi ý này."
```

---

## 2. Allowed alternative

Nếu AI không đủ tự tin, hệ thống phải dùng fallback:

```text
Allowed alternative:

- Dùng rule-based rubric scoring trước.
- Nếu confidence_score < 0.75:
  → Không kết luận skill gap cuối cùng.
  → Hiển thị trạng thái: "Chưa đủ dữ liệu để kết luận chắc."
  → Hỏi thêm 1–2 câu xác nhận.
  → Cho user chọn: [Làm thêm câu xác nhận] [Giữ plan hiện tại] [Tự chỉnh path]
```

Tool / vendor được dùng:

| Mục đích | Tool | Cost dự kiến |
|---|---|---:|
| LLM grading có log | OpenAI API / Claude API qua Helicone proxy | Theo usage |
| Log prompt / response | Helicone free tier hoặc LangFuse OSS | $0–50/tháng |
| Rule-based rubric fallback | Internal scoring engine | $0 |
| User override path | Product UI / DB state | $0 ngoài dev cost |

---

## 3. Hậu quả vi phạm

```text
Nếu team member deploy grading / recommendation flow mà không có rubric_id, evidence, confidence_score hoặc fallback:

Lần 1:
- Founder review 1-1
- Rollback feature
- Ghi incident note vào risk log

Lần 2:
- Mất quyền merge vào AI engine branch trong 2 tuần
- Bắt buộc review qua Product Owner + Tech Lead

Lần 3:
- Remove khỏi AI grading/recommendation ownership
```

Không dùng câu “sẽ xử lý theo quy định”. Câu đó quá mơ hồ để tạo hành vi đúng.

---

## 4. Update mechanism

```text
Rules được lưu tại:

/docs/governance/ai_learning_safety_rules.md

Update khi có một trong các sự kiện:
- Có grading incident
- User report: "AI chấm sai / path không đúng"
- Rubric thay đổi
- Question type mới được thêm vào
- Model / vendor thay đổi
- Mỗi Friday Risk Review nếu phát hiện gap
```

Owner update:

```text
Founder / Product Owner cập nhật.
Tech Lead review phần implementation.
Không chờ legal review trừ khi có dữ liệu cá nhân / compliance issue.
```

---

# R2 — RAILS

## Rails mục tiêu

Mục tiêu của Rails là **không tin con người sẽ nhớ hết rule**. Rails phải tự động log, chặn, fallback, và bắt hệ thống giải thích được vì sao AI chấm như vậy.

---

## Rail 1 — LLM Observability & Grading Audit Log

| Thành phần | Cấu hình |
|---|---|
| Tool | Helicone free tier hoặc LangFuse OSS |
| Cost | $0–50/tháng |
| Mục đích | Log toàn bộ prompt/response khi AI grading, feedback, recommendation |
| Chặn risk nào | AI chấm sai nhưng không trace được vì sao |
| Setup time | 0.5–1 ngày |

### Cần log tối thiểu

```json
{
  "user_id": "u_001",
  "session_id": "s_2026_001",
  "question_id": "q_day08_chunking_001",
  "answer_id": "a_001",
  "rubric_id": "rubric_short_v1",
  "concept_id": "day08_rag_chunking",
  "skill_id": "rag_pipeline",
  "llm_model": "gpt-4.1-mini",
  "prompt_version": "grading_prompt_v1.0",
  "raw_score": 0.68,
  "confidence_score": 0.71,
  "fallback_triggered": true,
  "final_feedback_shown": "Chưa đủ dữ liệu để kết luận chắc. Làm thêm 1 câu xác nhận?"
}
```

### Pass condition

```text
Mỗi feedback hoặc skill update đều truy ngược được:
- AI dựa vào câu trả lời nào?
- Dùng rubric nào?
- Confidence bao nhiêu?
- Có fallback không?
- User có override không?
```

---

## Rail 2 — Confidence Gate + Rule-based Fallback

| Thành phần | Cấu hình |
|---|---|
| Tool | Internal scoring middleware |
| Cost | $0 ngoài dev cost |
| Mục đích | Chặn AI tự động update skill/path khi confidence thấp |
| Chặn risk nào | Skill gap sai, plan sai, user mất trust |
| Setup time | 1–2 ngày MVP |

### Rule kỹ thuật

```pseudo
function evaluateAnswer(answer, rubric, llm_result):
    score = llm_result.score
    confidence = llm_result.confidence
    evidence = llm_result.evidence

    if missing(rubric.id) or missing(evidence):
        return fallback("INSUFFICIENT_EVIDENCE")

    if confidence < 0.75:
        return fallback("LOW_CONFIDENCE")

    if score_delta_affects_learning_path(score):
        require_user_confirmation = true

    return {
        status: "AI_SUGGESTED",
        score,
        confidence,
        evidence,
        user_action_required: require_user_confirmation
    }
```

### Fallback UX

```text
Khi confidence_score < 0.75:

Hiển thị:
"AI chưa đủ chắc để kết luận bạn yếu skill này.
Lý do: câu trả lời chưa đủ evidence hoặc có nhiều cách hiểu."

Actions:
[ Làm thêm 1 câu xác nhận ]
[ Giữ learning path hiện tại ]
[ Tự chỉnh path ]
```

---

## Tổng cost RAILS

| Rail | Tool | Cost |
|---|---|---:|
| LLM log / audit | Helicone free hoặc LangFuse OSS | $0–50/tháng |
| Confidence gate / fallback | Internal middleware | $0 |
| GitHub branch protection | GitHub | $0 |
| Pre-launch prompt review checklist | Notion / GitHub PR template | $0 |

**Tổng:** khoảng **$0–50/tháng**.

Kết luận: dưới $500/tháng, phù hợp seed-stage.

---

# R3 — RITUAL

## Weekly Ritual: Friday 30’ AI Grading Risk Review

| Thành phần | Nội dung |
|---|---|
| Tên ritual | Friday 30’ AI Grading Risk Review |
| Tần suất | Mỗi tuần |
| Người tham gia | Founder / Product Owner, Tech Lead, người phụ trách content/rubric |
| Thời lượng | 30 phút |
| Công cụ | Dashboard log + Notion risk log |
| Output | 3 quyết định: giữ rule, sửa prompt/rubric, thêm fallback case |

---

## Agenda 30 phút

### 0–5 phút: Xem dashboard

```text
- Có bao nhiêu feedback bị user phản hồi "không đúng"?
- Có bao nhiêu case confidence_score < 0.75?
- Có bao nhiêu case user override learning path?
- Concept nào bị sai nhiều nhất?
```

### 5–15 phút: Review 3 case xấu nhất

Chọn 3 case:

```text
1. AI chấm sai nhưng confidence cao
2. User override path do thấy không đúng
3. Feedback khiến user không hiểu vì sao bị trừ điểm
```

Với mỗi case, hỏi:

```text
- Sai do câu hỏi?
- Sai do rubric?
- Sai do prompt?
- Sai do retrieval/RAG?
- Sai do user answer ambiguous?
- Sai do model hallucinate?
```

### 15–25 phút: Quyết định action

Mỗi tuần chỉ chọn tối đa 3 action:

```text
- Update rubric
- Update grading prompt
- Add fallback trigger
- Add confirmation question
- Remove / rewrite bad question
- Add concept evidence requirement
```

### 25–30 phút: Ghi risk log

```text
File update:
/docs/governance/weekly_ai_grading_review.md

Format:
- Incident / case
- Root cause
- Action
- Owner
- Deadline
```

---

## Founder question hàng tuần

Founder hỏi team:

```text
"Tuần này có case nào AI chấm hoặc gợi ý path mà nếu user screenshot đăng lên Facebook, mình không defend được không?"
```

Founder hỏi user trong Customer Friday:

```text
"Có lần nào bạn thấy hệ thống đánh giá bạn sai, hoặc gợi ý học lại phần không cần thiết không? Lúc đó bạn có còn tin hệ thống không?"
```

---

# 4. Self-check

## 4.1 Tổng cost Rails dưới $500/tháng?

```text
Có.
Estimated cost: $0–50/tháng.
```

Breakdown:

```text
Helicone / LangFuse: $0–50
Internal confidence gate: $0 ngoài dev cost
Notion / GitHub checklist: $0
GitHub branch protection: $0
```

## 4.2 Ritual implement được trong 1 tuần?

```text
Có.
```

Việc cần làm trong 1 tuần:

```text
Day 1:
- Tạo file ai_learning_safety_rules.md
- Thêm checklist vào GitHub PR template

Day 2:
- Thêm fields: rubric_id, confidence_score, evidence, fallback_triggered vào mock FeedbackResult

Day 3:
- Setup Helicone hoặc LangFuse

Day 4:
- Thêm confidence gate vào grading flow mock

Day 5:
- Chạy Friday 30’ AI Grading Risk Review lần đầu
```

---

# 5. Bản tóm tắt nộp nhanh

```markdown
# rules_rails_ritual.md

## Project
Tối ưu Learning Path — Personalized Skill Journey

## Chosen Risk
AI đánh giá sai skill gap và đề xuất learning path sai nhưng trình bày quá tự tin.

## R1 — Rules
- KHÔNG cho AI tự động kết luận mastery level / skill gap / learning path nếu thiếu rubric_id, evidence, confidence_score >= 0.75.
- Nếu confidence_score < 0.75, AI phải hiển thị "chưa đủ dữ liệu", hỏi thêm câu xác nhận hoặc cho user giữ/chỉnh path.
- Nếu deploy grading/recommendation flow thiếu fallback: lần 1 founder review + rollback; lần 2 mất quyền merge AI engine branch 2 tuần.
- Rules update tại /docs/governance/ai_learning_safety_rules.md sau mỗi incident, thay đổi rubric, model, question type hoặc Friday Risk Review.

## R2 — Rails
1. Helicone / LangFuse log toàn bộ LLM grading prompt-response.
   Cost: $0–50/month.
2. Internal Confidence Gate + Rule-based Fallback.
   Cost: $0 ngoài dev cost.

## R3 — Ritual
Weekly Friday 30’ AI Grading Risk Review.
Founder question:
"Tuần này có case nào AI chấm hoặc gợi ý path mà nếu user screenshot đăng lên Facebook, mình không defend được không?"

Customer Friday question:
"Có lần nào bạn thấy hệ thống đánh giá bạn sai, hoặc gợi ý học lại phần không cần thiết không?"

## Self-check
- Rails cost: $0–50/month < $500/month.
- Implementable in 1 week: Yes.
```

---

# 6. Đánh giá theo rubric Workshop 1

| Tiêu chí | Trạng thái |
|---|---|
| Rules có vendor/action cụ thể | Pass |
| Có allowed alternative | Pass |
| Có consequence rõ | Pass |
| Có update mechanism | Pass |
| Rails có tool cụ thể + cost | Pass |
| Rails dưới $500/tháng | Pass |
| Ritual có câu hỏi founder cụ thể | Pass |
| Implement được trong 1 tuần | Pass |

---

## Kết luận

Workshop 1 đạt chuẩn nộp Day 21. File này có thể dùng trực tiếp làm `rules_rails_ritual.md` trong governance package của dự án **Tối ưu Learning Path**.
