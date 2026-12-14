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

1. 
2. 
3. 
4. (tuỳ chọn)

## Bài 5 · Semantic-cache trap

1. 
2. 
3. 
4. (tuỳ chọn)

## Bài 6 · Log sampling

1. 
2. 
3. 
4. 

## Bài 7 · Cut-validation gate

1. 
2. 
3. 
4. 
