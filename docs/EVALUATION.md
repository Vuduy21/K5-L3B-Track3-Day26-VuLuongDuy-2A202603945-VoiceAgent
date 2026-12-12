# Đánh giá end-to-end

Hỏi bằng **giọng nói** toàn bộ câu trong `eval/questions.json` (cấu hình chốt trong
`ARCHITECTURE.md`). Lấy câu STT nghe được và câu bot trả lời từ `logs/transcript-*.jsonl`.

> 👀 Xem bài mẫu đã điền đầy đủ, có sơ đồ và biểu đồ: [`EVALUATION.example.md`](examples/EVALUATION.example.md)

## 1. Retrieval offline

Kết quả dòng cuối của `voice-agent eval`:

```text
Retrieval accuracy: 95% (19/20)
```

Câu sai duy nhất: "con trai bao nhiêu tuổi thì được cưới", vì tài liệu dùng từ "kết hôn" nên không khớp từ khoá "cưới".

## 2. Kết quả bằng giọng nói

Chỉ hỏi bằng giọng nói 5 câu của phiên đo cấu hình chốt (phiên `bf895c70`), chưa đủ 20 câu trong `eval/questions.json`. Dữ liệu lấy từ log của phiên đó.

| # | Câu hỏi (nói) | STT nghe được | Bot trả lời (tóm tắt) | Đúng tài liệu? | Ghi chú |
| --- | --- | --- | --- | --- | --- |
| 1 | Mấy tuổi thì phải làm căn cước công dân? | Mấy tuổi thì phải làm căn cước công dân? | Từ đủ 14 tuổi; dưới 14 tuổi làm theo nhu cầu | Đúng | Gọi tool, điểm 1.0 |
| 2 | Mình ở chỗ khác tỉnh... thì có phải làm đăng ký tạm trú không? | "Mình ở chỗ khác tỉnh." và "Thì có phải làm đăng ký tạm trú không?" | Sống nơi khác từ 30 ngày trở lên thì phải đăng ký tạm trú, nộp tại công an nơi ở mới | Đúng | Bị tách 2 đoạn do ngừng giữa câu, ngữ cảnh vẫn gộp được |
| 3 | Con mình mới sinh... bao lâu thì phải đi khai sinh? | "Con mình mới sinh." và "Bao lâu thì phải đi khai sinh?" | Trong 60 ngày kể từ ngày sinh, tại UBND xã hoặc phường nơi cư trú của cha hoặc mẹ | Đúng | Bị tách 2 đoạn, phát sinh 1 lần gọi LLM thừa |
| 4 | Giá vàng hôm nay là bao nhiêu? | Giá vàng hôm nay là bao nhiêu? | "Xin lỗi, mình chưa có thông tin này trong tài liệu." rồi gợi ý chủ đề khác | Từ chối đúng | Không gọi tool |
| 5 | Hộ chiếu dùng được mấy năm? (rồi ngắt lời "Dừng lại, cho mình hỏi cái khác", hỏi "Làm hộ chiếu ở đâu?") | "Hộ chiếu dùng được mấy năm?", "Dừng lại", "Cho mình hỏi cái khác?", "Làm hộ chiếu ở đâu?" | 10 năm với người từ đủ 14 tuổi; sau khi bị ngắt, trả lời nộp tại Phòng Quản lý xuất nhập cảnh hoặc trực tuyến | Đúng | Bot dừng nói gần như ngay khi bị ngắt |

## 3. Tổng hợp

| Chỉ số | Giá trị |
| --- | --- |
| Trả lời đúng tài liệu (trong phạm vi) | 4 / 4 (chỉ tính câu 1, 2, 3, 5) |
| Từ chối đúng (ngoài phạm vi) | 1 / 1 |
| Câu bịa thông tin | 0 trong phiên này (một phiên trước đó có 1 câu trả lời không bám tài liệu sau khi STT ra chữ vô nghĩa) |
| Lỗi STT (nghe sai làm hỏng câu trả lời) | 0 trong phiên này; các phiên đo trước có nghe sai "Khoan", "giá vàng", "thì" |
| Latency trung bình (s) | 2.89 (đo từ log, 6 lượt trả lời) |

## 4. Phân tích lỗi

1. **STT nghe sai và tách câu (STT, VAD):** "Khoan" bị nghe thành "Juan"; "giá vàng" thành "Dạ và"; một phiên có đoạn chữ Lào dẫn tới câu trả lời không bám tài liệu. Câu có ngừng nửa giây bị tách thành hai đoạn ở cả hai lần thử với `VAD_STOP_SECS=0.5`. Đã đổi cụm ngắt lời sang "Dừng lại"; đề xuất thử `VAD_STOP_SECS` lớn hơn hoặc gợi ý ngôn ngữ cho STT, chưa thử.
2. **Từ chối không qua tool (prompt):** với câu ngoài phạm vi, LLM trả lời đúng câu từ chối nhưng không gọi `search_knowledge` như quy tắc 3. Kết quả đúng nhưng không được xác nhận bằng retrieval. Đề xuất ép gọi tool cho mọi câu hỏi kiến thức; chưa làm để giữ các cấu hình đo so sánh được.
3. **Retrieval bỏ sót từ đồng nghĩa (retrieval):** "cưới" không khớp "kết hôn" nên eval sai 1/20. Đề xuất thêm từ đồng nghĩa vào tiêu đề mục tương ứng.

Ngoài ra, lời chào xuất hiện hai lần trong ngữ cảnh gửi cho LLM, có thể do lỗi từ thư viện; chưa ảnh hưởng kết quả.
