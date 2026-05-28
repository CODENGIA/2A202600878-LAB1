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

---

## Phần 2 — Bài Tập Mở Rộng (1:00–1:30)

### Bài tập 2.1 — Độ Nhạy Của Temperature
Gọi `call_openai` với các giá trị temperature 0.0, 0.5, 1.0 và 1.5 sử dụng prompt **"Hãy kể cho tôi một sự thật thú vị về Việt Nam."**

**Bạn nhận thấy quy luật gì qua bốn phản hồi?** (2–3 câu)
> Temperature = 0.0 cho output xác định và nhất quán. Khi temperature tăng, output ngẫu nhiên hơn và đa dạng hơn. Ở temperature cao, model có thể đưa ra thông tin ít có khả năng xảy ra.

**Bạn sẽ đặt temperature bao nhiêu cho chatbot hỗ trợ khách hàng, và tại sao?**
> 0.3–0.5. Chatbot cần nhất quán, chính xác nhưng vẫn đa dạng để tránh lặp lại cơ khí. Quá thấp làm responses giống nhau, quá cao dẫn thông tin không chính xác hoặc phản ứng không phù hợp.

---

### Bài tập 2.2 — Đánh Đổi Chi Phí
Xem xét kịch bản: 10.000 người dùng hoạt động mỗi ngày, mỗi người thực hiện 3 lần gọi API, mỗi lần trung bình ~350 token.

**Ước tính xem GPT-4o đắt hơn GPT-4o-mini bao nhiêu lần cho workload này:**
> GPT-4o đắt hơn khoảng 25-27 lần. Tính: 10.000 người × 3 lần × 350 tokens = 10.500.000 tokens/ngày. GPT-4o ($5/1M input + $15/1M output) chi ~$105/ngày, GPT-4o-mini ($0.15/1M input + $0.60/1M output) chi ~$3.94/ngày (giả sử 50% input/output).

**Mô tả một trường hợp mà chi phí cao hơn của GPT-4o là xứng đáng, và một trường hợp GPT-4o-mini là lựa chọn tốt hơn:**
> Xứng đáng dùng GPT-4o cho chăm sóc sức khỏe (medical diagnosis) - độ chính xác tối quan trọng vì lỗi ảnh hưởng mạng sống. GPT-4o reasoning tốt, ít hallucinate, đủ bù chi phí cao. GPT-4o-mini phù hợp chatbot bán hàng, phân loại email, trợ lý đơn - task không yêu cầu reasoning phức tạp, tiết kiệm chi phí quan trọng hơn.

---

### Bài tập 2.3 — Trải Nghiệm Người Dùng với Streaming
**Streaming quan trọng nhất trong trường hợp nào, và khi nào thì non-streaming lại phù hợp hơn?** (1 đoạn văn)
> Streaming quan trọng cho ứng dụng real-time (chatbot web, trợ lý ảo) nơi người dùng chờ output. Streaming giảm cảm giác chờ, cải thiện UX, tạo cảm giác app nhanh. Non-streaming phù hợp batch job, email tự động, backend tasks không cần tức thời. Non-streaming đơn giản hơn implement, dễ bắt lỗi, phù hợp khi cần response hoàn chỉnh trước quyết định.

---

### Bài tập 2.4 — Retry với Exponential Backoff
Viết code test `retry_with_backoff` bằng cách:
1. Tạo một hàm thử ở lần đầu tiên, thành công ở lần thứ 2
2. Gọi `retry_with_backoff(hàm)` và xác nhận nó trả về kết quả đúng sau khi retry

**Tại sao exponential backoff quan trọng hơn linear backoff khi xử lý API rate limits?**
> *Câu trả lời của bạn*

---

### Bài tập 2.5 — Batch Compare
Viết code gọi `batch_compare` với danh sách 3 prompts khác nhau. In bảng kết quả dùng `format_comparison_table`.

**Tên của 3 prompts bạn chọn là gì, và tại sao bạn chọn chúng để so sánh GPT-4o vs GPT-4o-mini?**
> *Câu trả lời của bạn*

---

### Bài tập 2.6 — Định Dạng Bảng
Nhìn vào output của `format_comparison_table`, hãy:
1. Mô tả cấu trúc và cách dữ liệu được hiển thị
2. Đề xuất 1 cách cải thiện định dạng hoặc thêm một cột mới

**Mô tả và đề xuất cải thiện:**
> *Câu trả lời của bạn*


## Danh Sách Kiểm Tra Nộp Bài
- [ ] Tất cả tests pass: `pytest tests/ -v`
- [ ] `call_openai` đã triển khai và kiểm thử
- [ ] `call_openai_mini` đã triển khai và kiểm thử
- [ ] `compare_models` đã triển khai và kiểm thử
- [ ] `streaming_chatbot` đã triển khai và kiểm thử
- [ ] `retry_with_backoff` đã triển khai và kiểm thử
- [ ] `batch_compare` đã triển khai và kiểm thử
- [ ] `format_comparison_table` đã triển khai và kiểm thử
- [ ] `exercises.md` đã điền đầy đủ
- [ ] Sao chép bài làm vào folder `solution` và đặt tên theo quy định 
