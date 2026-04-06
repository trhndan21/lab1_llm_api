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
> *Mình thấy rõ là khi tăng dần temperature từ 0.0 lên 1.5, độ bay bổng và ngẫu nhiên của câu trả lời tăng theo tương ứng. Ở mức 0.0, AI trả lời rập khuôn, test thử nhiều lần đều trả về cùng một thông tin giống hệt nhau. Nhưng khi đẩy lên mức 1.5, cấu trúc câu bắt đầu thay đổi liên tục, từ ngữ sáng tạo hơn nhưng cũng dễ bị lủng củng và đôi khi sinh ra các thông tin không có thật.*

**Bạn sẽ đặt temperature bao nhiêu cho chatbot hỗ trợ khách hàng, và tại sao?**
> *Đối với chatbot chăm sóc khách hàng, mình sẽ set temperature ở mức rất thấp, khoảng 0.1 đến 0.2. Vì mảng CSKH cực kỳ cần tính chính xác, nhất quán và bám sát tuyệt đối vào chính sách của công ty. Chúng ta không thể để chatbot tự nhiên sáng tạo ra một mã giảm giá ảo hay tự ý hứa hẹn đền bù sai quy định cho khách chỉ vì lỡ để temperature quá cao được.*

---

### Bài tập 2.2 — Đánh Đổi Chi Phí
Xem xét kịch bản: 10.000 người dùng hoạt động mỗi ngày, mỗi người thực hiện 3 lần gọi API, mỗi lần trung bình ~350 token.

**Ước tính xem GPT-4o đắt hơn GPT-4o-mini bao nhiêu lần cho workload này:**
> *Dựa trên bảng giá, phí token đầu ra của GPT-4o ($0.010) đắt gấp khoảng 16,6 lần so với bản mini ($0.0006). Cụ thể với workload này (10.000 user * 3 calls * 350 tokens), mỗi ngày hệ thống sinh ra khoảng 10,5 triệu token. Nếu chạy GPT-4o sẽ tốn tầm $105/ngày, trong khi dùng GPT-4o-mini chỉ tốn khoảng $6.3/ngày. Mức chênh lệch chi phí là khổng lồ nếu nhân lên theo tháng.*

**Mô tả một trường hợp mà chi phí cao hơn của GPT-4o là xứng đáng, và một trường hợp GPT-4o-mini là lựa chọn tốt hơn:**
> *Bỏ tiền cho GPT-4o đáng khi hệ thống cần xử lý các bài toán có logic siêu phức tạp, đòi hỏi khả năng suy luận sâu và bám sát ngữ cảnh (ví dụ: AI phân tích hợp đồng pháp lý, đánh giá rủi ro tài chính, hoặc đóng vai trò Supervisor Agent để điều phối các AI khác). Lúc này, tốn tiền để ra kết quả đúng còn hơn tiết kiệm mà đền bù thiệt hại do AI làm sai.
GPT-4o-mini phù hợp cho các tác vụ tự động hóa lặp đi lặp lại với khối lượng dữ liệu lớn nhưng logic đơn giản. Ví dụ: tự động parse dữ liệu từ text sang dạng JSON, phân loại email, tóm tắt tin tức hàng ngày, hoặc chatbot giao tiếp tán gẫu thông thường.*

---

### Bài tập 2.3 — Trải Nghiệm Người Dùng với Streaming
**Streaming quan trọng nhất trong trường hợp nào, và khi nào thì non-streaming lại phù hợp hơn?** (1 đoạn văn)
> *Streaming quan trọng ở các ứng dụng có tính tương tác trực tiếp với người dùng cuối như Chatbot, trợ lý ảo. Ở các hệ thống này, việc bắt user phải nhìn màn hình treo 5-10 giây để chờ một câu trả lời dài sẽ gây ức chế; lúc này, việc chữ hiện ra dần giúp giữ chân người dùng tốt hơn. Ngược lại, Non-streaming lại là thiết kế bắt buộc cho các backend processing hoặc batch processing. Ví dụ như viết một kịch bản AI tự động tóm tắt 1000 cái email mỗi đêm rồi nhét vào Database. Lúc này không có ai ngồi nhìn màn hình cả, và việc dùng Non-streaming giúp quá trình error handling cũng như trích xuất dữ liệu có cấu trúc dễ dàng và toàn vẹn hơn.*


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
