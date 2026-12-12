# Voice Agent Architecture Record

## 1. System overview

Luồng xử lý từ âm thanh người dùng đến âm thanh trả lời qua WebRTC (`http://localhost:7860/client`):

```text
Mic ─► WebRTC ─► Silero VAD ─► Deepgram STT ─► Groq LLM ◄──► search_knowledge (knowledge/faq.md)
                                                    │
Loa ◄── WebRTC ◄────────────── Cartesia TTS ◄───────┘
                                                    │
                                              logs/transcript-*.jsonl
```

- **Domain đã chọn:** Quán cà phê **Moka Coffee** (`knowledge/faq.md`, 16 mục FAQ).
- **Người dùng mục tiêu:** Khách hàng muốn hỏi nhanh thông tin quán (giờ mở cửa, địa chỉ, gửi xe, wifi, ổ cắm, menu, bánh ngọt, thanh toán, giao hàng, ưu đãi).
- **Phạm vi:** Chỉ trả lời các câu hỏi có trong `knowledge/faq.md`; từ chối lịch sự với các câu hỏi ngoài phạm vi (thời tiết, giá vàng, kiến thức chung...).

## 2. Thành phần và cấu hình chốt

| Thành phần | Provider / model | Tham số chính | Lý do chọn |
| --- | --- | --- | --- |
| STT | `deepgram` / `nova-3` | `language=vi` | Streaming STT tốc độ cao, có gói credit miễn phí cho lab. |
| LLM | `openai` (Groq endpoint) / `openai/gpt-oss-120b` | `LLM_BASE_URL=https://api.groq.com/openai/v1`, `temperature=0.3`, `max_tokens=500` | Hỗ trợ tool calling tiếng Việt tốt, ổn định và không bị giới hạn `free-models-per-day` như OpenRouter free. |
| TTS | `cartesia` / mặc định của Pipecat | `voice=db6b0ed5-d5d3-463d-ae85-518a07d3c2b4`, `speed=1.0` | Hỗ trợ streaming âm thanh nhanh, dùng được free tier. |
| VAD / turn-taking | Silero VAD | `VAD_STOP_SECS=1.0`, `VAD_CONFIDENCE=0.7`, `ALLOW_INTERRUPTIONS=true` | Giảm hẳn hiện tượng cắt ngang câu khi người dùng ngập ngừng so với `0.2s` và `0.6s`, vẫn giữ được barge-in. |
| Knowledge base | `knowledge/faq.md` (16 mục tự soạn) | `KB_TOP_K=3`, `KB_MIN_SCORE=0.2` | Đạt 100% (18/18) trên bộ đánh giá retrieval offline `eval/questions.json`. |

## 3. Grounding và an toàn

- **System prompt (`src/voice_agent/prompts.py`):** Bắt buộc LLM luôn gọi tool `search_knowledge` trước khi trả lời câu hỏi về thông tin/kiến thức; trả lời ngắn gọn bằng tiếng Việt phù hợp đọc thành tiếng, không dùng markdown.
- **Xử lý `found=false`:** Khi `search_knowledge` trả về `found=false` (điểm khớp < `KB_MIN_SCORE=0.2`), LLM từ chối lịch sự ("Xin lỗi, mình chưa có thông tin này trong tài liệu...") và gợi ý người dùng hỏi về chủ đề của quán Moka Coffee, không tự suy đoán hoặc bịa thông tin.
- **Bảo mật:** API key lưu hoàn toàn trong `.env` (được `.gitignore` loại trừ); file `logs/transcript-*.jsonl` chỉ lưu text hội thoại (user/assistant, timestamp, cờ `interrupted`), không ghi API key hay file ghi âm.

## 4. Thí nghiệm tuning

Mỗi cấu hình được kiểm tra thực tế qua mic với cùng 5 câu: *(1) Mấy giờ quán mở cửa? (2) Quán nằm ở đâu? (3) Pass wifi là gì? (4) Menu/món ngon? (5) Giá vàng hôm nay bao nhiêu?*

| # | Thay đổi so với cấu hình trước | Thời gian chờ cảm nhận / ghi chú latency | Số lần bị cắt / tách câu | Đúng / tổng | Nhận xét |
| --- | --- | --- | ---: | ---: | --- |
| 1 | `VAD_STOP_SECS=0.2`, LLM OpenRouter (`nvidia/nemotron-3.5-lightning:free`) | Phản hồi khá nhanh nhưng dễ chạm rate limit (`429`) | Nhiều (câu 1 và 4 bị tách thành 2–4 đoạn nhỏ) | 3 / 5 | `0.2s` quá nhạy, ngập ngừng nhẹ là bot ngắt lượt; 2 câu miss do tách câu và STT nghe nhầm. |
| 2 | `VAD_STOP_SECS=0.6`, đổi LLM sang Groq (`openai/gpt-oss-120b`) | Phản hồi nhanh và ổn định hơn nhờ Groq | 0 lần tách câu gây lỗi | 4 / 5 | `0.6s` mượt hơn rõ rệt; câu 4 STT nghe "món" thành "muốn" nên bot hỏi lại làm rõ. |
| 3 | `VAD_STOP_SECS=1.0`, giữ Groq (`openai/gpt-oss-120b`) | Chờ kết thúc lượt lâu hơn ~0.4s so với `0.6s` nhưng tổng thể vẫn mượt | 0 | 5 / 5 | Đạt 5/5 câu chuẩn, không bị tách câu khi ngập ngừng. Chọn làm **cấu hình chốt**. |

**Kết luận cấu hình chốt và trade-off:** Chọn **Cấu hình 3** (`VAD_STOP_SECS=1.0`, Groq `openai/gpt-oss-120b`, Deepgram `nova-3`, Cartesia, `ALLOW_INTERRUPTIONS=true`). Trade-off là tăng `VAD_STOP_SECS` lên `1.0s` làm độ trễ chờ kết thúc lượt tăng thêm khoảng 0.4–0.8s so với `0.6s`/`0.2s`, nhưng đổi lại người dùng nói tiếng Việt có nhịp nghỉ tự nhiên mà không bị bot cắt ngang câu.

## 5. Failure policy

| Tình huống | Hành vi mong muốn | Đã kiểm tra? |
| --- | --- | --- |
| Câu hỏi ngoài tài liệu | Từ chối lịch sự, gợi ý chủ đề khác | Đã kiểm tra ("Giá vàng hôm nay bao nhiêu?", "Thời tiết Hà Nội hôm nay như thế nào?") — bot từ chối đúng. |
| STT nghe sai / câu mơ hồ | Hỏi lại một câu ngắn hoặc báo chưa rõ | Đã kiểm tra (khi STT nghe "món" thành "muốn", bot hỏi lại để làm rõ ý). |
| Người dùng ngắt lời | Bot dừng phát âm thanh ngay và xử lý câu mới (`interrupted=true`) | Đã kiểm tra trong `transcript-8bff3fcb.jsonl` (ngắt lời khi bot đang đọc menu). |
| Provider lỗi 401/429/timeout | Phát hiện qua `voice-agent check --online` hoặc event lỗi; chuyển provider dự phòng | Đã gặp thực tế HTTP 401/404/429 với OpenAI/OpenRouter và xử lý bằng chuyển sang Groq. |
| Người dùng im lặng lâu | VAD không kích hoạt lượt giả, giữ phiên chờ ổn định | Đã kiểm tra khi nghỉ giữa các câu hỏi trong phiên WebRTC. |

## 6. Reproducibility

- **Môi trường:** Windows, Python `3.12.7`, `pipecat-ai==1.18.0`.
- **Cài đặt:** `python -m venv .venv`, `pip install -e ".[dev]"`.
- **Kiểm tra:** `.\.venv\Scripts\voice-agent.exe check --online`, `.\.venv\Scripts\voice-agent.exe eval`, `.\.venv\Scripts\pytest.exe -q`.
- **Chạy server:** `.\.venv\Scripts\voice-agent.exe run` và truy cập `http://localhost:7860/client` trên trình duyệt.
