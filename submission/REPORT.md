# Báo cáo Day 25: SRE cho dịch vụ LLM

Họ tên: _Trần Thanh Long_ · MSSV: _2A202603674_ · Máy đo (CPU, số lõi, OS, Python): _Intel Ultra 9, 24 core, Windows 11, Python3.12.x_

Mọi số liệu dẫn kèm đường dẫn tệp trong `results/`.

## Phần A: SLI, SLO và baseline

**A1.** SLI đã chọn và lý do tách TTFT/TPOT:

Các SLI sử dụng để đo lường chất lượng dịch vụ (trích từ `results/before/baseline.json` và `results/before/baseline.requests.jsonl`, `n = 137` request):

| SLI | Định nghĩa | Giá trị baseline | Mục tiêu SLO |
|---|---|---|---|
| `success_rate` (Availability) | Tỷ lệ request có `status == 200` | `1.0` (`137/137`) | `≥ 0.99` (30 ngày) |
| `ttft_ms.p95` (Latency) | Bách phân vị thứ 95 của Time-To-First-Token | `172 ms` (`p50 = 125`, `p99 = 234`, `max = 297 ms`) | `≤ 800 ms` (dư địa ~4.65×) |
| `good_rate` (Goodput) | Tỷ lệ request vừa `status == 200` vừa `ttft_ms ≤ 800 ms` | `1.0` | — |

- **Lý do tách TTFT và TPOT:** TTFT phản ánh độ nhạy cảm nhận của người dùng, trong khi TPOT (thời gian trên mỗi output token) chi phối tổng thời gian sinh câu trả lời và phụ thuộc tốc độ decode. Nếu gộp chung thành một chỉ số latency sẽ che lấp nguyên nhân lỗi: khi nghẽn hàng đợi (ví dụ kịch bản `fairness`, `ttft_ms.p95` tăng vọt lên `9891 ms`), TTFT bùng nổ còn TPOT vẫn gần như đi ngang.
- **Lý do chọn p95 thay vì mean/max:** `mean` che giấu độ trễ đuôi, còn `max` chỉ là 1 mẫu ngoại lệ (`297 ms` so với `p99 = 234 ms` trên `n = 137`). `p95` (`172 ms`, tương ứng mẫu chậm thứ 7 trong 137 request) phản ánh ổn định trải nghiệm ở phần đuôi.
- **Phân biệt SLI / SLO / SLA:** SLI là đại lượng đo thực tế (`success_rate`, `ttft_ms.p95`, `good_rate`); SLO là ngưỡng mục tiêu nội bộ (`ttft_p95_ms ≤ 800`, `availability ≥ 0.99` trong 30 ngày); SLA là cam kết hợp đồng với khách hàng kèm chế tài (không đặt ra trong bài lab).

**A2.** p95 TTFT tự tính và so với `results/baseline.json`:

- **Dữ liệu và phương pháp:** Lấy `n = 137` mẫu `ttft_ms` có `status == 200` từ `results/baseline.requests.jsonl`, sắp xếp tăng dần và lấy phần tử tại chỉ số `ceil(0.95 × 137) − 1 = 130` (giá trị thứ 131 theo thứ tự tăng dần).
- **Kết quả:** `p95 = 172 ms` (cùng `p50 = 125 ms`, `p99 = 234 ms`), **khớp hoàn toàn** với `ttft_ms.p95 = 172` trong `results/baseline.json`.
- **Nguyên nhân nếu kết quả tự tính bị lệch:** (1) khác quy ước tính percentile (ví dụ dùng nội suy tuyến tính thay vì chỉ số rời rạc `ceil(0.95·n) − 1`); (2) khác điều kiện lọc trạng thái (harness chỉ tính TTFT cho request `status == 200`); hoặc (3) `results/baseline.json` được sinh từ phiên bản `policy.py` khác (kiểm tra qua `meta.policy_sha256`).

**A3.** Error budget 30 ngày (phút, số request lỗi ở 300 req/phút):

Với `availability = 0.99` trên cửa sổ `30 ngày` (`30 × 24 × 60 = 43,200 phút`), tỷ lệ lỗi cho phép là `1 − 0.99 = 0.01` (`1%`):
- **Theo phút:** `43,200 × 0.01 = 432 phút` (~7.2 giờ) gián đoạn tối đa mỗi tháng.
- **Theo số request (giả định lưu lượng đều `300 req/phút`):** Tổng lưu lượng 30 ngày là `43,200 × 300 = 12,960,000 request` → Error budget = `12,960,000 × 0.01 = 129,600 request lỗi`. *(Giả định traffic phẳng 300 req/phút; với đường cong ngày/đêm như ở kịch bản `burn`, tổng request và quỹ lỗi theo số lượng sẽ thay đổi tương ứng).*
- **Ý nghĩa vận hành:** Đây là toàn bộ quỹ lỗi của cả tháng; đối chiếu với `results/alerts.json`, riêng sự cố `fast_burn` đã tiêu tốn `budget_consumed = 0.0466` (~4.66% quỹ tháng) và `chronic` tiêu tốn `0.1913` (~19.13% quỹ tháng).

## Phần B: Resilience dưới chaos

**B1.** Bảng trước/sau theo từng hook:

| Thay đổi | errors: success / p95 / amp | outage: success / p95 / amp | ratelimit: success / p95 / amp |
|---|---|---|---|
| starter (`results/before/chaos.json`) | `0.7681` / `172.0 ms` / `1.0` | `0.0` / `None` / `1.0` | `0.8519` / `172.0 ms` / `1.0` |
| `fallback_model="fallback-small"`, `max_attempts=2`, `is_retryable`, `backoff_delay`, `CircuitBreaker(5, 2.0)` (`results/chaos.json`) | `1.0` / `172.0 ms` / `1.29` | `1.0` / `125.0 ms` / `1.203` | `0.9012` / `1156.0 ms` / `1.395` |

**B2.** Status được retry và lý do:

- **Retry `429, 502, 503, 504`:** đây là các lỗi tạm thời (hết hạn mức tạm thời hoặc lỗi/quá tải/timeout phía provider), việc thử lại sau backoff hoặc chuyển sang `fallback-small` có xác suất thành công cao.
- **Không retry `4xx` khác (`400`, `401`):** đây là lỗi từ phía request/xác thực của client; thử lại sẽ nhận kết quả lỗi y hệt, chỉ lãng phí `provider_calls` và đẩy `amplification` tăng vô ích.

**B3.** Đánh đổi `retry-after` với TTFT ở `ratelimit`:

Trong `vlab/provider.py`, bucket ITPM được tính theo `api_key` dùng chung cho cả `main-large` và `fallback-small`, và header `retry-after` trả về tối thiểu `1 s`. Khi bật retry tôn trọng `retry-after` (`min(5.0, retry_after_s + U(0, 0.05))`), `success_rate` tăng từ `0.8519` lên `0.9012` (trong `results/chaos.json`), nhưng mọi request phải chờ `retry-after ≥ 1 s` đều bị cộng thêm ≥ `1000 ms` vào TTFT, đẩy `ttft_ms.p95` từ `172.0 ms` lên `1156.0 ms` (vượt SLO `800 ms`, `good_rate = 0.8025`). **Lựa chọn:** vẫn tôn trọng `retry-after` (cap `5.0 s`, `max_attempts = 2`) thay vì retry mù quáng vào bucket đang cạn khiến 429 nặng hơn, chấp nhận đánh đổi TTFT ở kịch bản `ratelimit` vì fallback model không thể né giới hạn theo API key.

## Phần C: Công bằng giữa tenant và load shedding

**C1.** Cách chọn `tenant_rate_per_s`, `tenant_burst`:

`main-large` có `6` decode slots với thời gian phục vụ trung bình ~`0.368 s/request` (`0.12 s + 31 × 0.008 s`), cho công suất bền vững ~`16.3 req/s` (~`15 req/s`). Vì `TokenBucket` dùng chung một cấu hình cho mọi tenant: nếu đặt quá thấp, kịch bản `ramp` ở `28 req/s` (3 tenant × `9.33 req/s`) sẽ bị `429` làm sụp goodput. Do đó chọn `tenant_rate_per_s = 10.0`, `tenant_burst = 10` để không bóp nhầm `ramp` (`9.33 ≤ 10.0`), đồng thời kìm `noisy` từ `30 req/s` xuống `10 req/s` trong `fairness` để tổng tải (`10 + 5 = 15 req/s`) vừa khớp công suất provider.

**C2.** 503 sớm so với xếp hàng, số `shop`/`noisy` trước và sau:

- **Trước (`results/before/fairness.json`):** không có giới hạn tenant và shedding, request xếp hàng dồn ứ khiến `shop` chỉ đạt `good_rate = 0.1111` (`p95 = 9906.0 ms`) và `noisy` đạt `good_rate = 0.0623` (`p95 = 9860.0 ms`).
- **Sau (`results/fairness.json`):** `TokenBucket` chặn `196` request của `noisy` (`429`), kết hợp `should_shed` (`max_inflight = 14`) trả `503` sớm cho `3` request (`1` của `shop`, `2` của `noisy`). Nhờ cắt hàng đợi kịp thời, `shop` đạt `good_rate = 0.9722` (`p95 = 484.0 ms`) và `noisy` đạt `good_rate = 0.3508` (`p95 = 485.0 ms`). Trả `503` ngay tốt hơn xếp hàng vì giữ được TTFT dưới SLO `800 ms` cho phần lớn request được phục vụ thay vì để toàn bộ hàng đợi cùng quá hạn.

**C3.** Token bucket khi có nhiều replica và bản production:

`TokenBucket` trong bộ nhớ chỉ đúng với 1 replica gateway; khi có `N` replica, mỗi node đếm riêng sẽ cho phép tenant vượt trần `N` lần. Bản production cần: (1) lưu state tập trung trên **Redis** với **Lua script** nguyên tử để kiểm tra và trừ token không bị race condition; (2) **giới hạn theo token** (ITPM/OTPM) thay vì chỉ đếm số request để tránh request prompt dài chiếm dụng toàn bộ compute.

## Phần D: Capacity, đầu gối, Little's law

**D1.** Đầu gối trước và sau, goodput theo offered:

- **Trước (`results/before/ramp.csv`, `results/before/ramp_meta.json`):** `max_goodput_rps = 17.5` tại `16 req/s` (`p95 = 672.0 ms`, `good_rate = 1.0`), đầu gối ở `first_step_below_slo_rps = 20`; khi tăng tải tiếp, goodput sụp mạnh còn `8.17` (`20 req/s`), `9.0` (`24 req/s`) và `3.0` (`28 req/s`, `p95 = 5078.0 ms`).
- **Sau (`results/ramp.csv`, `results/ramp_meta.json`):** `first_step_below_slo_rps = 16` (`goodput = 17.0`, `p95 = 547.0 ms`), nhưng nhờ `max_inflight = 14` chặn quá tải, goodput đi ngang ổn định quanh đỉnh: `17.0` (`20 req/s`), `17.33` (`24 req/s`) và `17.33` (`28 req/s`, `p95 = 688.0 ms`), đạt `100%` của `max_goodput_rps = 17.33` (vượt ngưỡng `80% = 13.86`).

**D2.** Kiểm Little's law:

Áp dụng `L = λ · W` tại bậc `28 req/s` trong `results/ramp.csv`: thông lượng thực tế `λ = 17.33 req/s` (`goodput_rps`). Với `6` decode slots và thời gian phục vụ trung bình `W_service ≈ 0.368 s`, số slot bận trung bình là `L_active = 17.33 × 0.368 ≈ 6.38 ≈ 6` slots. Khi `should_shed` giới hạn tổng `L ≤ max_inflight = 14`, thời gian chờ + xử lý trung bình bị chặn trên `W ≤ 14 / 17.33 ≈ 0.808 s`, giúp `ttft_p95_ms = 688.0 ms` giữ dưới SLO `800 ms`.

**D3.** Số replica cho 60 req/s và giả định:

Với công suất thực đo ~`17.33 req/s` mỗi instance `main-large`, để phục vụ `60 req/s` cần tối thiểu `ceil(60 / 17.33) = 4` replica provider (tải ~86.5%), hoặc **5 replica** để giữ headroom ~30% dưới đầu gối và chịu lỗi `N+1`; phía gateway cần tối thiểu `2` replica cho HA. **Giả định:** độ dài input/output tương đương bài đo (32 output tokens, `W_service ≈ 0.37 s`), tải chia đều qua load balancer và không có tenant spam vượt bucket.

## Phần E: Cảnh báo, runbook, postmortem

**E1.** Ngưỡng và % budget mỗi rule:

Với SLO `availability = 0.99` trong `30 ngày` (`720 giờ`, error budget `1%`), cấu hình trong `submission/alerts.json` và kết quả `results/alerts.json`:

- **`fast-burn` (`severity: "page"`, `long = 60m`, `short = 5m`, `burn_rate = 14.4`):** tương ứng đốt `14.4 × (1 / 720) = 2.0%` budget tháng trong 1 giờ. Bắt được `fast_burn` (`page_delay_min = 34`, `budget_consumed = 0.0466`).
- **`slow-burn` (`severity: "page"`, `long = 360m`, `short = 30m`, `burn_rate = 6.0`):** tương ứng đốt `6.0 × (6 / 720) = 5.0%` budget tháng trong 6 giờ. Bắt được `slow_burn` (`page_delay_min = 273`, `budget_consumed = 0.024`).
- **`chronic-burn` (`severity: "ticket"`, `long = 4320m`, `short = 360m`, `burn_rate = 1.0`):** tương ứng đốt `1.0 × (72 / 720) = 10.0%` budget tháng trong 3 ngày. Tạo ticket cho `chronic` (`ticket_delay_min = 2200`, `budget_consumed = 0.1913`), không page (`chronic_paged = false`), đồng thời loại hoàn toàn `blip` (`blip_paged = false`) và `noise_pages = 0`.

**E2.** Runbook cảnh báo page nhanh:

1. **Xác nhận phạm vi (2 phút):** Kiểm tra `success_rate`, `ttft_ms.p95`, phân bố mã lỗi (`429` vs `503` vs `504`) theo model và tenant trên dashboard/log gateway.
2. **Giảm tải / Cô lập lỗi (5 phút):**
   - Nếu `503` tập trung vào `main-large`: kiểm tra `CircuitBreaker` đã mở và lưu lượng đã chuyển sang `fallback-small` chưa; nếu chưa, chuyển thủ công `primary_model` sang `fallback-small`.
   - Nếu `429` tăng vọt: kiểm tra `TokenBucket` và tạm hạ `tenant_rate_per_s` hoặc chặn `api_key` gây bão; nếu `ttft_ms.p95` vượt `800 ms` do nghẽn hàng đợi, hạ `max_inflight` để shed tải sớm.
3. **Xác minh phục hồi:** Theo dõi `short_window_min = 5` burn rate giảm dưới `14.4`, `good_rate ≥ 0.90` và `ttft_ms.p95 ≤ 800 ms` trong 15 phút liên tục trước khi đóng alert.
4. **Leo thang:** Nếu sau 15 phút xử lý tỷ lệ lỗi vẫn > `5%`, escalate lên team hạ tầng provider/on-call cấp 2.

**E3.** Postmortem sự cố `fast_burn` (≤ 1 trang):

- **Tóm tắt:** Sự cố `fast_burn` xảy ra từ phút `7800` kéo dài `60 phút` với tỷ lệ lỗi `25%`, tiêu tốn `0.0466` (`4.66%`) error budget của cả tháng (`results/alerts.json`).
- **Timeline:** Phút `7800`: tỷ lệ lỗi vọt lên `0.25` (burn rate `25×`); phút `7834` (`page_delay_min = 34`): rule `fast-burn` kích hoạt page sau khi cửa sổ `60m` và `5m` cùng vượt `14.4`; phút `7860`: sự cố chấm dứt, hệ thống trở về mức nền `0.001`.
- **Nguyên nhân gốc rễ (Blameless):** Tỷ lệ lỗi provider tăng đột biến kéo dài 1 giờ vượt quá khả năng bù đắp của ngưỡng retry/circuit breaker hoặc do suy giảm hạ tầng phía upstream; không phải lỗi thao tác cá nhân.
- **Tác động:** ~`25%` request trong 60 phút gặp lỗi, tiêu hao `4.66%` quỹ lỗi tháng (vẫn nằm trong tổng budget còn lại, nhưng rút ngắn dư địa cho các tuần sau).
- **Hành động khắc phục (Action Items):** (1) Duy trì `CircuitBreaker` + `fallback-small` để cô lập model lỗi; (2) Bổ sung alert sớm hơn ở mức `short = 5m` nếu cần giảm `page_delay_min` xuống dưới 30 phút cho các sự cố >20% lỗi; (3) Rà soát phân bổ error budget hàng tuần.

## Ghi chú dùng AI

Sử dụng AI hỗ trợ phân tích trade-off giữa các hook trong `vlab/gateway.py` và `vlab/provider.py`, giúp với code và luồn hoạt động `submission/policy.py`, và tổng hợp số liệu từ `results/` để thực hiện thay đổi cho policy vs alert. Toàn bộ số liệu và ngưỡng kiểm tra đều được đối chiếu trực tiếp với kết quả chạy thực tế từ `lab.py`.
