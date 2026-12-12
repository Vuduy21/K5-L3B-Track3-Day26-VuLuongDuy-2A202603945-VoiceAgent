# Voice Agent Architecture Record

Team cập nhật tài liệu này cùng source. Ghi quyết định kiểm chứng được (số liệu, file, lệnh),
không ghi API key. `voice-agent submission-check` fail nếu còn chữ `TODO`.

> 👀 Xem bài mẫu đã điền đầy đủ, có sơ đồ và biểu đồ: [`ARCHITECTURE.example.md`](docs/examples/ARCHITECTURE.example.md)

## 1. System overview

Mô tả luồng từ âm thanh người dùng đến âm thanh trả lời, gồm transport, VAD, STT, LLM, tool,
TTS và nơi ghi transcript. Sửa sơ đồ nếu bạn thay đổi pipeline.

```text
Mic ─► WebRTC ─► VAD ─► STT ─► LLM ◄──► search_knowledge
                                │
Loa ◄── WebRTC ◄──────── TTS ◄──┘
```

Domain: thủ tục hành chính cơ bản cho công dân Việt Nam (căn cước, cư trú, khai sinh, kết hôn, hộ chiếu, lý lịch tư pháp, cổng dịch vụ công, VNeID). Người dùng mục tiêu là người dân cần hướng dẫn chung bằng giọng nói. Agent chỉ trả lời trong 17 mục của `knowledge/faq.md` và từ chối câu ngoài phạm vi.

## 2. Thành phần và cấu hình chốt

| Thành phần | Provider / model | Tham số chính | Lý do chọn |
| --- | --- | --- | --- |
| STT | OpenAI `gpt-4o-transcribe` | Tiếng Việt | Hỗ trợ tiếng Việt, dùng chung một API key. Nhược điểm: TTFB ~1.8s, thỉnh thoảng nghe sai ("Khoan" thành "Juan", "giá vàng" thành "Dạ và") |
| LLM | OpenAI `gpt-4.1-mini` | `temperature=0.3`, `LLM_MAX_TOKENS=150` | Gọi tool ổn định, TTFB ~1s; đổi sang `gpt-4o-mini` không nhanh hơn |
| TTS | OpenAI Realtime TTS `gpt-realtime-2.1-mini` | voice `marin`, speed 1.0 | Đọc tiếng Việt tự nhiên, TTFB 0.4–0.8s |
| VAD / turn-taking | Silero VAD + Smart Turn v3 | `VAD_STOP_SECS=0.5`, confidence 0.7, cho phép ngắt lời | Ngắt lời hoạt động tốt (bot dừng trong ~0.02s). 0.5s chưa chặn hết cắt lời oan, xem mục 4 |
| Knowledge base | `knowledge/faq.md`, 17 mục, tự soạn từ kiến thức chung (chưa đối chiếu nguồn chính thức, không có phí và thời gian xử lý) | `KB_TOP_K=3`, `KB_MIN_SCORE=0.2` (mặc định) | Tìm theo từ khoá có IDF và bỏ dấu; `voice-agent eval` đạt 19/20 (95%) |

## 3. Grounding và an toàn

System prompt bắt buộc: luôn trả lời tiếng Việt, không dùng markdown vì câu trả lời được đọc thành tiếng, và với mọi câu hỏi kiến thức phải gọi `search_knowledge` trước rồi chỉ dùng kết quả tool, không bịa. Khi tool trả `found=false`, bot nói "Xin lỗi, mình chưa có thông tin này trong tài liệu." rồi gợi ý chủ đề khác. Chào hỏi và cảm ơn không cần gọi tool. Persona yêu cầu trả lời tối đa hai câu, không thêm lời khuyên ngoài tài liệu.

Giới hạn đã quan sát: với câu ngoài phạm vi (giá vàng) LLM từ chối đúng nhưng không gọi tool như quy tắc 3; khi STT ra văn bản vô nghĩa (một phiên có chữ Lào) bot từng trả lời không bám tài liệu. Chưa có cơ chế ép gọi tool. Log chỉ ghi câu hỏi, điểm tìm kiếm và đường dẫn transcript; API key được che (`sk-p…t8UA`), `.env` và thư mục `logs/` không đưa lên git.

## 4. Thí nghiệm tuning

Đo latency = từ lúc ngừng nói đến lúc nghe tiếng đầu tiên của bot (bấm giờ hoặc đọc TTFB
trong log). Mỗi cấu hình hỏi cùng ≥ 5 câu.

| # | Thay đổi so với baseline | Latency TB (s) | Số lần bị cắt lời | Đúng / tổng | Nhận xét |
| --- | --- | ---: | ---: | ---: | --- |
| 0 | Baseline: `gpt-4.1-mini`, `gpt-4o-transcribe`, `gpt-realtime-2.1-mini` (voice marin), `VAD_STOP_SECS=0.2`, `LLM_MAX_TOKENS=300` | 3.02 | 0 | 5/5 | TTFB TB: STT 1.37s, LLM 1.03s (lần 1) và 0.80s (sau tool), TTS 0.57s. Smart Turn chờ thêm 3s ở 2 lượt. Latency tính từ `User stopped speaking` đến `Bot started speaking` trong log |
| 1 | Persona ngắn (tối đa 2 câu, bỏ câu xác nhận, hỏi lại khi nghe không rõ), `LLM_MAX_TOKENS=150`; còn lại như baseline | 3.25 | 0 | 5/5 | TTFB TB: STT 1.48s (4/5 câu có số), LLM 1.13s (lần 1) và 0.92s (sau tool), TTS 0.66s. Thời gian bot nói câu 1–3 giảm từ ~14.3s xuống ~8.3s, nhưng độ trễ đến tiếng đầu tiên không giảm (3.25s so với 3.02s, chênh lệch nằm trong dao động của LLM/STT) |
| 2 | Như cấu hình 1 nhưng `LLM_MODEL=gpt-4o-mini` (thử trước `gpt-4.1-nano` nhưng OpenAI đã ngừng hỗ trợ, API trả 404 nên bot không trả lời được) | 3.02 | 0 | 5/5 | TTFB TB: STT 1.79s, LLM 1.03s (lần 1) và 0.85s (sau tool), TTS 0.79s. LLM nhỏ hơn không làm giảm độ trễ so với `gpt-4.1-mini`, vì phần lớn thời gian nằm ở STT, TTS và chuỗi gọi tool. Cắt lời: bot dừng nói sau 0.02s kể từ lúc người dùng bắt đầu nói chen |
| 3 | Như cấu hình 1 (`gpt-4.1-mini`, persona ngắn, `LLM_MAX_TOKENS=150`) nhưng `VAD_STOP_SECS=0.5` (thay vì 0.2) | 2.89 (TB 6 lượt trả lời: 3.54, 2.85, 3.27, 1.79, 3.14, 2.77) | 2 (cả 2 câu có ngập ngừng nửa giây vẫn bị tách thành 2 đoạn STT; câu 3 còn gây 1 lần gọi LLM thừa với đoạn "Con mình mới sinh.") | 5/5 | TTFB TB: STT 1.82s, LLM 1.10s (lần 1) và 0.78s (sau tool), TTS 0.42s. Cắt lời: bot dừng nói sau 0.005s kể từ lúc người dùng nói chen. Cả 2 đoạn bị tách đều được gộp lại trong ngữ cảnh nên câu trả lời vẫn đúng. Tăng VAD lên 0.5s không giảm cắt lời oan và độ trễ không tăng rõ rệt |

Kết luận cấu hình chốt và trade-off: chốt `gpt-4.1-mini`, persona ngắn, `LLM_MAX_TOKENS=150`, `VAD_STOP_SECS=0.5` (độ trễ 2.89s, thấp nhất trong 4 cấu hình nhưng chênh lệch nằm trong dao động giữa các lần đo vì mẫu chỉ 5 câu). Đổi LLM nhỏ hơn không giúp ích vì độ trễ chủ yếu nằm ở STT (~1.8s) và TTS. Tăng `VAD_STOP_SECS` lên 0.5 chưa chặn được cắt lời oan khi người dùng ngừng khoảng nửa giây; muốn chặn cần giá trị lớn hơn (ví dụ 0.8s) và sẽ đổi lấy độ trễ cao hơn, chưa thử trong lab này.

## 5. Failure policy

| Tình huống | Hành vi mong muốn | Đã kiểm tra? |
| --- | --- | --- |
| Câu hỏi ngoài tài liệu | Từ chối lịch sự, gợi ý chủ đề khác | Có: "Giá vàng hôm nay..." bot từ chối đúng câu mẫu (cấu hình 3), nhưng không qua tool |
| STT nghe sai / câu mơ hồ | Hỏi lại một câu ngắn | Một phần: gặp STT sai và đoạn bị tách, chưa kiểm tra riêng việc bot hỏi lại |
| Người dùng ngắt lời | Bot dừng nói ngay và xử lý câu mới | Có: bot dừng sau 0.005–0.02s, câu "Làm hộ chiếu ở đâu?" được trả lời đúng |
| Provider lỗi 401/429/timeout | Bot không trả lời được, lỗi hiện trong log; cần nạp credit hoặc đổi model rồi restart | Có gặp: 429 hết credit và 404 với `gpt-4.1-nano`; bot im lặng, chưa có câu xin lỗi bằng giọng nói |
| Người dùng im lặng lâu | Bot chờ, không tự nói | Chưa kiểm tra riêng; trong các phiên đo bot không tự nói khi người dùng im lặng |

## 6. Reproducibility

Python 3.11.9, `pipecat-ai` 1.18.0, Windows 11, trình duyệt Electron (client Pipecat), mạng thường. Lệnh chạy: `voice-agent run` rồi mở `http://localhost:7860/client`. Cấu hình lấy từ `.env`, tiến trình phải được restart sau mỗi lần sửa.
