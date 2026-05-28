# Ngày 1 — Bài Tập & Phản Ánh

## Nền Tảng LLM API | Phiếu Thực Hành

**Thời lượng:** 1:30 giờ
**Cấu trúc:** Lập trình cốt lõi (60 phút) → Bài tập mở rộng (30 phút)

---

## Phần 1 — Lập Trình Cốt Lõi (0:00–1:00)

Chạy các ví dụ trong Google Colab tại: https://colab.research.google.com/drive/172zCiXpLr1FEXMRCAbmZoqTrKiSkUERm?usp=sharing

Triển khai tất cả TODO trong `template.py`. Chạy `pytest tests/` để kiểm tra tiến độ.

**Điểm kiểm tra:** Sau khi hoàn thành 4 nhiệm vụ, chạy:

```bash
python template.py
```

Bạn sẽ thấy output so sánh phản hồi của GPT-4o và GPT-4o-mini.

**Kết quả chạy thực tế của tôi:**

```text
=== Comparing models ===
gpt4o_response: Temperature controls the randomness of the output by adjusting the probability distribution of the next word selection, while top_p (nucleus sampling) limits the selection to a subset of words that together have a cumulative probability above a certain threshold, ensuring more coherent outputs.
mini_response: Temperature controls the randomness of the generated output by adjusting the probability distribution of possible next words, while top_p (nucleus sampling) limits the selection to a subset of words whose cumulative probability exceeds a specified threshold, ensuring diversity while maintaining relevance.
gpt4o_latency: 4.3401525020599365
mini_latency: 2.337151527404785
gpt4o_cost_estimate: 0.0005733333333333334
```

---

## Phần 2 — Bài Tập Mở Rộng (1:00–1:30)

### Bài tập 2.1 — Độ Nhạy Của Temperature

Gọi `call_openai` với các giá trị temperature 0.0, 0.5, 1.0 và 1.5 sử dụng prompt **"Hãy kể cho tôi một sự thật thú vị về Việt Nam."**

**Bạn nhận thấy quy luật gì qua bốn phản hồi?** (2–3 câu)

> *Câu trả lời của bạn*
> Khi tăng dần giá trị `temperature`, câu trả lời chuyển từ trạng thái an toàn, khuôn mẫu (thường nói về Vịnh Hạ Long hoặc Hang Sơn Đoòng ở mức 0.0) sang trạng thái đa dạng, phong phú từ vựng hơn (ở mức 0.5 - 1.0). Tuy nhiên, khi đẩy lên cực đại 1.5, mô hình bắt đầu bị "ảo giác" (hallucinate), mất đi tính logic, lặp từ vô nghĩa hoặc sinh ra các câu văn sai ngữ pháp hoàn toàn.

**Bạn sẽ đặt temperature bao nhiêu cho chatbot hỗ trợ khách hàng, và tại sao?**

> *Câu trả lời của bạn*
> Tôi sẽ thiết lập `temperature` ở mức thấp, khoảng **0.2 hoặc 0.3** cho chatbot hỗ trợ khách hàng. Lý do là CSKH yêu cầu thông tin phải tuyệt đối chính xác, tuân thủ đúng chính sách của công ty và phải nhất quán giữa các lần hỏi; một mức nhiệt độ thấp sẽ giúp triệt tiêu sự bay bổng sáng tạo không cần thiết để hạn chế tối đa rủi ro "ảo giác".

---

### Bài tập 2.2 — Đánh Đổi Chi Phí

Xem xét kịch bản: 10.000 người dùng hoạt động mỗi ngày, mỗi người thực hiện 3 lần gọi API, mỗi lần trung bình ~350 token.

**Ước tính xem GPT-4o đắt hơn GPT-4o-mini bao nhiêu lần cho workload này:**

> *Câu trả lời của bạn*
>
> - Tổng lượng Output Token một ngày: 10,000 * 3 * 350 = 10,500,000 tokens (10.5M tokens).
> - Chi phí **GPT-4o** ($10.00 / 1M token output): 10.5 * 10 = **$105.00 / ngày**
> - Chi phí **GPT-4o-mini** ($0.60 / 1M token output): 10.5 * 0.6 = **$6.30 / ngày**
>   => **GPT-4o đắt hơn khoảng 16.67 lần** so với GPT-4o-mini cho cùng một bài toán thực tế.

**Mô tả một trường hợp mà chi phí cao hơn của GPT-4o là xứng đáng, và một trường hợp GPT-4o-mini là lựa chọn tốt hơn:**

> *Câu trả lời của bạn*
>
> - **GPT-4o xứng đáng:** Các tác vụ yêu cầu trí tuệ và khả năng suy luận logic phức tạp như viết/debug code nâng cao, phân tích dữ liệu chuyên sâu, hoặc sáng tạo nội dung văn học đòi hỏi cấu trúc câu phức tạp và cảm xúc tự nhiên.
> - **GPT-4o-mini tốt hơn:** Các tác vụ xử lý hàng loạt khối lượng lớn (high-volume) như chatbot thao tác cơ bản, tóm tắt đoạn văn ngắn, phân loại (classification/routing), trích xuất thực thể (NER), nơi mà thời gian phản hồi nhanh và việc tối ưu ngân sách được đặt lên hàng đầu.

---

### Bài tập 2.3 — Trải Nghiệm Người Dùng với Streaming

**Streaming quan trọng nhất trong trường hợp nào, và khi nào thì non-streaming lại phù hợp hơn?** (1 đoạn văn)

> *Câu trả lời của bạn*
> **Streaming** mang ý nghĩa sống còn trong các ứng dụng giao tiếp người-máy trực tiếp (như Chatbot UI, AI Assistant) vì nó giảm perceived latency; người dùng có thể đọc ngay những từ đầu tiên đang trào ra trong lúc AI vẫn đang suy nghĩ, tránh được cảm giác bực bội vì phải nhìn màn hình "loading" quá lâu. Ngược lại, **non-streaming** lại hoàn toàn chiếm ưu thế trong các tác vụ chạy ngầm (Background processing, API-to-API logic, Batch jobs), ví dụ như phân tích cấu trúc hàng loạt tài liệu rồi xuất ra chuẩn JSON; bởi lẽ ở các quy trình này, server chỉ cần nhận trọn vẹn kết quả cuối cùng để bóc tách dữ liệu và chạy tiếp lệnh lập trình chứ không thể xử lý từng ký tự vụn vặt đang stream.

## Danh Sách Kiểm Tra Nộp Bài

- [X] Tất cả tests pass: `pytest tests/ -v`
- [X] `call_openai` đã triển khai và kiểm thử
- [X] `call_openai_mini` đã triển khai và kiểm thử
- [X] `compare_models` đã triển khai và kiểm thử
- [X] `streaming_chatbot` đã triển khai và kiểm thử
- [X] `retry_with_backoff` đã triển khai và kiểm thử
- [X] `batch_compare` đã triển khai và kiểm thử
- [X] `format_comparison_table` đã triển khai và kiểm thử
- [X] `exercises.md` đã điền đầy đủ
- [X] Sao chép bài làm vào folder `solution` và đặt tên theo quy định
