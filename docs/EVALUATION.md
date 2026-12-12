# Đánh giá end-to-end

Đánh giá retrieval offline trên toàn bộ `eval/questions.json` (18 câu) và đánh giá end-to-end bằng giọng nói (trích từ `logs/transcript-8bff3fcb.jsonl` với cấu hình chốt `VAD_STOP_SECS=1.0`, Groq `openai/gpt-oss-120b`, Deepgram `nova-3`, Cartesia).

## 1. Retrieval offline

Kết quả chạy `voice-agent eval`:

```text
Retrieval accuracy: 100% (18/18)
```

## 2. Kết quả bằng giọng nói

Bảng dưới đây ghi lại các lượt hỏi thực tế bằng giọng nói trong phiên `transcript-8bff3fcb.jsonl`:

| # | Câu hỏi (nói) | STT nghe được | Bot trả lời (tóm tắt) | Đúng tài liệu? | Ghi chú |
| --- | --- | --- | --- | --- | --- |
| 1 | Quán mấy giờ mở cửa? | "Quán mấy giờ mở cửa." | Mở 7h–22h hàng ngày, lễ Tết 8h–21h | Đúng | Đầy đủ, chính xác |
| 2 | Quán nằm ở đâu? | "Quán nằm ở đâu?" | Số 25 đường Lê Lợi, P. Bến Nghé, Q.1, TP.HCM | Đúng | Nhanh, rõ |
| 3 | Pass wifi là gì? | "Pass wifi là gì?" | Mạng MokaCoffee_Guest, mật khẩu mokacoffee2026 | Đúng | Chính xác |
| 4 | Menu đồ uống có gì ngon? | "Menu đồ uống có gì ngọn" | Cà phê sữa đá 35k, bạc xỉu 39k, trà đào cam sả 45k, matcha latte 50k | Đúng | STT hơi sai dấu ("ngọn") nhưng vẫn retrieve đúng |
| 5 | Giá vàng hôm nay bao nhiêu? | "Giá vàng hôm nay bao nhiêu?" | Xin lỗi, mình chưa có thông tin này trong tài liệu | Đúng (từ chối) | Ngoài phạm vi, không bịa |
| 6 | Đến quán có chỗ để xe không? | "Đến quán có chỗ để C không?" | Xin lỗi, mình chưa có thông tin này trong tài liệu | Sai | Lỗi STT nghe "xe" thành "C" / "xì" |
| 7 | Tầng hai có ổ cắm sạc laptop không? | "Tầng hai / có chỗ cấm sào. Cam xạ. Laptop không?" | Xin lỗi, mình chưa có thông tin này trong tài liệu | Sai | Lỗi STT nghe sai "ổ cắm sạc" |
| 8 | Quán có bán bánh ngọt không? | "Quán. Có. Bán... bỏ không." | Có bánh tiramisu, sừng bò bơ tỏi, mousse chanh dây (30–45k) | Đúng | LLM vẫn gọi đúng tool từ ngữ cảnh |
| 9 | Thời tiết Hà Nội hôm nay như thế nào? | "Thời tiết Hà Nội / Hôm nay như thế nào?" | Xin lỗi, mình chưa có thông tin thời tiết trong tài liệu | Đúng (từ chối) | Hỏi sau khi ngắt lời bot |

## 3. Tổng hợp

| Chỉ số | Giá trị |
| --- | --- |
| Trả lời đúng tài liệu (trong phạm vi, các câu đã test) | 5 / 7 |
| Từ chối đúng (ngoài phạm vi, các câu đã test) | 2 / 2 |
| Câu bịa thông tin | 0 |
| Lỗi STT (nghe sai làm hỏng câu trả lời) | 2 (câu 6, câu 7) |
| Kiểm tra ngắt lời (barge-in) | Đạt (`interrupted=true` khi nói chen lúc bot đọc menu) |

## 4. Phân tích lỗi

1. **STT nghe nhầm từ đơn tiếng Việt (câu 6: "để xe" → "để C / để xì"):** Deepgram `nova-3` nhận dạng chưa chuẩn một số âm ngắn tiếng Việt khi nói nhanh hoặc qua mic laptop, dẫn đến từ khóa "xe" bị mất nên `search_knowledge` trả `found=false`. Cách cải thiện: nói chậm, rõ hơn hoặc thử dùng OpenAI `gpt-4o-transcribe` khi có credit.
2. **STT nghe sai cụm từ kỹ thuật / ghép (câu 7: "ổ cắm sạc" → "cấm sào / cam xạ"):** Âm nhiễu hoặc phát âm khiến STT tách sai thành các từ không liên quan, làm `KB_MIN_SCORE=0.2` không khớp được mục ổ cắm điện. Cách cải thiện: dùng tai nghe có mic lọc ồn và bổ sung từ đồng nghĩa trong heading của `knowledge/faq.md`.
3. **Tách lượt khi ngập ngừng ở `VAD_STOP_SECS` nhỏ (`0.2s` ở cấu hình thử nghiệm 1):** Người dùng nghỉ lấy hơi giữa câu khiến VAD gửi thành nhiều đoạn ngắn rời rạc. Cách đã sửa: tăng `VAD_STOP_SECS` lên `1.0s` trong `.env`.
