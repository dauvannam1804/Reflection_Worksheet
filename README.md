**BÀI TẬP REFLECTION CÁ NHÂN**

*Day 28 · Workshop Tổng Hợp --- Full Production Agent System*

AICB-P2T3 · Ngày 28 · Chương 6 --- Agent trong Production | Thời gian: 45 phút | Hình thức: Cá nhân

| **Họ tên:** | Đậu Văn Nam | **Nhóm:**  | Nhóm 75 (Team A20-App-075) |
|-------------|-------------|------------|----------------------------|
| **Ngày:**   | 2026-05-18  | **Dự án:** | Dreams — Nền tảng Học tập Thông minh Ứng dụng AI cho Sinh viên Khiếm thính |

**Mục đích bài tập**

Reflect lại 4 thông điệp cốt lõi của Day 28 và 7 layer kiến trúc Production Agent (N16--N27) bằng cách soi chiếu chúng vào chính dự án nhóm của bạn. Không chấm điểm --- đây là công cụ để bạn thấy rõ điểm mạnh, điểm mù, và quyết định kỹ thuật của hệ thống bạn đang build.

| **Lưu ý:** *Trả lời ngắn gọn, cụ thể, có dẫn chứng (tên file, commit, số liệu, log). Tránh trả lời chung chung kiểu "team em làm tốt" hay "cần cải thiện nhiều".* |
|-------------------------------------------------------------------------------------------------------------------------------------------------------------------|

**PHẦN 1 --- Khởi động (5 phút)**

*Trả lời nhanh --- viết theo dòng suy nghĩ đầu tiên, không cần chỉnh sửa.*

**1. Trong 1 câu, dự án nhóm của bạn giải quyết bài toán gì cho người dùng nào?**

Dự án Dreams giải quyết rào cản học tập trực tuyến của sinh viên khiếm thính bằng cách tự động dịch phụ đề song ngữ chuẩn học thuật, trích xuất sơ đồ tư duy tương tác Click-to-Seek liên kết timestamp video, và chuẩn hóa ngôn ngữ ký hiệu Việt Nam (VSL) giúp giảm tải việc tiếp nhận thông tin chữ viết kéo dài.

**2. Nếu chỉ được giữ lại đúng 3 component trong hệ thống, bạn giữ 3 cái nào? Vì sao?**

*   **Trình phát video hỗ trợ Subtitle song ngữ & Click-to-Seek:** Đây là giao diện tương tác cốt lõi để người học khiếm thính tiếp cận bài học trực quan.
*   **Dịch vụ Trích xuất & Dịch phụ đề tự động (Whisper cục bộ + OpenAI API):** Tầng nền tảng tạo dựng toàn bộ dữ liệu thô (transcript tiếng Việt/tiếng Anh đồng bộ thời gian) để cung cấp cho các dịch vụ khác.
*   **Sơ đồ tư duy tương tác (Interactive Mindmap) gắn timestamp:** Cho phép người học nắm bắt cấu trúc bài giảng trực quan dạng phân cấp và click tua nhanh đến đoạn giảng giải tương ứng, giải quyết vấn đề quá tải thông tin của người khiếm thính.
*   *Vì sao:* 3 component này kết hợp lại tạo thành một MVP tinh gọn nhất nhưng giải quyết trực diện nhất 3 nỗi đau chính của học viên khiếm thính (không nghe được, khó tiếp thu thuật ngữ chuyên ngành và mệt mỏi khi đọc chữ chạy dài liên tục).

**3. Slide tổng kết Day 13 đưa ra 4 takeaway. Câu nào "đánh trúng" bạn nhất, và vì sao?**

*   *Takeaway đánh trúng nhất:* **"Production agent = tổng hợp nhiều quyết định nhỏ làm đúng, không có 'phần khó' duy nhất."**
*   *Vì sao:* Trong quá trình phát triển Dreams, việc kết nối các thư viện hay APIs riêng lẻ (như APIs OpenAI, Whisper) rất đơn giản. Tuy nhiên, khi ráp nối E2E thành một hệ thống mượt mà, chính các quyết định kỹ thuật nhỏ nhưng tỉ mỉ mới quyết định tính ổn định: cách đồng bộ mốc thời gian khớp từng mili giây giữa hai bản dịch ở `ai_service.py`, cơ chế chia nhỏ chunk 20 câu để tránh lỗi API timeout, lượng hóa Whisper model sang `int8` để tránh tràn RAM CPU, và gán cờ `review_status="needs_review"` để bảo toàn độ chính xác của cử điệu.

---

**PHẦN 2 --- Ánh xạ 7 layer kiến trúc vào dự án (15 phút)**

> **[Lưu ý Kiến trúc]: Nhóm chủ động đánh giá các layer dưới đây dựa trên triết lý "Chuyển dịch từ Agent sang Asynchronous AI Pipeline tất định" (Deterministic Asynchronous AI Pipeline). Nhiều layer được đánh dấu là "Chưa" hoặc "1 phần" bởi đây là quyết định kiến trúc chủ ý (architecture choice by design) nhằm tối ưu độ trễ, kiểm soát chi phí token và đảm bảo tính nhất quán của dữ liệu học liệu, thay vì xây dựng một hệ sinh thái Agent tự trị (autonomous agent ecosystem) không kiểm soát được.**

*Với mỗi layer, đánh dấu mức độ hệ thống của bạn đang triển khai, ghi rõ "ai/cái gì" đảm nhiệm, và 1 quyết định kỹ thuật bạn đã chọn (tradeoff).*

<table style="width:100%;">
<colgroup>
<col style="width: 24%" />
<col style="width: 33%" />
<col style="width: 15%" />
<col style="width: 27%" />
</colgroup>
<thead>
<tr class="header">
<th><strong>Layer</strong></th>
<th><strong>Component (slide)</strong></th>
<th><strong>Mức độ</strong></th>
<th><strong>Quyết định / Tradeoff cụ thể trong dự án</strong></th>
</tr>
</thead>
<tbody>
<tr class="odd">
<td><strong>Agent Core</strong></td>
<td><em>Reflexion (N16) · Multi-Agent (N20) · LangGraph (N23)</em></td>
<td>☑ Chưa<br />
☐ 1 phần<br />
☐ Đầy đủ</td>
<td><strong>Không sử dụng Agent loop thông minh, thay vào đó chọn kiến trúc Pipeline xử lý bất đồng bộ tất định (deterministic pipeline).</strong><br/><em>Tradeoff:</em> Quy trình xử lý video bài giảng (Whisper -> GPT-4o-mini -> Slide/Quiz/Mindmap) là các bước tuần tự tuyến tính rõ ràng. Sử dụng các Agent tự quyết định hành động (planning agents) trong trường hợp này là Over-engineering, làm tăng độ trễ (latency) và tốn kém chi phí token vô ích mà không mang lại giá trị thực tế nào.</td>
</tr>
<tr class="even">
<td><strong>Memory &amp; Knowledge</strong></td>
<td><em>Memory (N17) · GraphRAG (N18, N19)</em></td>
<td>☐ Chưa<br />
☑ 1 phần<br />
☐ Đầy đủ</td>
<td><strong>Lưu kết quả phân tích AI tĩnh dạng JSON vào cột <code>ai_analysis</code> trong database SQLite/PostgreSQL &amp; local caching file transcript.</strong><br/><em>Tradeoff:</em> Tiết kiệm chi phí hạ tầng tối đa (không cần duy trì Vector DB, GraphRAG phức tạp), tốc độ đọc/ghi cực nhanh thông qua ORM (SQLModel), nhưng hệ thống bị hạn chế khả năng tìm kiếm ngữ nghĩa sâu rộng hoặc hỏi đáp tự do trên toàn bộ kho tài nguyên học liệu.</td>
</tr>
<tr class="odd">
<td><strong>Model Layer</strong></td>
<td><em>Fine-tuned LLM (N21) · DPO (N22)</em></td>
<td>☐ Chưa<br />
☑ 1 phần<br />
☐ Đầy đủ</td>
<td><strong>Không triển khai fine-tuning hay DPO cho LLM (sử dụng GPT-4o-mini nguyên bản), nhưng có tối ưu hóa suy luận (inference deployment optimization) cho ASR workload chạy offline.</strong><br/><em>Tradeoff:</em> Lựa chọn model <code>faster-whisper</code> bản <code>small</code> lượng hóa <code>compute_type="int8"</code> chạy local trên CPU giúp giảm dung lượng RAM sử dụng và tăng tốc độ transcribe lên gấp 5 lần mà không suy giảm đáng kể độ chính xác tiếng Việt học thuật.</td>
</tr>
<tr class="even">
<td><strong>Tooling &amp; Resilience</strong></td>
<td><em>Circuit Breaker (N25) · MCP Tools (N26) · Audit Trail (N27)</em></td>
<td>☐ Chưa<br />
☑ 1 phần<br />
☐ Đầy đủ</td>
<td><strong>Thiết lập hàng đợi bất đồng bộ Redis Queue (RQ) và thuật toán phân mảnh chunk 20 câu đệ quy. Chưa có Circuit Breaker tự động và chưa triển khai MCP Tools/Audit Trail bất biến.</strong><br/><em>Tradeoff:</em> Hệ thống chạy bền bỉ trước các lỗi API timeout cục bộ của OpenAI, nhưng chưa đạt mức production resilience hoàn chỉnh do chưa tích hợp cơ chế multi-provider fallback sang Claude/Gemini.</td>
</tr>
<tr class="odd">
<td><strong>Safety &amp; HITL</strong></td>
<td><em>Guardrails (N24) · HITL Approval (N27)</em></td>
<td>☐ Chưa<br />
☑ 1 phần<br />
☐ Đầy đủ</td>
<td><strong>Tích hợp cờ <code>review_required=True</code> và trạng thái <code>needs_review</code> vào VSL Manifest Payload.</strong><br/><em>Tradeoff:</em> Quy trình dịch ngôn ngữ ký hiệu không hoàn toàn tự động 100% thời gian thực (giáo viên khiếm thính cần review & duyệt), nhưng đảm bảo tính chính xác học thuật cao nhất của VSL cho học sinh khiếm thính. Hệ thống hiện chưa có các guardrails kiểm soát prompt injection chuyên biệt ở đầu vào.</td>
</tr>
<tr class="even">
<td><strong>Eval &amp; Observability</strong></td>
<td><em>RAGAS + LLM-as-Judge (N24) · Observability (N25)</em></td>
<td>☐ Chưa<br />
☑ 1 phần<br />
☐ Đầy đủ</td>
<td><strong>Chưa sử dụng RAGAS hay LLM-as-Judge tự động, mới chỉ tự triển khai lightweight internal observability / metrics logging.</strong><br/><em>Tradeoff:</em> Tự viết module <code>RuntimeMetrics</code> và <code>JsonLogFormatter</code> nội bộ cung cấp logs định dạng JSON chuẩn hóa và endpoint <code>/api/metrics</code>. Tiết kiệm chi phí vận hành các SaaS lớn (LangSmith, Datadog), nhưng thiếu đi các tính năng tracing chi tiết, alert rules và Prometheus/Grafana dashboard thực thụ.</td>
</tr>
<tr class="odd">
<td><strong>Documentation &amp; Process</strong></td>
<td><em>ADRs · Runbook · API Specs · Peer Review</em></td>
<td>☐ Chưa<br />
☐ 1 phần<br />
☑ Đầy đủ</td>
<td><strong>Soạn thảo ADRs, sơ đồ Mermaid và dự toán chi phí AWS ($29-$41/tháng) chi tiết trực tiếp trong file tài liệu <code>architecture.md</code>.</strong><br/><em>Tradeoff:</em> Tốn thời gian tổng hợp và viết tài liệu kỹ thuật trong lúc code nước rút, nhưng giúp 100% thành viên thấu hiểu sâu sắc hệ thống, onboard cực nhanh và tự tin bảo vệ phương án hạ tầng trước Hội đồng Giám khảo.</td>
</tr>
</tbody>
</table>

| **Gợi ý cột 4:** *Ví dụ --- "Chọn LangGraph thay vì CrewAI vì cần interrupt_before cho HITL ở bước create_issue." Hoặc --- "Dùng semantic cache với TTL 1h vì 60% query là câu hỏi lặp về policy."* |
|-----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|

---

**PHẦN 3 --- Production Readiness self-score (10 phút)**

*Đánh giá honest mức độ sẵn sàng production của dự án bạn theo 5 nhóm tiêu chí. 1 = chưa làm, 3 = có làm nhưng chưa kiểm chứng số liệu, 5 = đã đo và đạt target.*

| **Nhóm**          | **Tiêu chí**                                                 | **Self-score (1--5)** |
|-------------------|--------------------------------------------------------------|-----------------------|
| **Functional**    | Tested happy + edge cases với user scenarios cụ thể          | ☐ 1 ☐ 2 ☐ 3 ☑ 4 ☐ 5   |
|                   | RAGAS Faithfulness ≥ 0.80 & Answer Relevancy ≥ 0.80          | ☑ 1 ☐ 2 ☐ 3 ☐ 4 ☐ 5   |
|                   | Guardrail true positive rate \> 95% (có 10 adversarial test) | ☐ 1 ☑ 2 ☐ 3 ☐ 4 ☐ 5   |
|                   | Multi-agent handoff giữa ≥ 3 agent types được test           | ☑ 1 ☐ 2 ☐ 3 ☐ 4 ☐ 5   |
| **Reliability**   | Circuit breaker chaos test đạt 99.5% SLA                     | ☑ 1 ☐ 2 ☐ 3 ☐ 4 ☐ 5   |
|                   | Multi-provider fallback (OpenAI ↔ Claude) verified           | ☑ 1 ☐ 2 ☐ 3 ☐ 4 ☐ 5   |
|                   | Semantic cache hit rate đo được                              | ☑ 1 ☐ 2 ☐ 3 ☐ 4 ☐ 5   |
|                   | Recovery time \< 5s sau provider failure                     | ☐ 1 ☑ 2 ☐ 3 ☐ 4 ☐ 5   |
| **Security**      | PII detection guardrail active                               | ☑ 1 ☐ 2 ☐ 3 ☐ 4 ☐ 5   |
|                   | Prompt injection blocked (≥ 10 adversarial tests)            | ☐ 1 ☑ 2 ☐ 3 ☐ 4 ☐ 5   |
|                   | MCP authentication (OAuth 2.0 hoặc tương đương)              | ☑ 1 ☐ 2 ☐ 3 ☐ 4 ☐ 5   |
|                   | Audit trail immutable (append-only)                          | ☐ 1 ☑ 2 ☐ 3 ☐ 4 ☐ 5   |
| **Observability** | LangSmith / tracing cho mọi agent run                        | ☑ 1 ☐ 2 ☐ 3 ☐ 4 ☐ 5   |
|                   | Metrics dashboard (Prometheus/Grafana hoặc tương đương)      | ☐ 1 ☐ 2 ☑ 3 ☐ 4 ☐ 5   |
|                   | Alert rules: latency P95 \> 10s, error rate \> 5%            | ☑ 1 ☐ 2 ☐ 3 ☐ 4 ☐ 5   |
| **Documentation** | ADRs cho các tradeoff lớn (vì sao chọn X thay vì Y)          | ☐ 1 ☐ 2 ☐ 3 ☐ 4 ☑ 5   |
|                   | Runbook: key rotation, KB update, incident response          | ☐ 1 ☑ 2 ☐ 3 ☐ 4 ☐ 5   |
|                   | API specs: OpenAPI + MCP tool schemas                        | ☐ 1 ☐ 2 ☐ 3 ☐ 4 ☑ 5   |

**4. Nhìn vào điểm thấp nhất của bạn --- tại sao nhóm chưa làm/chưa đo? Đây là vì thời gian, kỹ thuật, hay vì chưa thấy nó quan trọng?**

*   **Những điểm thấp nhất ở mức 1:** *Multi-Agent Handoff, Multi-Provider Fallback, RAGAS, Semantic Cache, MCP, Chaos Test, PII, Alert, LangSmith.*
*   **Lý do:** Những điểm số 1 này phản ánh trung thực thực trạng kiến trúc của dự án Dreams: **Hệ thống được thiết kế dưới dạng một Asynchronous Data & AI Pipeline tất định chứ không phải là một hệ sinh thái Agent tự trị (Autonomous Agent System).**
    *   Do đó, các tiêu chí đặc thù của Agent (như Multi-agent handoff, MCP auth) hoàn toàn là **Không áp dụng (N/A) theo quyết định thiết kế kiến trúc chủ ý (architecture choice by design)** để kiểm soát 100% luồng đi dữ liệu, độ trễ và chi phí token.
    *   Các tiêu chí kỹ thuật như RAGAS, Semantic Cache hay Chaos Test chưa được triển khai là do **giới hạn thời gian của workshop** và nhóm ưu tiên tối đa nguồn lực vào việc hoàn thiện trải nghiệm E2E cốt lõi (Click-to-Seek Mindmap, dịch ngôn ngữ ký hiệu VSL, tự động soạn slide PPTX) đi kèm với kiểm thử toàn diện logic nghiệp vụ cốt lõi bằng Pytest (13 test files) để đảm bảo độ bền vững của code gốc.

---

**PHẦN 4 --- Reflection sâu vào 4 takeaway của Day 13 (10 phút)**

*Mỗi câu hỏi gắn với một takeaway. Trả lời cụ thể bằng ví dụ trong dự án.*

**Takeaway 1 --- "Production agent = tổng hợp nhiều quyết định nhỏ làm đúng, không có 'phần khó' duy nhất."**

**5. Kể ra 2 quyết định nhỏ trong dự án mà lúc đầu bạn coi nhẹ, nhưng về sau lại ảnh hưởng lớn đến chất lượng hệ thống (ví dụ: chunk size, timeout, retry policy, prompt format...).**

*   **Quyết định 1 - Cơ chế chunk-size 20 segments kèm chia đôi đệ quy khi dịch thuật (`translate_transcript_to_language_json`):** Ban đầu nhóm gửi toàn bộ danh sách câu transcript trong một cuộc gọi API OpenAI duy nhất. Điều này dẫn tới lỗi API timeout hoặc AI tự gộp/bỏ sót câu dịch làm lệch mốc timeline phụ đề. Quyết định chia nhỏ chunk và xử lý đệ quy khi gặp lỗi giúp hệ thống dịch thuật đạt độ ổn định cao, tránh tối đa lệch sub song ngữ.
*   **Quyết định 2 - Lượng hóa 8-bit (`compute_type="int8"`) cho local `faster-whisper` trên CPU:** Ban đầu nhóm chạy model Whisper tiêu chuẩn trên CPU server EC2 t3.micro, làm CPU lập tức vọt lên 100% và gây tràn RAM dẫn tới crash server. Việc chuyển sang model size `small` với lượng hóa `int8` chạy lazy loading đã giúp thời gian xử lý video bài giảng 10 phút giảm từ 5 phút xuống còn dưới 60 giây, giúp tiết kiệm RAM và ổn định tài nguyên hệ thống.

**Takeaway 2 --- "Benchmarking reveals surprises --- hệ thống chạy tốt trên máy dev thường có integration issues."**

**6. Mô tả 1 bug hoặc surprise mà chỉ lộ ra khi test E2E / benchmark (không phải khi unit test từng component). Nó xảy ra ở "seam" nào giữa các component?**

*   **Bug E2E thực tế:** Lệch mốc thời gian phụ đề song ngữ (timeline mismatch). Khi test độc lập component trích xuất phụ đề gốc (tiếng Việt) và component dịch thuật (tiếng Anh), cả hai đều hoạt động hoàn hảo và trả về JSON hợp lệ. Tuy nhiên, khi kết nối E2E, OpenAI thỉnh thoảng tự động dịch gộp hai câu ngắn thành một câu tiếng Anh dài để văn phong tự nhiên hơn, dẫn đến độ dài danh sách câu tiếng Anh ít hơn danh sách câu tiếng Việt. Giao diện frontend render sub song ngữ bị crash vì không tìm thấy segment tương ứng theo index.
*   **Nơi xảy ra:** Bug xảy ra ngay tại "seam" (mối nối) giữa `ai_service.py` và `test_bilingual_transcript.py` --- buộc nhóm phải viết thêm hàm kiểm chuẩn `build_bilingual_transcript` để so khớp timeline từng cặp segment và chỉ chấp nhận kết quả nếu timeline khớp nhau 100%, nếu không sẽ kích hoạt fallback dùng sub đơn ngữ kèm ghi nhận log lỗi chi tiết.

**Takeaway 3 --- "Documentation là first-class deliverable --- undocumented system cannot be maintained."**

**7. Nếu ngày mai bạn rời nhóm, người mới mất bao lâu để onboard và chạy được hệ thống chỉ bằng README + docs hiện tại? Phần nào của hệ thống chỉ có bạn hiểu (= technical debt)?**

*   **Thời gian onboard:** Chỉ mất khoảng **30 - 60 phút**. Nhờ tài liệu `README.md` cực kỳ chi tiết, người mới chỉ cần cài đặt Docker, chạy đúng 1 lệnh `docker compose up --build` và chạy migration Alembic là toàn bộ stack (FastAPI, Next.js, Redis, Worker, PostgreSQL) lập tức khởi chạy mượt mà dưới local.
*   **Technical debt chỉ có tôi hiểu:** Thuật toán tra cứu từ điển, xử lý từ đồng nghĩa (`_resolve_vsl_entry`) và sinh dữ liệu hoạt cảnh bàn tay VSL Glosses (`generate_handsign_data`) phối hợp cùng prompt LLM trong `ai_service.py`. Logic này đòi hỏi sự hiểu biết sâu sắc về cấu trúc ngữ pháp ngôn ngữ ký hiệu Việt Nam (VSL) và mã hóa ký tự HamNoSys cho bộ sinh chuyển động Avatar. Nếu không có tài liệu giải thích chi tiết, người mới sẽ gặp rất nhiều khó khăn để tinh chỉnh prompt dịch VSL mà không làm hỏng tính năng khớp từ điển.

**Takeaway 4 --- "Peer review + feedback incorporation = kỹ năng production thực tế."**

**8. Nếu một dev senior review repo của nhóm bạn 30 phút, bạn dự đoán 1 lời khen và 1 lời chê cụ thể nhất họ sẽ nói. (Honest --- đừng tô hồng.)**

*   **Lời khen cụ thể:** *"Kiến trúc hệ thống và quy trình CI/CD cực kỳ chuẩn chỉ cho một sản phẩm workshop! Việc đóng gói Docker Compose hoàn hảo, phân tách rõ ràng database migration (Alembic), tự thiết kế bộ metrics nội bộ `/api/metrics`, và trang bị tới 13 file Pytest bảo vệ các logic nghiệp vụ cốt lõi (Auth, Security, Bilingual Sub, Handsign, Learning Progress) chứng tỏ tư duy production cực kỳ nghiêm túc."*
*   **Lời chê cụ thể:** *"Việc xử lý pipeline AI bất đồng bộ tuy có sử dụng Redis Queue nhưng worker vẫn đang chạy chung tài nguyên CPU trên cùng một EC2 instance t3.micro với API server. Khi Whisper tiến hành nhận diện âm thanh video bài giảng dài, CPU sẽ lập tức bị throttle (chạm ngưỡng 100%), dẫn tới việc toàn bộ các request REST API khác của API server bị nghẽn (request duration trung bình tăng vọt). Cần phải tách riêng worker chạy trên instance có GPU hoặc chí ít là cấu hình autoscaling group riêng biệt."*

---

**PHẦN 5 --- Hành động & câu hỏi mở (5 phút)**

**9. 1 thay đổi cụ thể bạn sẽ commit trong tuần tới để hệ thống tiến gần hơn tới production (ghi rõ: làm gì, file/module nào, metric đo bằng cách nào).**

*   **Làm gì:** Thiết lập cơ chế giới hạn tài nguyên CPU (`deploy.resources.limits.cpus: "1.0"`) cho container RQ worker trong file `docker-compose.yml` để worker không bao giờ chiếm dụng quá 50% tổng CPU của EC2 instance khi chạy Whisper.
*   **File/Module tác động:** `docker-compose.yml`, `src/backend/config.py`.
*   **Metric đo lường:** Gọi API endpoint `/api/metrics` để theo dõi độ trễ trung bình của các API REST (`average_duration_ms`) trong lúc pipeline xử lý video bài giảng đang chạy. Mục tiêu: Giữ `average_duration_ms` của các request auth/progress ổn định trong điều kiện tải thông thường nhờ tách rời các tác vụ nặng vào async worker.

**10. 1 câu hỏi kiến trúc bạn vẫn chưa tự trả lời được --- format "Tại sao chọn X thay vì Y trong dự án của em?" Câu hỏi này bạn muốn hỏi giảng viên hoặc peer.**

*   **Câu hỏi:** *"Tại sao trong dự án của em, việc chọn **kiến trúc Pipeline tuần tự/song song có cấu trúc rõ ràng (FastAPI + Redis Queue)** lại hoạt động hiệu quả và dễ kiểm soát hơn nhiều so với việc áp dụng **kiến trúc Agent tự lập kế hoạch (LangGraph/CrewAI)** trong các bài toán xử lý video & tài nguyên AI? Khi nào thì một dự án LMS như Dreams thực sự cần chuyển đổi từ kiến trúc Pipeline tất định sang kiến trúc Agent thông minh có tính tùy biến cao?"*

---

**Kết --- Tự đánh giá tổng quát**

| **Điểm em tự hào nhất về hệ thống nhóm** | **Điểm em lo lắng nhất nếu phải defend kiến trúc** |
|------------------------------------------|----------------------------------------------------|
| **1. Bộ Test Suite tự động cực kỳ toàn diện (13 files Pytest)** bảo vệ chặt chẽ các logic nghiệp vụ cốt lõi từ Security, Auth, Bilingual Sub, Handsign, cho đến Learning Progress.<br>**2. Tính tương tác cao của Sơ đồ tư duy Click-to-Seek** liên kết chặt chẽ và phản hồi tức thì giữa Node Mindmap $\rightarrow$ Video Timestamp $\rightarrow$ Avatar VSL.<br>**3. Tài liệu thiết kế chỉn chu**, chi tiết sơ đồ luồng và dự toán chi phí AWS cực kỳ thực tế. | **1. CPU Throttle trên EC2 t3.micro** khi worker chạy `faster-whisper` xử lý video bài giảng dài cùng lúc có nhiều sinh viên truy cập.<br>**2. Thiếu cơ chế Multi-provider Fallback** cho API OpenAI (nếu OpenAI down hoặc bị rate limit thì tính năng sinh slide, quiz, mindmap sẽ sập hoàn toàn).<br>**3. Chưa có Semantic Cache thực sự** bằng Vector Database (như pgvector) để tối ưu hóa tìm kiếm câu hỏi nâng cao. |

| **Nhắc cuối:** *Reflection chất lượng không phải reflection dài. Trung thực + cụ thể + có dẫn chứng = bạn đã rút ra bài học thật. Tô hồng = lãng phí thời gian.* |
|------------------------------------------------------------------------------------------------------------------------------------------------------------------|
