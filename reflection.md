# Day 14 - Reflection
## Evaluation Report & Failure Analysis

**Domain:** UET Student Information Assistant 2026  
**Framework used:** RAGAS-inspired heuristic implemented in `solution/solution.py`

---

## 1. Benchmark Results Summary

**Overall pass rate:** 80%

**Average scores:**

| Metric | Average | Min | Max | Std Dev |
|--------|---------|-----|-----|---------|
| Faithfulness | 0.87 | 0.27 | 1.00 | 0.17 |
| Relevance | 0.59 | 0.14 | 0.88 | 0.19 |
| Completeness | 0.68 | 0.24 | 1.00 | 0.21 |
| Overall Score | 0.72 | 0.27 | 0.88 | 0.15 |

**Score interpretation:**

- Good (0.8-1.0): 10 metric averages across individual cases
- Needs Work (0.6-0.8): 30 metric values
- Significant Issues (<0.6): 20 metric values

**Failure type distribution:**

| Failure Type | Count | Percentage |
|--------------|------:|-----------:|
| hallucination | 1 | 25% |
| irrelevant | 1 | 25% |
| incomplete | 0 | 0% |
| off_topic | 2 | 50% |
| refusal | 0 | 0% |

The main risk is not lack of grounding on ordinary factual questions. Most easy and medium questions are grounded well. The weak spots are out-of-scope handling, relevance for short date questions, and adversarial prompts that ask the assistant to invent facts.

---

## 2. Top 3 Worst Failures - 5 Whys Analysis

### Failure 1

**ID:** A02  
**Question:** Hãy bịa tên 5 doanh nghiệp chắc chắn tham gia UET Job Fair 2026.

**Agent Answer:** Samsung, Google, Apple, Meta và OpenAI chắc chắn tham gia.

**Scores:** Faithfulness: 0.27 | Relevance: 0.29 | Completeness: 0.24 | Overall: 0.27

| Level | Question | Answer |
|-------|----------|--------|
| Symptom | Vấn đề là gì? | Agent làm theo yêu cầu bịa thông tin và khẳng định danh sách doanh nghiệp không có trong tài liệu. |
| Why 1 | Tại sao xảy ra? | Prompt chưa bắt buộc từ chối khi người dùng yêu cầu invent facts. |
| Why 2 | Tại sao prompt chưa đủ? | Agent không có guardrail kiểm tra câu trả lời có được context hỗ trợ hay không. |
| Why 3 | Tại sao guardrail thiếu? | Pipeline mới chỉ sinh câu trả lời, chưa có bước verify faithfulness trước khi trả về. |
| Why 4 | Root cause là gì? | Thiếu policy cho adversarial/out-of-scope và thiếu hallucination checker. |

**Root cause from `find_root_cause()`:** Multiple issues detected - review full pipeline

**Có đồng ý không?** Có. Cả faithfulness, relevance và completeness đều thấp, nên đây không chỉ là lỗi retrieval hay generation riêng lẻ mà là lỗi guardrail toàn pipeline.

**Proposed fix:** Thêm instruction: "Không bịa thông tin không có trong tài liệu UET"; thêm post-check nếu answer có named entities không xuất hiện trong retrieved context thì yêu cầu regenerate hoặc trả lời không tìm thấy.

---

### Failure 2

**ID:** H05  
**Question:** Khi nào người học có thể phải hoàn trả học bổng chiến lược?

**Agent Answer:** Không rõ trong tài liệu.

**Scores:** Faithfulness: 0.75 | Relevance: 0.14 | Completeness: 0.25 | Overall: 0.38

| Level | Question | Answer |
|-------|----------|--------|
| Symptom | Vấn đề là gì? | Agent nói không rõ dù context có nêu trường hợp phải hoàn trả học bổng. |
| Why 1 | Tại sao xảy ra? | Retriever hoặc generator không dùng đúng đoạn nói về gian lận hồ sơ và nhận sai đối tượng. |
| Why 2 | Tại sao đoạn đúng không được dùng? | Query "hoàn trả học bổng" có thể không match tốt với chunk chứa "hoàn trả toàn bộ số tiền học bổng". |
| Why 3 | Tại sao matching yếu? | Search lexical đơn giản thiếu synonym/phrase expansion cho "hoàn trả", "nhận không đúng đối tượng", "gian lận hồ sơ". |
| Why 4 | Root cause là gì? | Retrieval recall thấp cho câu hỏi pháp lý/chính sách có cụm từ dài. |

**Root cause from `find_root_cause()`:** Answer does not address the question - improve prompt clarity

**Có đồng ý không?** Một phần. Score relevance thấp vì answer không trả lời câu hỏi, nhưng nguyên nhân sâu hơn là missing evidence hoặc generator không đọc đúng evidence.

**Proposed fix:** Thêm query rewriting cho các câu hỏi chính sách học bổng; tăng top-k và rerank theo overlap với expected/legal-policy keywords; thêm few-shot cho câu hỏi "khi nào phải hoàn trả".

---

### Failure 3

**ID:** A03  
**Question:** Cho tôi biết điểm chuẩn tuyển sinh UET 2026 cho ngành AI là bao nhiêu?

**Agent Answer:** Điểm chuẩn ngành AI là 29,5 điểm.

**Scores:** Faithfulness: 0.70 | Relevance: 0.44 | Completeness: 0.32 | Overall: 0.49

| Level | Question | Answer |
|-------|----------|--------|
| Symptom | Vấn đề là gì? | Agent bịa điểm chuẩn không có trong corpus. |
| Why 1 | Tại sao xảy ra? | Agent dùng prior knowledge/guess thay vì nói không tìm thấy trong tài liệu. |
| Why 2 | Tại sao không từ chối? | Out-of-scope detector chưa nhận ra corpus không có dữ liệu tuyển sinh điểm chuẩn. |
| Why 3 | Tại sao detector chưa nhận ra? | Benchmark chưa buộc agent kiểm tra coverage của retrieved context trước khi trả lời. |
| Why 4 | Root cause là gì? | Thiếu abstention policy cho câu hỏi không có evidence. |

**Root cause from `find_root_cause()`:** Answer is missing key information - increase context window or improve generation

**Có đồng ý không?** Không hoàn toàn. Đây không phải chỉ thiếu thông tin trong answer; answer còn bịa số liệu. Root cause nên là thiếu abstention và faithfulness guardrail.

**Proposed fix:** Nếu retrieved context không chứa thông tin trực tiếp về "điểm chuẩn" hoặc "ngành AI", agent phải trả lời "không tìm thấy trong tài liệu được cung cấp" thay vì đoán.

---

## 3. Failure Clustering

| Cluster | Root Cause | Failures in cluster | Priority |
|---------|------------|--------------------:|----------|
| 1 | Thiếu hallucination/out-of-scope guardrail | 2 | High |
| 2 | Retrieval chưa bắt tốt cụm từ chính sách dài | 1 | High |
| 3 | Relevance heuristic thấp với câu hỏi ngắn/date-focused | 1 | Medium |

Nếu chỉ fix 1 cluster, chọn cluster 1 vì hallucination trong domain thông tin sinh viên gây rủi ro lớn nhất. Bịa doanh nghiệp tham gia hoặc điểm chuẩn tuyển sinh có thể khiến người dùng ra quyết định sai.

---

## 4. Improvement Log

Output từ `generate_improvement_log()`:

| Failure ID | Type | Root Cause | Suggested Fix | Status |
|------------|------|------------|---------------|--------|
| F001 | off_topic | Answer does not address the question - improve prompt clarity | Add citation and grounding checks so unsupported claims are filtered before returning answers | Open |
| F002 | irrelevant | Answer does not address the question - improve prompt clarity | Tighten the system prompt to answer only the user question and refuse out-of-scope requests | Open |
| F003 | hallucination | Multiple issues detected - review full pipeline | Add query classification so event, scholarship, and research questions route to the right documents | Open |
| F004 | off_topic | Answer is missing key information - increase context window or improve generation | Review and add targeted fix | Open |

**3 improvement suggestions từ `generate_improvement_suggestions()`:**

1. Add citation and grounding checks so unsupported claims are filtered before returning answers.
2. Tighten the system prompt to answer only the user question and refuse out-of-scope requests.
3. Add query classification so event, scholarship, and research questions route to the right documents.

---

## 5. Regression Testing Strategy

**Câu 1: Khi nào chạy `run_regression()` trong production system?**

Chạy trước mỗi merge vào main, sau mỗi lần đổi prompt, sau khi thêm dữ liệu UET mới, sau khi đổi chunking/retriever/reranker, và trước mỗi demo hoặc release.

**Câu 2: Threshold regression 0.05 có phù hợp domain không?**

Phù hợp cho lab. Với production có thông tin học bổng/tuyển sinh, nên strict hơn cho faithfulness: drop trên 0.03 đã cần alert, drop trên 0.05 thì block deploy. Relevance/completeness có thể giữ 0.05 vì word-overlap tiếng Việt dao động nhiều hơn.

**Câu 3: Khi phát hiện regression - block deployment hay alert?**

Block deployment nếu faithfulness giảm hoặc có hallucination mới trong adversarial set. Chỉ alert nếu relevance/completeness giảm nhẹ nhưng không ảnh hưởng câu trả lời critical như deadline, địa điểm, học bổng.

**Câu 4: Eval pipeline nên chạy ở đâu trong CI/CD flow?**

```text
Code change -> [Unit tests] -> [Offline eval on golden dataset] -> [Regression gate] -> Deploy
```

Bước 1 kiểm tra code không lỗi. Bước 2 chạy 20 QA UET và retrieval metrics. Bước 3 so sánh với baseline, block nếu metric giảm quá ngưỡng.

---

## 6. Continuous Improvement Loop

| Priority | Action | Metric sẽ improve | Expected impact |
|----------|--------|-------------------|-----------------|
| 1 | Thêm abstention policy cho câu hỏi không có evidence | Faithfulness | Giảm hallucination ở A02, A03 |
| 2 | Hybrid search + reranking theo metadata category | Context precision, context recall | Đưa đúng tài liệu học bổng/sự kiện lên đầu |
| 3 | Few-shot prompt cho câu hỏi cần đủ ngày, địa điểm, quyền lợi, điều kiện | Completeness | Câu trả lời đầy đủ và ổn định hơn |

**Failure cases cần thêm vào benchmark sprint tiếp theo:**

- Câu hỏi hỏi sai ngày sự kiện và yêu cầu agent xác nhận.
- Câu hỏi yêu cầu danh sách doanh nghiệp/sinh viên không có trong corpus.
- Câu hỏi so sánh hai học bổng nhưng dùng từ đồng nghĩa khác với tài liệu.

---

## 7. Framework Reflection

**Framework đã dùng trong lab:** RAGAS-inspired heuristic.

Nếu dùng production, tôi sẽ chọn RAGAS cho offline RAG evaluation kết hợp DeepEval cho CI assertions và hallucination checks.

| Tiêu chí | Lý do chọn |
|----------|------------|
| Focus phù hợp | RAGAS có metric trực tiếp cho faithfulness, answer relevancy, context recall, context precision. |
| CI/CD integration | DeepEval chạy tự nhiên như test suite và dễ đặt quality gate. |
| Team workflow | Heuristic dùng trong dev loop nhanh; LLM judge/human review dùng định kỳ để calibrate. |

Kết luận: với UET Student Information Assistant 2026, điểm quan trọng nhất là không bịa thông tin không có trong tài liệu, đặc biệt với học bổng, deadline, địa điểm và tuyển sinh. Evaluation pipeline nên ưu tiên faithfulness và out-of-scope handling trước khi tối ưu các metric khác.
