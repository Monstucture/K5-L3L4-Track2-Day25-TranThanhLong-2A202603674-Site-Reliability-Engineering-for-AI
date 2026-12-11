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
| starter (`results/before/chaos.json`) | _(điền)_ | _(điền)_ | _(điền)_ |
| _(điền)_ | _(điền)_ | _(điền)_ | _(điền)_ |

**B2.** Status được retry và lý do: _(điền)_

**B3.** Đánh đổi `retry-after` với TTFT ở `ratelimit`: _(điền)_

## Phần C: Công bằng giữa tenant và load shedding

**C1.** Cách chọn `tenant_rate_per_s`, `tenant_burst`: _(điền)_

**C2.** 503 sớm so với xếp hàng, số `shop`/`noisy` trước và sau: _(điền)_

**C3.** Token bucket khi có nhiều replica và bản production: _(điền)_

## Phần D: Capacity, đầu gối, Little's law

**D1.** Đầu gối trước và sau, goodput theo offered: _(điền)_

**D2.** Kiểm Little's law: _(điền)_

**D3.** Số replica cho 60 req/s và giả định: _(điền)_

## Phần E: Cảnh báo, runbook, postmortem

**E1.** Ngưỡng và % budget mỗi rule: _(điền)_

**E2.** Runbook cảnh báo page nhanh: _(điền)_

**E3.** Postmortem sự cố `fast_burn` (≤ 1 trang): _(điền)_

## Ghi chú dùng AI

_(điền)_
