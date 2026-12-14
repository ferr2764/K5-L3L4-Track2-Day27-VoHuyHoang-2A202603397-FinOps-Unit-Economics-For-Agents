# Bài làm Ngày 27 · FinOps

Họ tên: Võ Huy Hoàng
Mã sinh viên: 2A202603397

> Trả lời ngắn gọn, dẫn số liệu bạn chạy được. Câu hỏi đầy đủ nằm trong README của từng bài.

## Bài 1 · Unit economics

1. **So sánh A (Sonnet) vs B (Haiku):**
   - **Per call:** B (`$0.0005/call`) rẻ hơn A (`$0.0100/call`) **20 lần**.
   - **Per resolved ticket:** B (`$0.6486/resolved ticket`) đắt hơn A (`$0.1652/resolved ticket`) **~3.93 lần**.
   - **Term chiếm phần lớn cost của B:** Chi phí **human escalation** (`30 × $1.50 = $45.00` trên tổng `$45.40`, chiếm ~99.1%).
2. **Điểm hoà vốn chi phí escalation `h`:** Giải phương trình `(3.20 + 8h) / 92 = (0.40 + 30h) / 70` → `h ≈ $0.0851/ticket` (~8.5 cents). Chỉ khi chi phí escalate xuống dưới mức này thì Haiku mới rẻ hơn Sonnet trên mỗi resolved ticket.
3. **Vì sao đo "requests served" hay "per token" dễ đánh lừa:** Các chỉ số này chỉ phản ánh chi phí đầu vào kỹ thuật mà bỏ qua **chất lượng đầu ra (resolution rate)** và **chi phí ẩn** (số vòng lặp retry, tool calls, và đặc biệt là human escalation khi agent thất bại). Model rẻ hơn per token nhưng giải quyết kém sẽ làm tổng chi phí trên mỗi kết quả kinh doanh tăng mạnh.

## Bài 2 · Visibility & attribution

1. **Tenant tốn nhất tháng này (prod):** `acme` đứng đầu với `$0.1320` (`40.8%`), tiếp theo là `lawfirm` (`$0.1160`, `35.8%`) và `startup_x` (`$0.0487`, `15.1%`). Nhóm `(untagged)` chiếm `$0.0270` (`8.3%`), khiến câu trả lời chưa tuyệt đối chính xác — nếu phần untagged này thuộc về `lawfirm` thì `lawfirm` (`$0.1160 + $0.0270 = $0.1430`) sẽ vượt `acme`.
2. **Luật ở gateway để `untagged_share` về 0 mà không chặn nhầm:**
   - Gắn tag mặc định từ thông tin xác thực (API key / JWT / service account) ở tầng gateway (ví dụ suy ra `user_id` và `tenant` từ API key), chỉ từ chối (`400 Bad Request`) ở môi trường `prod` nếu thiếu tag bắt buộc không thể suy ra (như `feature`).
   - Hoặc áp dụng chế độ **warn-only / shadow** ở `dev`/`staging` và **enforce** dần theo từng service trên `prod` sau khi đã có default fallback.
3. **Showback hay chargeback trước?** Nên bắt đầu bằng **showback** vì hiện vẫn còn `5.8%` spend prod thiếu tag bắt buộc và `8.3%` chưa gắn được tenant. **Rủi ro của showback:** các team không chịu áp lực tài chính trực tiếp nên có thể ít động lực tối ưu hoặc sửa tag (cần kết hợp review định kỳ và đặt ngưỡng cảnh báo).

## Bài 3 · Routing & cascade theo Pareto

1. **Ngưỡng chọn với gate 90%:** Ngưỡng `0.6` (`resolution 90.5%`, `$0.00199/resolved`). So với baseline 100% Sonnet (`$0.00819/resolved`), ngưỡng này tiết kiệm **~75.7%** cost per resolved ticket (`(0.00819 - 0.00199) / 0.00819`).
2. **Khi `human_cost_usd=1.5`:** Ngưỡng tối ưu nhảy lên **`1.0`** (`resolution 98.3%`, `$0.03454/resolved`) — tức là escalate 100% sang Sonnet. Vì chi phí human escalation (`$1.50/ticket`) đắt gấp hàng trăm lần phí gọi Sonnet (~`$0.008`), nên chỉ cần giữ được thêm vài % ticket resolved bằng Sonnet đã tiết kiệm hơn rất nhiều so với để lọt ticket sang người xử lý.
3. **Ngưỡng cascade đắt hơn gọi thẳng Sonnet:** Tại ngưỡng **`1.0`** (`$0.00860/resolved` > `$0.00819/resolved` của Sonnet-only). Lý do: mọi ticket đều bị escalate nên phải **trả cả hai lần call** (Haiku + Sonnet) nhưng resolution rate vẫn chỉ bằng Sonnet (`98.3%`), phần chênh `$0.00041/resolved` chính là phí gọi Haiku bị dư.
4. **Cần kiểm thêm trước khi đưa vào production:**
   - **Calibration của `small_confidence`** trên dữ liệu thực tế (phân phối ticket khó/dễ và độ tin cậy của Haiku có thể khác tập giả lập).
   - **Latency (p95/p99):** các ticket bị escalate phải chờ cả Haiku lẫn Sonnet tuần tự.
   - **Shadow/canary rollout** trên traffic thật và **eval gate tự động** trước khi chốt ngưỡng.

## Bài 4 · Prompt caching

1. **Hit rate hoà vốn (Sonnet):** TTL 5 phút là **`20.8%`**, TTL 1 giờ là **`51.3%`**. Nên trả thêm cho TTL 1 giờ khi traffic theo đợt thưa (khoảng cách giữa các request > 5 phút nhưng < 1 giờ, ví dụ batch/agent chạy theo phiên) và hit rate thực tế vượt `51.3%` để bù được write premium `2.0x`.
2. **Vì sao "order ID lên đầu" làm hit rate gần như về 0 mà vẫn phải trả write premium:** Prefix cache khớp theo từng token tính từ đầu prompt. Khi đặt `order_id` (biến đổi theo từng đơn) lên đầu, toàn bộ prefix phía sau (`system`, `policy`, `tools`) đều bị lệch khoá cache → mỗi `order_id` mới đều bị **miss** và phải **ghi cache mới** với giá write premium (`1.25x` hoặc `2.0x`), vừa tốn tiền ghi vừa gần như không đọc lại được.
3. **Tỉ lệ output sau khi cache & đòn bẩy tiếp theo:** Output (`500 × $10 / 1M = $0.00500`) chiếm **`49.8%`** (~50%) tổng cost sau khi cache (`$0.01004/req`). Đòn bẩy tiếp theo là **giảm output tokens** (rút gọn format trả lời, dừng sớm) và **model routing / cascade** (chuyển các câu dễ sang model rẻ hơn).
4. (tuỳ chọn) Chưa thực hiện.

## Bài 5 · Semantic-cache trap

1. **False-hit rate ở ngưỡng `0.85`:** Có `8` cache hit, trong đó `7` hit sai, nên false-hit rate là **`7/8 = 87.5%`** (hiển thị làm tròn thành `88%`). Khách có thể nhận nhầm thông tin của đơn hàng hoặc mã giảm giá khác, dẫn đến quyết định sai và mất niềm tin.
2. **Tăng ngưỡng lên `0.95` không phải lời giải tốt:** Trên tập này, ngưỡng `0.95` cho `0` hit, nên chặn được hit sai nhưng cũng không tận dụng được cache cho paraphrase đúng. Ngưỡng similarity không nhận biết được mã đơn nào đang được hỏi.
3. **Giới hạn của entity guard:** Guard chặn được các near-miss có entity chứa chữ số, nhưng bỏ sót khác biệt không có chữ số, chẳng hạn phủ định “có” và “không” hoặc ngày tháng viết bằng chữ. Vì vậy, entity guard chưa đủ để bảo đảm hai câu có cùng ý nghĩa.
4. (tuỳ chọn) **Embedding thật:** Chưa đo; kết quả hiện tại dùng embedding character trigram offline. Cần chạy lại tập cặp với embedding thật mới kết luận được paraphrase gần hơn làm bẫy near-miss nhẹ đi hay nặng thêm.

## Bài 6 · Log sampling

1. **Mức giảm volume:** Từ `50,000` log còn `8,538`, tức giảm **`5.9×`** (khoảng `82.9%`). Mức này thấp hơn `10–100×` vì policy giữ 100% trace có `WARN`/`ERROR`, chậm hơn 10 giây hoặc cost trên `$1`; các trace ngoại lệ này làm tăng lượng log được giữ.
2. Dùng chung `bucket(trace_id)` để quyết định nhất quán cho mọi log trong một trace. Nhờ vậy, khi trace được lấy mẫu, vẫn còn đầy đủ chuỗi bước và tool calls để debug; tung đồng xu riêng cho từng log có thể làm trace bị khuyết đoạn.
3. Head sampling quyết định trước khi biết kết quả cuối của trace, nên có thể loại bỏ trace trước khi phát hiện trace đó chậm hơn 10 giây hoặc tổng cost vượt `$1`. Tail sampling giữ trace sau khi các thuộc tính đó đã được xác định.
4. Có thể tăng tỷ lệ `INFO`/`DEBUG` cho trace bình thường hoặc lấy mẫu theo feature/tenant cần điều tra, đồng thời đặt ngân sách ingest/index và theo dõi volume. Thay đổi tỷ lệ có thể thực hiện có thời hạn trong một đợt debug rồi trả về mức mặc định.

## Bài 7 · Cut-validation gate

1. **Ứng viên rẻ nhất:** `100% Haiku 5.5`, giảm cost per resolved ticket **94%**, nhưng bị loại vì eval score `0.818` thấp hơn mức tối thiểu và giảm `0.102` so với baseline `0.920`, vượt mức regression cho phép. Rẻ hơn không đạt yêu cầu chất lượng.
2. **Scale-to-zero:** Ứng viên giữ eval `0.920` và giảm cost `17%`, nhưng p95 latency `9,400 ms` và p95 TTFT `8,900 ms` đều vượt SLO. Có thể giữ các instance ấm trong giờ cao điểm, rồi scale-to-zero ngoài giờ khi không cần đáp ứng TTFT nhanh; cũng có thể dùng minimum warm capacity nhỏ để hạn chế cold start.
3. Ứng viên `order ID` lên đầu prompt làm cost **tăng 11%**, nên không tạo ra khoản tiết kiệm để đánh đổi lấy thay đổi/rủi ro triển khai. Gate yêu cầu cost per resolved ticket phải thấp hơn baseline; cost bằng hoặc cao hơn đều không phải một lần cắt cost thành công.
4. Gắn gate vào CI hoặc bước phát hành cấu hình model/router, chạy trên mọi ứng viên trước canary/production. Cho phép override có kiểm soát bởi người chịu trách nhiệm chất lượng và SLO (ví dụ tech lead/on-call owner), kèm lý do, thời hạn và ghi nhận để review; không nên cho phép bỏ qua gate âm thầm.
