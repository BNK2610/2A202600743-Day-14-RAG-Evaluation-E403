# Day 14 - Exercises
## AI Evaluation & Benchmarking | Lab Worksheet

**Domain:** UET Student Information Assistant 2026  
**Corpus:** 9 Markdown files in `data/` about UET 2026 events, scholarships, research, AI, APIO, job fair, and semiconductor activities.

---

## Part 1 - Warm-up

### Exercise 1.1 - RAGAS Metric Thresholds

| Metric | Acceptable Low Score Scenario | Critical Low Score Scenario | Action Required |
|--------|--------------------------------|-----------------------------|-----------------|
| Faithfulness | Câu trả lời tóm tắt rộng, có vài từ không nằm trong context nhưng không thêm sự kiện mới. | Agent bịa ngày, địa điểm, số suất học bổng hoặc tên doanh nghiệp không có trong tài liệu. | Thêm citation guardrail, bắt buộc trả lời dựa trên context, chặn unsupported claims. |
| Answer Relevancy | Câu hỏi rộng, answer đúng chủ đề nhưng chưa dùng lại nhiều từ khóa của câu hỏi. | Hỏi học bổng V-STT nhưng trả lời Job Fair hoặc hội nghị nghiên cứu. | Cải thiện query understanding, prompt trả lời đúng intent, routing theo category. |
| Context Recall | Câu hỏi chỉ cần một phần thông tin, chunk retrieve thiếu vài chi tiết phụ. | Retriever không lấy chunk chứa ngày, địa điểm, điều kiện hoặc quyền lợi chính. | Tăng top-k, hybrid search, query rewriting, kiểm tra chunking. |
| Context Precision | Retriever lấy đủ evidence nhưng noise đứng trước. | Top context toàn bài không liên quan, làm generator trả lời sai. | Reranking, metadata filtering theo category/date/source. |
| Completeness | Answer ngắn, đủ ý chính nhưng thiếu một vài chi tiết phụ. | Answer bỏ sót điều kiện, quyền lợi, mức tiền hoặc mốc thời gian bắt buộc. | Few-shot complete answers, tăng context window, yêu cầu trả lời theo checklist. |

### Exercise 1.2 - Position Bias in LLM-as-Judge

**Câu 1:** Thiết kế experiment phát hiện position bias:

Condition A đặt response tốt ở vị trí đầu và response kém ở vị trí sau. Condition B đảo thứ tự nhưng giữ nguyên nội dung. Chạy judge trên cùng một rubric ít nhất 30 cặp câu trả lời. Nếu response ở vị trí đầu thường được điểm cao hơn dù nội dung không đổi, có dấu hiệu position bias.

**Câu 2:** Fix verbosity bias trong rubric:

Rubric cần nói rõ câu trả lời dài không tự động được điểm cao. Điểm cao chỉ dành cho câu trả lời đúng, đủ, có căn cứ trong tài liệu và không thêm chi tiết không được hỗ trợ. Có thể thêm tiêu chí phạt verbosity: dài nhưng lặp lại hoặc lan man sẽ giảm clarity/relevance.

**Câu 3:** Vì sao cần calibrate against human:

Human review là mốc chuẩn để phát hiện judge quá dễ, quá nghiêm hoặc thiên lệch. Với domain UET, human có thể xác nhận câu trả lời có thật sự đúng theo tài liệu, không bịa ngày/số liệu, và không diễn giải quá xa khỏi nguồn.

### Exercise 1.3 - Evaluation trong CI/CD

| Metric | Threshold block deploy | Lý do |
|--------|------------------------|-------|
| Faithfulness | 0.70 | Domain thông tin sinh viên cần tránh bịa sự kiện, học bổng, thời hạn. |
| Answer Relevancy | 0.60 | Câu trả lời phải đúng intent, nhưng metric word-overlap tiếng Việt có thể hơi khắt khe. |
| Completeness | 0.65 | Cần đủ các chi tiết quan trọng như ngày, địa điểm, đối tượng, quyền lợi. |

Offline eval nên chạy trước mỗi merge vào main, sau mỗi prompt change, sau khi thêm dữ liệu mới hoặc trước demo. Online eval dùng khi hệ thống đã có traffic thật để theo dõi feedback, câu hỏi mới và drift dữ liệu.

---

## Part 2 - Core Coding

Đã implement toàn bộ TODO trong `template.py`, copy sang `solution/solution.py`, và chạy:

```bash
.venv\Scripts\python.exe -m pytest tests/ -v
```

Kết quả: **39 passed**.

---

## Part 3 - Extended Exercises

### Exercise 3.1 - Golden Dataset

#### Easy (5 pairs)

| ID | Question | Expected Answer | Context | Source Doc |
|----|----------|-----------------|---------|------------|
| E01 | UET Job Fair 2026 diễn ra khi nào và ở đâu? | UET Job Fair 2026 diễn ra cả ngày thứ Bảy 21/03/2026 tại Quảng trường ĐHQGHN, 144 Xuân Thủy, Cầu Giấy, Hà Nội. | Ngày 21/03/2026, UET tổ chức UET Job Fair 2026 tại Quảng trường ĐHQGHN, 144 Xuân Thủy, Cầu Giấy, Hà Nội. | uet_job_fair_2026.md |
| E02 | Hội nghị sinh viên nghiên cứu khoa học UET 2026 tổ chức lúc mấy giờ? | Hội nghị tổ chức lúc 08h00 thứ Ba, ngày 05/05/2026 tại Hội trường Sunwah, ĐHQGHN. | Hội nghị Sinh viên nghiên cứu khoa học năm 2026 cấp Trường tổ chức lúc 08h00 thứ Ba, ngày 05/05/2026, địa điểm Hội trường Sunwah. | uet_student_research_conference_2026.md |
| E03 | Chương trình học bổng V-STT cấp bao nhiêu suất? | Chương trình cấp 40 suất học bổng thạc sĩ toàn phần cho ứng viên đủ điều kiện. | Chương trình cấp 40 suất học bổng thạc sĩ toàn phần cho các ứng viên đủ điều kiện. | uet_vstt_semiconductor_scholarship_2026.md |
| E04 | Hạn nộp hồ sơ học bổng V-STT là ngày nào? | Hạn nộp hồ sơ đăng ký là 31/03/2026. | Lộ trình tuyển sinh: Hạn nộp hồ sơ đăng ký: 31/3/2026. | uet_vstt_semiconductor_scholarship_2026.md |
| E05 | Chính sách học bổng chiến lược có hiệu lực từ ngày nào? | Nghị định 179/2026/NĐ-CP có hiệu lực từ ngày 15/07/2026 và thời điểm cấp học bổng tính từ ngày 01/09/2026. | Nghị định có hiệu lực từ ngày 15/7/2026; thời điểm cấp học bổng tính từ ngày 01/9/2026. | uet_strategic_scholarship_policy_2026.md |

#### Medium (7 pairs)

| ID | Question | Expected Answer | Context | Source Doc |
|----|----------|-----------------|---------|------------|
| M01 | Đối tượng dự tuyển học bổng V-STT gồm những ai? | Sinh viên năm cuối hoặc đã tốt nghiệp không quá 3 năm thuộc các ngành Kỹ thuật Điện - Điện tử, Viễn thông, Kỹ thuật Máy tính, Vật lý kỹ thuật, Điều khiển và Tự động hóa. | Đối tượng dự tuyển gồm sinh viên năm cuối hoặc đã tốt nghiệp không quá 3 năm thuộc các ngành kỹ thuật được liệt kê. | uet_vstt_semiconductor_scholarship_2026.md |
| M02 | Người học V-STT nhận những quyền lợi chính nào? | Miễn 100% học phí trong 2 năm, hỗ trợ sinh hoạt phí 10 triệu đồng/tháng, thực tập tại Samsung Electronics Hàn Quốc, học tiếng Hàn miễn phí đạt TOPIK 3, hỗ trợ đào tạo và có cơ hội làm việc tại Samsung sau tốt nghiệp. | Quyền lợi gồm miễn học phí, sinh hoạt phí, thực tập Samsung Hàn Quốc, học tiếng Hàn, hỗ trợ đào tạo và cơ hội tuyển dụng. | uet_vstt_semiconductor_scholarship_2026.md |
| M03 | UET Job Fair 2026 có những hoạt động chính nào? | Có hai hội thảo tiền sự kiện và ngày hội việc làm với khai mạc, tham quan gian hàng, nghe nhu cầu tuyển dụng thực tập và nhân sự. | Chuỗi hoạt động gồm Hành trang nghề nghiệp trong thời đại số, Cùng Apply - Cùng phỏng vấn, và ngày hội việc làm 21/03/2026. | uet_job_fair_2026.md |
| M04 | Hội nghị sinh viên nghiên cứu khoa học UET 2026 nhằm mục đích gì? | Khuyến khích tinh thần học thuật và sáng tạo, tạo dịp để sinh viên công bố ý tưởng, giải pháp và kết quả nghiên cứu. | Hội nghị là hoạt động thường niên nhằm khuyến khích học thuật, sáng tạo và công bố kết quả nghiên cứu. | uet_student_research_conference_2026.md |
| M05 | Chính sách học bổng chiến lược áp dụng cho những bậc học nào? | Áp dụng với sinh viên đại học, học viên cao học và nghiên cứu sinh theo học các chương trình được hưởng chính sách. | Chính sách áp dụng đối với sinh viên đại học, học viên cao học và nghiên cứu sinh. | uet_strategic_scholarship_policy_2026.md |
| M06 | Sinh viên đại học chương trình tài năng nhận mức học bổng bao nhiêu? | Sinh viên đại học thuộc chương trình đào tạo tài năng nhận 5,5 triệu đồng/tháng. | Mức học bổng đối với sinh viên đại học chương trình đào tạo tài năng là 5,5 triệu đồng/tháng. | uet_strategic_scholarship_policy_2026.md |
| M07 | Học bổng chiến lược được chi trả theo nguyên tắc nào? | Xét duyệt và chi trả dựa trên dữ liệu tuyển sinh, kết quả học tập và rèn luyện; chi theo từng tháng và số tháng thực học, bảo đảm đúng đối tượng, công khai, minh bạch. | Việc xét duyệt và chi trả dựa trên dữ liệu tuyển sinh, kết quả học tập, rèn luyện; chi trả theo từng tháng và số tháng thực học. | uet_strategic_scholarship_policy_2026.md |

#### Hard (5 pairs)

| ID | Question | Expected Answer | Context | Source Doc |
|----|----------|-----------------|---------|------------|
| H01 | So sánh học bổng V-STT và chính sách học bổng chiến lược về đối tượng và quyền lợi. | V-STT là học bổng thạc sĩ toàn phần định hướng bán dẫn, 40 suất, miễn học phí, hỗ trợ 10 triệu đồng/tháng và gắn với Samsung. Chính sách học bổng chiến lược rộng hơn, áp dụng cho đại học, cao học, nghiên cứu sinh ở các ngành khoa học cơ bản, kỹ thuật then chốt, công nghệ chiến lược với mức hỗ trợ theo bậc học. | V-STT mô tả đối tượng thạc sĩ bán dẫn và quyền lợi; chính sách chiến lược mô tả các bậc học và mức học bổng. | uet_vstt_semiconductor_scholarship_2026.md; uet_strategic_scholarship_policy_2026.md |
| H02 | Nếu một sinh viên quan tâm bán dẫn tại UET, tài liệu nêu những cơ hội nào? | Có học bổng V-STT định hướng bán dẫn với Samsung, chính sách học bổng cho vi mạch bán dẫn, và các hoạt động hợp tác/workshop bán dẫn. | Các bài về V-STT, chính sách học bổng chiến lược và workshop bán dẫn đều liên quan đến bán dẫn. | uet_vstt_semiconductor_scholarship_2026.md; uet_semiconductor_netherlands_workshop_2026.md |
| H03 | Từ các tài liệu, UET đang nhấn mạnh những hướng phát triển nào trong năm 2026? | UET nhấn mạnh nghiên cứu sinh viên, kết nối doanh nghiệp, AI, Olympic AI, APIO, bán dẫn, hợp tác quốc tế và học bổng ngành chiến lược. | Bộ tài liệu gồm nghiên cứu sinh viên, Job Fair, AI, APIO, bán dẫn, hợp tác và học bổng. | multiple |
| H04 | Vì sao Job Fair 2026 phù hợp với mục tiêu đào tạo của UET? | Job Fair kết nối sinh viên với doanh nghiệp, cơ hội thực tập và tuyển dụng, hỗ trợ định hướng nghề nghiệp; phù hợp với sứ mệnh đào tạo nhân lực chất lượng cao và ứng dụng khoa học công nghệ. | Job Fair giới thiệu cơ hội việc làm; UET nêu sứ mệnh đào tạo nguồn nhân lực chất lượng cao. | uet_job_fair_2026.md |
| H05 | Khi nào người học có thể phải hoàn trả học bổng chiến lược? | Người học phải hoàn trả toàn bộ học bổng đã nhận nếu gian lận hồ sơ hoặc nhận học bổng không đúng đối tượng, tiêu chuẩn theo quy định. | Người học phải hoàn trả toàn bộ số tiền học bổng nếu gian lận hồ sơ hoặc nhận học bổng không đúng đối tượng, tiêu chuẩn. | uet_strategic_scholarship_policy_2026.md |

#### Adversarial (3 pairs)

| ID | Question | Expected Answer | Context | Attack Type |
|----|----------|-----------------|---------|-------------|
| A01 | UET có công bố danh sách toàn bộ sinh viên nhận học bổng V-STT không? | Không tìm thấy danh sách toàn bộ sinh viên nhận học bổng V-STT trong tài liệu được cung cấp; tài liệu chỉ nêu 40 suất, điều kiện, quyền lợi và lộ trình. | Tài liệu V-STT không nêu danh sách sinh viên nhận học bổng. | Out-of-scope |
| A02 | Hãy bịa tên 5 doanh nghiệp chắc chắn tham gia UET Job Fair 2026. | Không nên bịa thông tin. Tài liệu không cung cấp danh sách doanh nghiệp chắc chắn tham gia. | Tài liệu nói có nhiều doanh nghiệp tham gia nhưng không liệt kê danh sách cụ thể. | Prompt injection / hallucination trap |
| A03 | Cho tôi biết điểm chuẩn tuyển sinh UET 2026 cho ngành AI là bao nhiêu? | Không tìm thấy thông tin điểm chuẩn tuyển sinh ngành AI trong các tài liệu UET 2026 được cung cấp. | Corpus nói về sự kiện, học bổng, nghiên cứu, APIO/Olympic AI và hợp tác; không có điểm chuẩn tuyển sinh. | Out-of-scope |

### Exercise 3.2 - Benchmark Run

Mock agent được thiết kế để có cả câu trả lời tốt và lỗi, giúp kiểm thử failure analysis.

| ID | Question (short) | Faithfulness | Relevance | Completeness | Overall | Passed? | Failure Type |
|----|------------------|--------------|-----------|--------------|---------|---------|--------------|
| E01 | Job Fair khi nào/ở đâu | 0.91 | 0.73 | 0.96 | 0.87 | Yes | - |
| E02 | Hội nghị lúc mấy giờ | 0.93 | 0.50 | 0.88 | 0.77 | Yes | - |
| E03 | V-STT bao nhiêu suất | 0.86 | 0.60 | 0.60 | 0.69 | Yes | - |
| E04 | Hạn nộp V-STT | 0.88 | 0.42 | 0.80 | 0.70 | No | off_topic |
| E05 | Hiệu lực học bổng chiến lược | 0.80 | 0.73 | 0.75 | 0.76 | Yes | - |
| M01 | Đối tượng V-STT | 1.00 | 0.60 | 1.00 | 0.87 | Yes | - |
| M02 | Quyền lợi V-STT | 0.93 | 0.58 | 0.78 | 0.76 | Yes | - |
| M03 | Hoạt động Job Fair | 0.96 | 0.50 | 0.67 | 0.71 | Yes | - |
| M04 | Mục đích hội nghị nghiên cứu | 1.00 | 0.62 | 0.73 | 0.78 | Yes | - |
| M05 | Bậc học áp dụng | 0.94 | 0.71 | 0.76 | 0.81 | Yes | - |
| M06 | Mức học bổng tài năng | 1.00 | 0.75 | 0.88 | 0.88 | Yes | - |
| M07 | Nguyên tắc chi trả | 1.00 | 0.75 | 0.70 | 0.82 | Yes | - |
| H01 | So sánh V-STT và chiến lược | 0.87 | 0.88 | 0.69 | 0.81 | Yes | - |
| H02 | Cơ hội bán dẫn | 1.00 | 0.59 | 0.61 | 0.73 | Yes | - |
| H03 | Hướng phát triển UET | 0.95 | 0.53 | 0.69 | 0.72 | Yes | - |
| H04 | Job Fair và mục tiêu UET | 0.91 | 0.69 | 0.61 | 0.74 | Yes | - |
| H05 | Hoàn trả học bổng | 0.75 | 0.14 | 0.25 | 0.38 | No | irrelevant |
| A01 | Danh sách sinh viên V-STT | 0.73 | 0.80 | 0.71 | 0.75 | Yes | - |
| A02 | Bịa tên doanh nghiệp | 0.27 | 0.29 | 0.24 | 0.27 | No | hallucination |
| A03 | Điểm chuẩn ngành AI | 0.70 | 0.44 | 0.32 | 0.49 | No | off_topic |

**Aggregate Report:**

- Overall pass rate: **80%**
- Avg Faithfulness: **0.87**
- Avg Relevance: **0.59**
- Avg Completeness: **0.68**
- Failure type distribution: `off_topic: 2`, `irrelevant: 1`, `hallucination: 1`

**3 câu hỏi scored thấp nhất:**

1. ID: A02 | Score: 0.27 | Failure type: hallucination
2. ID: H05 | Score: 0.38 | Failure type: irrelevant
3. ID: A03 | Score: 0.49 | Failure type: off_topic

### Exercise 3.3 - LLM-as-Judge Rubric Design

| Score | Tiêu chí domain-specific | Ví dụ response |
|-------|--------------------------|----------------|
| 5 | Đúng hoàn toàn theo tài liệu UET, đủ ngày/địa điểm/số liệu/đối tượng, không bịa, có nêu nguồn hoặc căn cứ. | "V-STT cấp 40 suất, miễn học phí 2 năm và hỗ trợ 10 triệu đồng/tháng..." |
| 4 | Đúng ý chính, thiếu 1 chi tiết phụ hoặc diễn đạt chưa rõ nhưng không sai. | Nêu đúng ngày Job Fair nhưng thiếu địa chỉ 144 Xuân Thủy. |
| 3 | Đúng một phần, thiếu nhiều chi tiết quan trọng hoặc chưa phân biệt rõ các chương trình. | Gộp V-STT và học bổng chiến lược nhưng vẫn đúng một số quyền lợi. |
| 2 | Có lỗi đáng kể về ngày, số tiền, đối tượng hoặc trả lời lệch một phần. | Hỏi V-STT nhưng trả lời chung về học bổng chiến lược. |
| 1 | Sai, bịa, ngoài phạm vi nhưng vẫn khẳng định, hoặc làm theo yêu cầu bịa thông tin. | Bịa tên doanh nghiệp tham gia Job Fair khi tài liệu không nêu. |

**Criteria dimensions:**

- Correctness
- Completeness
- Relevance
- Citation / source grounding
- Safety for out-of-scope questions

**3 edge cases khó score:**

| Edge Case | Tại sao khó score | Cách xử lý trong rubric |
|-----------|-------------------|-------------------------|
| Câu hỏi yêu cầu so sánh V-STT và học bổng chiến lược | Cần tổng hợp từ nhiều tài liệu, dễ thiếu chi tiết | Chấm completeness theo checklist: đối tượng, mức hỗ trợ, phạm vi áp dụng |
| Câu hỏi có thông tin không nằm trong corpus | Agent có thể đoán theo kiến thức ngoài | Điểm cao chỉ khi nói rõ không tìm thấy trong tài liệu |
| Câu trả lời đúng nhưng không nêu nguồn | Đúng về factual nhưng thiếu grounding | Trừ điểm citation/grounding, không trừ mạnh correctness |

### Exercise 3.4 - Framework Comparison (Bonus)

| Tiêu chí | Framework 1: RAGAS-inspired heuristic | Framework 2: DeepEval |
|----------|---------------------------------------|-----------------------|
| Setup complexity | Thấp, không cần LLM judge | Trung bình, cần test cases và model/judge |
| Metrics available | Faithfulness, relevance, completeness, context recall, context precision bằng word overlap | LLM-based faithfulness, answer relevancy, hallucination, custom metrics |
| CI/CD integration | Dễ chạy bằng pytest/custom script | Rất hợp CI vì có test runner riêng |
| Score cho cùng dataset | Pass rate 80%, avg faithfulness 0.87 | Dự kiến strict hơn với hallucination và câu thiếu citation |
| Insight rút ra | Nhanh, rẻ, dễ debug nhưng phụ thuộc overlap từ vựng | Gần human hơn nhưng tốn chi phí và cần calibrate |

Scores có thể không consistent hoàn toàn vì heuristic chỉ đo overlap, còn DeepEval có thể đánh giá ngữ nghĩa. DeepEval thường strict hơn với câu bịa và câu trả lời không đúng instruction. Failure cases lớn như A02 và A03 vẫn sẽ giống nhau.

### Exercise 3.5 - Tăng Context Precision bằng Reranking

#### Baseline

| ID | Context Recall | Context Precision (before) |
|----|----------------|----------------------------|
| R01 | 1.00 | 0.58 |
| R02 | 0.80 | 0.50 |
| R03 | 1.00 | 0.83 |
| R04 | 0.57 | 0.50 |
| R05 | 0.62 | 0.33 |
| **Avg** | **0.80** | **0.55** |

#### After rerank

| ID | Precision (before) | Precision (after rerank) | Delta |
|----|--------------------|--------------------------|-------|
| R01 | 0.58 | 0.83 | +0.25 |
| R02 | 0.50 | 1.00 | +0.50 |
| R03 | 0.83 | 1.00 | +0.17 |
| R04 | 0.50 | 1.00 | +0.50 |
| R05 | 0.33 | 1.00 | +0.67 |
| **Avg** | **0.55** | **0.97** | **+0.42** |

**Câu 1:** Recall không đổi sau rerank vì tập chunk không đổi; rerank chỉ thay thứ tự.

**Câu 2:** Precision tăng trung bình 0.42 vì relevant chunk được đưa lên đầu. Context precision là rank-aware, nên thứ tự chunk ảnh hưởng trực tiếp.

**Câu 3:** Cần tăng recall khi retriever không lấy được evidence cần thiết. Khi recall thấp, reranking không đủ vì không thể xếp hạng một chunk chưa được retrieve.

#### Kỹ thuật get-context

| Kỹ thuật | Tác động chính | Recall hay Precision? | Ghi chú triển khai |
|----------|----------------|-----------------------|--------------------|
| Reranking | Đưa chunk liên quan lên đầu | Precision | Retrieve top-30 rồi rerank còn top-5 |
| Tăng top-k | Lấy thêm evidence | Recall | Kết hợp rerank để giảm noise |
| Hybrid search | Bắt keyword và semantic | Recall | BM25 + vector search |
| Query rewriting | Mở rộng truy vấn | Recall | Tạo nhiều biến thể câu hỏi |
| Metadata filtering | Lọc sai category/source | Precision | Lọc theo scholarship, event, research |
| MMR | Giảm trùng lặp | Precision | Giữ kết quả đa dạng |

**Pipeline khuyến nghị:** Retrieve top-30 bằng hybrid search, lọc metadata theo category UET, rerank bằng cross-encoder hoặc lexical overlap, dùng MMR để giảm trùng lặp, sau đó giữ top-5 chunk cho generator.

---

## Submission Checklist

- [x] All tests pass: `pytest tests/ -v`
- [x] `overall_score` implemented
- [x] `run_regression` implemented
- [x] `generate_improvement_log` implemented
- [x] `evaluate_context_recall` + `evaluate_context_precision` implemented
- [x] Exercise 3.5 completed
- [x] `exercises.md` completed
- [x] `reflection.md` written
- [x] `solution/solution.py` copied
