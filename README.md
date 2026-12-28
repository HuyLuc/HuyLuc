<picture>
  <source media="(prefers-reduced-motion: reduce) and (max-width: 600px)" srcset="./assets/still/ho-guom-mobile.svg">
  <source media="(prefers-reduced-motion: reduce)" srcset="./assets/still/ho-guom.svg">
  <source media="(max-width: 600px)" srcset="./assets/ho-guom-mobile.svg">
  <img src="./assets/ho-guom.svg" width="100%" alt="Thiều Huy Lực · AI Engineer tại Hà Nội, Việt Nam. Tháp Rùa giữa Hồ Gươm trong nắng sớm.">
</picture>

<p align="center">
  <a href="mailto:huyluc323@gmail.com"><img src="./assets/email.svg" height="34" alt="Gửi email"></a>
  <a href="https://www.linkedin.com/in/huy-l%E1%BB%B1c-53485b335"><img src="./assets/linkedin.svg" height="34" alt="LinkedIn"></a>
  <a href="https://github.com/HuyLuc?tab=repositories"><img src="./assets/projects.svg" height="34" alt="Tất cả dự án trên GitHub"></a>
</p>

Mình là **Thiều Huy Lực**, AI Engineer tại **Hà Nội**. Mình xây ứng dụng AI cho người dùng Việt, từ công cụ lập hóa đơn bằng giọng nói đến trợ lý tra cứu luật. Mình phụ trách từ thiết kế luồng xử lý, đo chất lượng mô hình đến triển khai và theo dõi hệ thống.

Mình đang tìm cơ hội **AI Engineer**, **AI Application Engineer** hoặc **AI Agent Developer** tại Hà Nội.

## Dự án nổi bật

<h3><picture><source media="(prefers-reduced-motion: reduce)" srcset="./assets/still/voice.svg"><img src="./assets/voice.svg" width="38" align="absmiddle" alt=""></picture> &nbsp;Voice2Invoice · Lập hóa đơn bằng giọng nói</h3>

Chủ tiệm tạp hóa đọc đơn hàng bằng tiếng Việt. Ứng dụng nhận ra tên hàng, số lượng và các đơn vị quen thuộc như lạng, lốc, thùng, rồi tạo giỏ hàng để in hóa đơn có mã VietQR.

<picture><source media="(prefers-reduced-motion: reduce)" srcset="./assets/still/voice2invoice.svg"><img src="./assets/voice2invoice.svg" width="100%" alt="Ví dụ minh họa. Khi nghe “Hai lốc sữa, ba quả trứng”, ứng dụng thêm 2 lốc sữa và 3 quả trứng vào giỏ."></picture>

Mình chọn **PhoWhisper-small** để nhận giọng nói khi mất mạng. Trên bộ dữ liệu VIVOS, tỷ lệ lỗi từ (WER) của mô hình này là **10,18%**, so với **28,28%** của Whisper-small.

`FastAPI` · `PhoWhisper` · `Gemini` · `React` · `TypeScript` · `SQLite`

<h3><picture><source media="(prefers-reduced-motion: reduce)" srcset="./assets/still/law.svg"><img src="./assets/law.svg" width="38" align="absmiddle" alt=""></picture> &nbsp;<a href="https://github.com/HuyLuc/law-agent">Law Agent ↗</a> · Tra cứu luật lao động Việt Nam</h3>

Trợ lý tra cứu điều luật, hỏi lại khi thiếu dữ kiện và rà soát hợp đồng. Trước khi trả lời, hệ thống đối chiếu từng điều luật được trích dẫn với văn bản đã tìm thấy.

Trong bộ kiểm thử 100 câu, phiên bản V4 từ chối đúng **15/15 câu ngoài phạm vi**. [Xem kết quả đánh giá](https://github.com/HuyLuc/law-agent#kết-quả)

`Python` · `LangGraph` · `RAG` · `Tool calling`

<h3><picture><source media="(prefers-reduced-motion: reduce)" srcset="./assets/still/scan.svg"><img src="./assets/scan.svg" width="38" align="absmiddle" alt=""></picture> &nbsp;<a href="https://github.com/HuyLuc/DeepFake-Detection">Deepfake Detection ↗</a> · Phân tích ảnh và video</h3>

Người xem có thể tìm đoạn video đáng ngờ trên dòng thời gian, rồi mở bản đồ nhiệt để xem vùng ảnh nào ảnh hưởng đến dự đoán của mô hình.

`PyTorch` · `OpenCV` · `EfficientNet` · `Swin Transformer`

<details>
<summary><b>Các sản phẩm và thử nghiệm khác</b></summary>

- **[NOVIX](https://thieuhuyluc.cv)** · Cửa hàng phần mềm desktop, quản lý bản phát hành, đơn hàng và giấy phép. [Mã nguồn](https://github.com/HuyLuc/web-phan-mem)
- **ShopVibe** · Tạo nội dung bán hàng, tích hợp thanh toán PayOS và trả lời câu hỏi từ dữ liệu của cửa hàng. Chatbot chuyển yêu cầu hoàn tiền và khiếu nại cho nhân viên.
- **YouTube Pipeline** · Tự động hóa các bước nghiên cứu, viết kịch bản, thu giọng, dựng và đăng video bằng API và FFmpeg.
- **Facebook Reels Automation** · Dựng video dọc có phụ đề, chờ duyệt trước khi đăng, rồi lấy số liệu sau 24 và 72 giờ qua Meta Graph API.
- **HuyLuc Multi-Agent** · Mình đang thử nghiệm cách để các agent lập kế hoạch, phân công và đánh giá kết quả của nhau.
- **[Book Recommendation](https://github.com/HuyLuc/Book-Recommendation)** và **[Titanic Survival Prediction](https://github.com/HuyLuc/Titanic-Disaster-Prediction)** · Hai dự án học máy về gợi ý sách và phân loại dữ liệu.

</details>

## Công nghệ mình dùng

- **AI và giọng nói** · LangGraph, RAG, Gemini, OpenAI, Groq, Whisper, PhoWhisper, edge-tts
- **Ứng dụng** · Python, FastAPI, REST API, SQLite, React và TypeScript cho giao diện
- **Tự động hóa** · n8n, webhook, cron, Telegram Bot API, Meta Graph API, YouTube API, PayOS
- **Triển khai** · Docker Compose, AWS EC2, Linux, Caddy, GitHub Actions

## Kinh nghiệm và học vấn

- **iClever** · AI Engineer · 03/2026 – 09/2026
- **VinSofts** · AI Engineer · 03/2025 – 03/2026
- **Đại học Mỏ – Địa chất (HUMG)** · Công nghệ thông tin · 2021 – 2026<br>
  GPA 3,11/4,00 · TOEIC 605

<details>
<summary><b>Hoạt động trên GitHub</b></summary>

<p align="center">
  <a href="https://github.com/HuyLuc?tab=repositories"><img src="https://github-profile-summary-cards.vercel.app/api/cards/profile-details?username=HuyLuc&amp;theme=vue" alt="Biểu đồ đóng góp của HuyLuc trên GitHub"></a>
</p>

</details>

## Kết nối với mình

Bạn đang xây trợ lý AI, muốn tự động hóa công việc của cửa hàng hoặc có vị trí phù hợp ở Hà Nội? Hãy [liên hệ qua huyluc323@gmail.com](mailto:huyluc323@gmail.com) hoặc [kết nối qua LinkedIn](https://www.linkedin.com/in/huy-l%E1%BB%B1c-53485b335).

<picture><source media="(prefers-reduced-motion: reduce)" srcset="./assets/still/the-huc.svg"><img src="./assets/the-huc.svg" width="100%" alt="Cầu Thê Húc và hoa sen trên mặt Hồ Gươm"></picture>
