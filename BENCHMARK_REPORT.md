# Benchmark & Observability Report — Day 14

**Họ tên:** Phạm Nguyễn Khoa
**Ngày chạy:** 2026-11-26
**Môi trường:** Windows 11, Python 3.13 (chạy agent và load test local), Docker Desktop (cho CP8). Agent v1 và v2 chạy ở cổng 8001 và 8002.

> Các số dưới đây lấy từ file trong `reports/` ở `06-lab-complete/benchmark-observability/develop/`.

---

## 1. SLO của agent

| SLI | SLO | Lý do chọn ngưỡng này |
|---|---|---|
| p95 latency `/ask` | < 500 ms | Ở tải thấp, p95 khoảng 200–240 ms. Ngưỡng 500 ms cho phép chậm gấp đôi bình thường, nhưng vẫn đủ để phát hiện khi hệ thống quá tải. |
| Error rate `/ask` | < 2 % | Mock LLM có khoảng 1 % lỗi 503 cố ý. Ngưỡng 2 % vượt mức nền một chút, nên báo khi lỗi tăng bất thường. |
| Accuracy trên golden dataset | ≥ 80 % | Dưới 80 % nghĩa là trả lời sai nhiều, không nên deploy. |

---

## 2. Benchmark hiệu năng (develop, `load_test.py`)

### 2.1 Concurrency vs latency (agent v2)

Mỗi mức chạy 300 request.

| Concurrency | RPS | p50 (ms) | p95 (ms) | p99 (ms) | Error rate | SLO |
|---|---|---|---|---|---|---|
| 1 | 4.25 | 205.8 | 238.9 | 1689.5 | 1.33 % | ✅ PASS |
| 10 | 34.17 | 204.0 | 470.8 | 1724.6 | 1.33 % | ✅ PASS |
| 50 | 94.68 | 222.0 | 537.3 | 1701.2 | 1.00 % | ❌ FAIL (p95) |
| 100 | 57.40 | 584.9 | 3076.0 | 3309.6 | 0.33 % | ❌ FAIL (p95) |

**Nhận xét:** RPS không tăng tuyến tính theo concurrency. Từ 1 lên 10 thì RPS tăng gần 8 lần, vì mỗi request phần lớn là thời gian chờ mock LLM (không tốn CPU), nên nhiều request chạy song song được. Từ 50 lên 100 thì RPS giảm (94.68 → 57.40) và p95 tăng gấp 6 lần, cho thấy hệ thống đã bão hòa: một process uvicorn với mock LLM không xử lý thêm được nữa, request xếp hàng và latency tăng. Lưu ý đây là một lần chạy mỗi mức, nên chênh lệch nhỏ có thể do nhiễu.

### 2.2 Tail latency (agent v2, concurrency 20, 300 request)

| `MOCK_SLOW_RATE` | avg (ms) | p95 (ms) | p99 (ms) | SLO p95 |
|---|---|---|---|---|
| 0 | 218.8 | 452.4 | 477.5 | ✅ PASS |
| 0.03 (mặc định) | 251.3 | 482.8 | 1711.3 | ✅ PASS |
| 0.1 | 335.6 | 1688.7 | 1712.7 | ❌ FAIL |

**Nhận xét:** p95 và p99 nhạy nhất với request chậm. Khi `MOCK_SLOW_RATE` từ 0 lên 0.1, avg chỉ tăng khoảng 117 ms (218.8 → 335.6), nhưng p95 tăng gần 4 lần (452 → 1689 ms) và p99 vọt lên 1.7 s. Lý do: avg bị pha loãng bởi 90 % request bình thường; p95 và p99 nhìn đúng vào phần đuôi, nơi người dùng bị chờ lâu. Vì vậy SLO phải đặt theo percentile, không theo average.

---

## 3. Benchmark chất lượng (develop, `eval/run_eval.py`)

| Chỉ số | Agent v1 | Agent v2 | Agent v2 (sau khi sửa KB) |
|---|---|---|---|
| Accuracy | 4.3 % (1/23) | 91.3 % (21/23) | 100 % (23/23) |
| Avg tokens / câu | 56.0 | 109.1 | 116.0 |
| Tổng cost (USD) | 0.000389 | 0.000762 | 0.000810 |
| Cost / câu đúng (USD) | 0.000389 | 0.0000363 | 0.0000352 (0.000810 / 23) |
| Quality gate | ❌ FAIL | ✅ PASS | ✅ PASS (ngưỡng 100 %, không regression) |

**Những câu v2 trả lời sai ban đầu và cách sửa:**

| ID | Keyword bị thiếu | Đã sửa gì |
|---|---|---|
| security-02 (`JWT khác gì API key trong xác thực?`) | `token`, `hết hạn`, `chữ ký` | Thêm entry vào `KNOWLEDGE_BASE` với từ khóa `jwt`, `api key`. Nội dung nói JWT là token có thời hạn, được ký số; API key là chuỗi cố định không có hạn. |
| scaling-03 (`Kubernetes HPA scale dựa trên những chỉ số nào?`) | `cpu`, `memory`, `custom metrics` | Thêm entry với từ khóa `hpa`, `kubernetes scale`. Nội dung nói HPA scale theo cpu, memory và custom metrics. |

Sau khi sửa, v2 trả lời đúng 23/23 và không có câu nào bị regression. Ghi chú: sửa `KNOWLEDGE_BASE` làm tăng nhẹ token và cost (0.000762 → 0.000810), đây là chi phí của việc có thêm tài liệu trong prompt.

**Nhận xét về trade-off giữa v1 và v2:**
- **Chất lượng**: v2 tăng accuracy từ 4.3 % lên 91.3 %, tức là rất nhiều hơn so với chi phí tăng thêm.
- **Chi phí**: v2 dùng gấp đôi token mỗi câu (56 → 109), tổng cost gấp đôi. Nhưng cost trên mỗi câu đúng lại thấp hơn nhiều (0.000389 → 0.0000363), vì v1 hầu như không trả lời đúng.
- **Latency**: v2 thêm bước retrieval nên p50 hơi cao hơn, nhưng p95 của eval không khác nhiều (v1 1689 ms, v2 1555 ms). Số này không đáng tin vì eval chỉ có 23 câu, như README đã cảnh báo.

---

## 4. Observability stack (production)

Stack chạy bằng `docker compose -p k5-day14-observability up -d --build` trong `production/`. Tải tạo bằng Locust headless (30 user) trong suốt các thí nghiệm.

Ghi chú: `production/Dockerfile` ban đầu không chạy được (`ModuleNotFoundError: No module named 'uvicorn'`), vì user `agent` có HOME là `/app` nên Python tìm thư viện ở `/app/.local`, trong khi thư viện được copy vào `/home/agent/.local`. Đã sửa bằng cách thêm `ENV PYTHONUSERBASE=/home/agent/.local`.

### 4.1 Screenshot

- [x] Dashboard Grafana khi đang có tải: [screenshots/grafana-dashboard.png](screenshots/grafana-dashboard.png) (chụp trong thí nghiệm A: error rate 18.26 %, p95 292 ms)
- [x] Một trace chậm trong Jaeger: [screenshots/jaeger-slow-trace.png](screenshots/jaeger-slow-trace.png) (trace `72e23a06...`, 1.7 s, span `chat mock-llm-small` chiếm gần hết)
- [x] Một trace lỗi trong Jaeger: [screenshots/jaeger-error-trace.png](screenshots/jaeger-error-trace.png) (trace `dcfb66fc...`, `POST /ask` trả 503, các span có dấu lỗi)
- [x] Trang Alerts của Prometheus với alert đang **firing**: [screenshots/prometheus-alert-firing.png](screenshots/prometheus-alert-firing.png) (`AgentHighErrorRate` FIRING)

### 4.2 Thí nghiệm "phá hệ thống"

Ngưỡng trong `alert_rules.yml`: error rate > 5 % trong 1 phút; p95 > 1 s trong 2 phút; `up == 0` trong 30 giây; cost > $2/giờ trong 2 phút.

| # | Thay đổi | Alert nào firing | Thời gian từ lúc đổi → firing | Panel nào phản ánh rõ nhất |
|---|---|---|---|---|
| A | `MOCK_ERROR_RATE=0.2` | `AgentHighErrorRate` | Khoảng 1.5 phút (đổi lúc 17:08:41, pending lúc 17:09:12, firing sau `for: 1m`) | Error rate (18.26 %, màu đỏ), Requests/s theo status (503 tăng) |
| B | `MOCK_SLOW_RATE=0.3` | `AgentHighLatencyP95` | Khoảng 2.5 phút (130 s sau khi bắt đầu tải, cộng khoảng 20 s khởi động lại agent) | Latency p50/p95/p99: p95 và p99 tăng vọt, p50 gần như giữ nguyên |
| C | `LLM_MODEL=mock-llm-large` | `LLMCostBurnRateHigh` | 18 s, **nhưng số này không đo đúng**: alert đã ở trạng thái pending từ trước, do tải của thí nghiệm B | Cost burn rate (USD/giờ): $2.41/giờ, vượt ngưỡng $2; p95 tăng lên 1.9 s vì model large chậm hơn |
| D | `docker pause` 1 instance | `AgentInstanceDown` | 41 s (30 s `for` cộng chu kỳ scrape) | Instances up giảm từ 2 xuống 1 |
| E | `AGENT_VERSION=v1` | Không có alert nào | Không firing | Bảng version: cả 2 instance đều báo `v1` trong `agent_info` |

Ghi chú về độ chính xác:
- Thí nghiệm B có khoảng 2 phút đầu chạy chồng với lượt tải còn lại của A, nên tải lúc đó là 60 user thay vì 30.
- `LLMCostBurnRateHigh` đã firing ngay cả trước thí nghiệm C, trong lúc chạy benchmark scaling 100 user. Nghĩa là với model small, chỉ riêng lượng tải lớn cũng đủ vượt ngưỡng $2/giờ.
- Trong thí nghiệm E, máy tính chuyển sang chế độ ngủ giữa chừng, nên thời gian quan sát dài hơn dự kiến. Trong suốt thời gian đó không có alert nào firing.

**Thí nghiệm E không làm alert nào firing. Bạn sẽ phát hiện loại sự cố này trong production bằng cách nào?**

Metric hạ tầng chỉ đo agent có chạy, chạy nhanh hay có lỗi không. Nó không đo câu trả lời đúng hay sai. Để bắt lỗi chất lượng cần:
1. **Quality gate trong CI**: chạy `run_eval.py` với golden dataset trước mỗi lần deploy. Exit code 1 thì chặn deploy (như ở phần 3: v1 chỉ đạt 4.3 %).
2. **Eval định kỳ trên production**: gửi một bộ câu hỏi chuẩn vào agent đang chạy (synthetic check) và cảnh báo khi accuracy giảm.
3. **Metric chất lượng gián tiếp**: theo dõi retrieval hit ratio, số token mỗi câu, và phản hồi của người dùng (like/dislike). Khi các metric này đổi đột ngột sau một lần deploy, đó là dấu hiệu bản mới có vấn đề.

### 4.3 Debug bằng trace

Trace trong ảnh (`72e23a06...`) nằm trên container đã bị tạo lại trong lúc chạy thí nghiệm, nên log của nó không còn. Mục này dùng một trace chậm khác trên container hiện tại, có đủ cả log:

- `trace_id`: `005b07a449b5dc0c4e8acb36e3bde1ea`
- Tổng thời gian: 1688.9 ms
- Span chiếm nhiều thời gian nhất: gọi LLM `chat mock-llm-small` (1683.9 ms, khoảng 99.7 %)
- Kết luận: request chậm là do LLM upstream (request rơi vào nhóm "slow" của `MOCK_SLOW_RATE`), không phải do code của agent.
- Dòng log tương ứng (grep theo `trace_id`):

```json
{"ts": "2026-11-26T15:20:40.346531+00:00", "level": "INFO", "service": "observable-agent", "instance": "bdd99653bfcb", "event": "llm_call", "trace_id": "005b07a449b5dc0c4e8acb36e3bde1ea", "span_id": "d253bebfc7e97775", "request_id": "86b3b6e1cfe5", "model": "mock-llm-small", "agent_version": "v1", "input_tokens": 38, "output_tokens": 18, "cost_usd": 1.6e-05, "llm_ms": 1683.9}
{"ts": "2026-11-26T15:20:40.347567+00:00", "level": "INFO", "service": "observable-agent", "instance": "bdd99653bfcb", "event": "http_request", "trace_id": "005b07a449b5dc0c4e8acb36e3bde1ea", "span_id": "d253bebfc7e97775", "request_id": "86b3b6e1cfe5", "method": "POST", "route": "/ask", "status": 200, "ms": 1688.9}
```

---

## 5. Benchmark scaling (production, Locust headless, 100 users, 2 phút)

Số liệu từ `production/benchmark-results/scale_1_stats.csv` và `scale_3_stats.csv`, dòng `Aggregated`. Gồm cả `/health` và `/ask`.

| Số instance | RPS (tổng) | p50 (ms) | p95 (ms) | p99 (ms) | Failures |
|---|---|---|---|---|---|
| 1 | 65.98 | 190 | 250 | 1700 | 72 / 7880 (0.91 %) |
| 3 | 65.52 | 190 | 290 | 1700 | 63 / 7835 (0.80 %) |

Riêng `/ask`: scale 1 có RPS 59.78, p95 260 ms; scale 3 có RPS 59.32, p95 310 ms.

**Giải thích kết quả:** Scale từ 1 lên 3 instance không cải thiện gì. RPS gần như giữ nguyên (khoảng 66), p95 thậm chí tăng nhẹ (250 → 290 ms). Nếu nút thắt là CPU của agent, thì 3 instance phải tăng RPS. Vậy nút thắt nằm ở chỗ khác. Hai giả thuyết hợp lý: (1) phía client: một container Locust với 100 user và `wait_time` trong `locustfile.py` giới hạn số request gửi đi, nên RPS bị chặn bởi Locust chứ không phải agent; (2) độ trễ nằm ở mock LLM (p50 khoảng 190 ms, gần bằng `MOCK_LATENCY_MS` cộng độ trễ mô phỏng), không phải ở code của agent. Các số đuôi (p99 ≈ 1700 ms) đến từ `MOCK_SLOW_RATE`, cũng không liên quan đến số instance. Muốn xác nhận giả thuyết nào đúng thì cần xem panel LLM latency và CPU trong Grafana. Ngoài ra, các số này là một lần chạy mỗi cấu hình, nên chênh lệch nhỏ (250 so với 290 ms) có thể là nhiễu.

---

## 6. Kết luận

- 3 điều bạn học được về benchmark & observability:
  1. Đo bằng percentile (p95, p99), không đo bằng average, vì average che giấu tail latency.
  2. Chất lượng và chi phí phải đo cùng nhau: cost trên mỗi câu đúng quan trọng hơn cost trên mỗi câu.
  3. Eval chất lượng bắt được lỗi mà metric hạ tầng không thấy, nên cần cả hai.
- Nếu đưa agent này lên production thật, mình sẽ thêm: metric theo từng model và từng câu hỏi (để biết model nào tốn tiền), alert về cost theo ngày, và eval chạy tự động trong CI mỗi lần đổi prompt.
