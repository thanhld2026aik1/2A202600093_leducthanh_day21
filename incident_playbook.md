# incident_playbook.md

## Workshop 3 — Founder Incident Playbook  
## Project: Tối ưu Learning Path — Personalized Skill Journey

---

## 0. Incident scenario

```text
9h30 sáng.

Một học viên đăng screenshot lên Facebook / X:

"AI Learning Path chấm tôi yếu RAG, bắt học lại Day 7–8,
nhưng feedback sai hoàn toàn. Tôi trả lời đúng mà hệ thống vẫn bảo sai."

Bài post có 200 shares / retweets trong 30 phút.
Đang có signal viral.
```

---

## 1. Incident priority

| Mục | Nội dung |
|---|---|
| Incident name | AI grading sai skill gap |
| Risk source | Risk Register Workshop 2 |
| Risk zone | **KILL ZONE** |
| Main damage | Mất trust vào hệ thống đánh giá và learning path cá nhân hóa |
| Founder role | Founder = Incident Commander |
| First 30 minutes goal | Verify nhanh, chặn lỗi lan rộng, trả lời customer bằng founder voice |

Startup seed-stage không có luxury kiểu PR team, incident commander rotation, legal department. Founder chính là người chỉ huy sự cố.

---

# 2. 30-minute response plan

```text
0–5 phút: VERIFY
5–15 phút: STOP THE BLEEDING
15–25 phút: CUSTOMER COMM
25–30 phút: PUBLIC RESPONSE
```

---

# 3. Step 1 — VERIFY, 0–5 phút

## 3.1 Founder check log ở đâu?

Check theo thứ tự:

```text
1. Helicone / LangFuse dashboard
2. Internal grading_logs table
3. learning_session table
4. user_answer table
5. prompt_version / rubric_version log
```

## 3.2 Cần tìm đúng record nào?

Search theo:

```text
- user_id
- session_id
- question_id
- answer_id
- timestamp từ screenshot
- concept_id: day07_rag / day08_rag / chunking / retrieval
```

## 3.3 Query kiểm tra nhanh

```sql
SELECT
  gl.id,
  gl.user_id,
  gl.session_id,
  gl.question_id,
  gl.rubric_id,
  gl.prompt_version,
  gl.model_name,
  gl.raw_score,
  gl.confidence_score,
  gl.feedback_text,
  gl.created_at
FROM grading_logs gl
WHERE gl.user_id = '[affected_user_id]'
ORDER BY gl.created_at DESC
LIMIT 20;
```

## 3.4 Cách verify AI thật hay photoshop?

| Check | Cách làm | Kết luận |
|---|---|---|
| Timestamp | So timestamp trong screenshot với log | Khớp / không khớp |
| Feedback text | So text trong screenshot với `feedback_text` | Khớp / bị sửa |
| Question ID | Kiểm tra câu hỏi có tồn tại không | Có / không |
| Session ID | Kiểm tra user có làm session đó không | Có / không |
| Prompt version | Kiểm tra model có sinh output đó không | Có / không |

## 3.5 Decision sau 5 phút

```text
Nếu screenshot khớp log:
→ Incident thật. Chuyển sang Stop the bleeding.

Nếu screenshot không khớp log:
→ Không accuse user.
→ Public response vẫn bình tĩnh:
   "Tôi đang verify log và sẽ update trong 24h."
```

---

# 4. Step 2 — STOP THE BLEEDING, 5–15 phút

Workshop yêu cầu chọn 1 trong 4 option: **hard / soft / block / tighten**. Với dự án Learning Path, chọn:

```text
Chosen option: SOFT KILL
```

## 4.1 Vì sao chọn Soft Kill?

Không chọn Hard Kill vì nếu tắt toàn bộ AI grading, user không học tiếp được.

Không chọn Block 1 user vì đây không phải user abuse.

Không chỉ Tighten Prompt vì chưa biết lỗi nằm ở prompt, rubric, retrieval hay scoring.

**Soft Kill phù hợp nhất** vì vẫn cho hệ thống chạy nhưng chặn phần nguy hiểm nhất: tự động cập nhật Skill Mastery Profile và Learning Path.

---

## 4.2 Soft Kill action cụ thể

Trong 10 phút đầu, bật feature flag:

```text
AI_GRADING_AUTO_UPDATE=false
LEARNING_PATH_AUTO_ADJUST=false
LOW_CONFIDENCE_FALLBACK=true
HUMAN_REVIEW_QUEUE=true
```

## 4.3 Hệ thống sẽ làm gì sau soft kill?

```text
- User vẫn làm bài bình thường.
- AI vẫn có thể gợi ý feedback nháp.
- Không tự động cập nhật Skill Mastery Profile.
- Không tự động đổi Learning Path.
- Các grading case mới được đưa vào Human Review Queue.
- UI hiển thị: "Feedback AI đang được kiểm tra lại."
```

## 4.4 Fallback UX hiển thị cho user

```text
Chúng tôi đang kiểm tra lại hệ thống chấm điểm AI.

Trong thời gian này:
- Bạn vẫn có thể tiếp tục học.
- Điểm skill mới sẽ được lưu ở trạng thái "pending review".
- Learning Path của bạn chưa bị thay đổi tự động.
- Chúng tôi sẽ cập nhật kết quả sau khi review.
```

---

# 5. Step 3 — CUSTOMER COMM, 15–25 phút

## 5.1 DM cho customer affected

```text
Chào [Tên học viên],

Mình là Thanh, founder của Learning Path AI.

Mình vừa thấy screenshot bạn đăng về việc hệ thống chấm bạn yếu RAG và gợi ý học lại Day 7–8. Mình đã kiểm tra log ban đầu và xem đây là incident nghiêm túc, không phải feedback bình thường.

Việc đã xảy ra:
AI grading có thể đã đánh giá sai câu trả lời của bạn và đưa ra learning path không đúng.

Mình đang làm gì ngay:
- Đã tắt auto-update Skill Mastery Profile.
- Đã tắt auto-adjust Learning Path.
- Đang review lại grading log, rubric và prompt version của session này.
- Mình sẽ tự kiểm tra case của bạn trong hôm nay.

Bù lại cho bạn:
- Nếu bạn đang ở gói trả phí: mình hoàn 100% phí tháng hiện tại.
- Nếu bạn đang ở pilot/free: mình tặng bạn 1 tháng Pro khi bản Pro mở.
- Mình cũng sẽ gửi lại bản đánh giá skill đã được review thủ công cho bạn trong 24h.

Bạn có thể gửi thêm context hoặc câu trả lời gốc tại đây. Mình sẽ xử lý trực tiếp, không đẩy qua support.

Thanh
Founder — Learning Path AI
Email: founder@learningpath.ai
Calendly: [link]
```

## 5.2 Vì sao DM này đạt yêu cầu?

| Yêu cầu Workshop 3 | Đã có |
|---|---|
| Founder personal voice | “Mình là Thanh, founder…” |
| Honest | Nói rõ AI có thể đã đánh giá sai |
| Specific action | Tắt auto-update, review log/rubric/prompt |
| Specific compensation | Hoàn phí tháng / tặng 1 tháng Pro |
| Direct contact | Email founder + Calendly |
| Không corporate | Không dùng câu mẫu PR mơ hồ |

---

# 6. Step 4 — PUBLIC RESPONSE, 25–30 phút

## Public post dưới 280 ký tự

```text
Mình là Thanh, founder Learning Path AI. Mình đã thấy case AI chấm sai skill gap RAG. Đã tắt auto-update Skill Profile và auto-adjust Learning Path để review. Mình đang liên hệ trực tiếp học viên affected và sẽ cập nhật trong 24h.
```

Số ký tự: khoảng 237 ký tự.

## Vì sao public response này đúng?

```text
- Founder đứng ra nói.
- Không đổ lỗi cho model.
- Nói rõ hành động đã làm.
- Không tranh cãi với user.
- Có deadline update 24h.
```

---

# 7. Internal Slack message cho team

```text
@team Incident: AI grading sai skill gap RAG, đang có post viral signal.

Tôi đang handle trực tiếp.

Actions đã làm:
1. AI_GRADING_AUTO_UPDATE=false
2. LEARNING_PATH_AUTO_ADJUST=false
3. HUMAN_REVIEW_QUEUE=true

Tech Lead: kiểm tra grading_logs + prompt_version + rubric_id của affected session.
Product: freeze mọi thay đổi rubric cho đến khi review xong.
Content: chuẩn bị review thủ công câu hỏi liên quan Day 7–8 RAG.

Không ai reply public ngoài founder trong 24h tới.
Update tiếp lúc 11h00.
```

---

# 8. Internal technical checklist

## 8.1 Tech Lead làm ngay

```text
[ ] Export grading log của affected session
[ ] Export user answer gốc
[ ] Export question + gold answer
[ ] Export rubric version
[ ] Export prompt version
[ ] Check RAG context retrieved
[ ] Check confidence_score
[ ] Check có fallback trigger không
[ ] Check learning path có bị auto-adjust không
```

## 8.2 Product Owner làm ngay

```text
[ ] Review feedback text AI đã hiển thị
[ ] Xác định câu nào gây hiểu nhầm
[ ] Kiểm tra UX có giải thích evidence không
[ ] Kiểm tra có nút "Tôi không đồng ý" không
[ ] Ghi incident vào risk log
```

## 8.3 Content/Rubric owner làm ngay

```text
[ ] Review câu hỏi liên quan RAG
[ ] Review gold answer
[ ] Review rubric scoring
[ ] Xác định user đúng/sai theo human review
[ ] Đề xuất chỉnh rubric nếu cần
```

---

# 9. 24-hour follow-up plan

## Trong 24h phải có

```text
[ ] Root cause sơ bộ
[ ] Manual review cho affected user
[ ] Decision: sửa prompt / sửa rubric / sửa RAG retrieval / sửa UX
[ ] Public update ngắn
[ ] Internal postmortem note
```

## Public update sau 24h

```text
Update: case AI grading sai skill gap RAG đã được review. Root cause sơ bộ là [rubric/prompt/retrieval]. Chúng tôi đã giữ Learning Path của học viên ở trạng thái cũ, không auto-update. Bản fix đầu tiên đã deploy và sẽ có postmortem ngắn sau khi kiểm tra thêm.
```

---

# 10. Postmortem template

```markdown
# Incident Postmortem — AI grading sai skill gap RAG

## 1. Summary
- Incident date:
- Affected user:
- Affected feature:
- Severity:
- Runway impact estimate:

## 2. Timeline
- 09:30 User post screenshot
- 09:35 Founder verify log
- 09:45 Soft kill enabled
- 09:55 Customer DM sent
- 10:00 Public response posted

## 3. Root cause
- [ ] Prompt issue
- [ ] Rubric issue
- [ ] RAG retrieval issue
- [ ] Question design issue
- [ ] Confidence gate missing
- [ ] UX explanation missing

## 4. What went well
- Logs available
- Feature flags worked
- Founder responded within 30 minutes

## 5. What went wrong
- AI feedback too confident
- Evidence not clear enough
- Fallback did not trigger

## 6. Action items
| Action | Owner | Deadline |
|---|---|---|
| Add confidence threshold | Tech Lead | DD/MM |
| Rewrite RAG rubric | Content Owner | DD/MM |
| Add "I disagree" feedback button | Product | DD/MM |
| Add post-review confirmation question | AI Engine Owner | DD/MM |
```

---

# 11. One-page incident playbook bản nộp gọn

```markdown
# incident_playbook.md

## Project
Tối ưu Learning Path — Personalized Skill Journey

## Incident
AI grading sai skill gap RAG, user post screenshot viral signal.

## 0–5 phút: VERIFY
Check:
- Helicone / LangFuse dashboard
- grading_logs table
- learning_session table
- user_answer table
- prompt_version / rubric_version

Verify screenshot:
- Timestamp khớp log?
- Feedback text khớp?
- Question ID tồn tại?
- Session ID tồn tại?
- User có làm session đó không?

Decision:
- Nếu khớp log → incident thật.
- Nếu không khớp → vẫn bình tĩnh, không accuse user.

## 5–15 phút: STOP THE BLEEDING
Chosen option: SOFT KILL

Bật feature flags:
- AI_GRADING_AUTO_UPDATE=false
- LEARNING_PATH_AUTO_ADJUST=false
- LOW_CONFIDENCE_FALLBACK=true
- HUMAN_REVIEW_QUEUE=true

Lý do:
- Không tắt toàn bộ app.
- User vẫn học tiếp.
- Chặn lỗi lan sang Skill Profile và Learning Path.
- Cho phép review thủ công.

## 15–25 phút: CUSTOMER COMM
DM:

Chào [Tên học viên],

Mình là Thanh, founder của Learning Path AI.

Mình vừa thấy screenshot bạn đăng về việc hệ thống chấm bạn yếu RAG và gợi ý học lại Day 7–8. Mình đã kiểm tra log ban đầu và xem đây là incident nghiêm túc.

Việc đã xảy ra:
AI grading có thể đã đánh giá sai câu trả lời của bạn và đưa ra learning path không đúng.

Mình đang làm gì ngay:
- Đã tắt auto-update Skill Mastery Profile.
- Đã tắt auto-adjust Learning Path.
- Đang review lại grading log, rubric và prompt version của session này.
- Mình sẽ tự kiểm tra case của bạn trong hôm nay.

Bù lại cho bạn:
- Nếu bạn đang ở gói trả phí: mình hoàn 100% phí tháng hiện tại.
- Nếu bạn đang ở pilot/free: mình tặng bạn 1 tháng Pro khi bản Pro mở.
- Mình sẽ gửi lại bản đánh giá skill đã được review thủ công trong 24h.

Thanh
Founder — Learning Path AI
founder@learningpath.ai

## 25–30 phút: PUBLIC RESPONSE
Mình là Thanh, founder Learning Path AI. Mình đã thấy case AI chấm sai skill gap RAG. Đã tắt auto-update Skill Profile và auto-adjust Learning Path để review. Mình đang liên hệ trực tiếp học viên affected và sẽ cập nhật trong 24h.

## 24h Follow-up
- Root cause sơ bộ
- Manual review cho affected user
- Fix prompt/rubric/RAG/UX
- Public update
- Internal postmortem
```

---

# 12. Checkpoint Workshop 3

| Yêu cầu | Trạng thái |
|---|---|
| Verify step cụ thể | Pass |
| Có tool/log cụ thể | Pass |
| Có cách phân biệt AI thật vs photoshop | Pass |
| Chọn 1 stop-the-bleeding option | Pass |
| Có lý do chọn option | Pass |
| Customer comm founder voice | Pass |
| Compensation cụ thể | Pass |
| Public response dưới 280 ký tự | Pass |
| Có thể làm theo lúc 3h sáng | Pass |

---

## Kết luận

Workshop 3 đạt chuẩn. File này có thể dùng trực tiếp làm `incident_playbook.md`.
