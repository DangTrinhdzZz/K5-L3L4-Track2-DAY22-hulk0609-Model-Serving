# LAB 22 · Báo cáo: engine + quant cho Trợ lý Vận hành

Nhóm: chưa cung cấp · Máy: Windows 11, CPU AMD64, GPU NVIDIA GeForce RTX 3050 Laptop 6 GB · Engine + phiên bản: llama.cpp b13077 CPU
Model: Qwen3-0.6B · Ngày đo: 2026-12-09

## Khuyến nghị

Qwen3-0.6B-Q8_0 là bản duy nhất qua quality gate và là bản được dùng trong sweep. Với cấu hình CPU đo được, `-np 2` có ITL p50 thấp hơn và goodput cực đại nhỉnh hơn `-np 1`, nhưng không quan sát được knee đạt joint SLO trong lưới rate đã đo. Đây là lựa chọn kỹ thuật tốt nhất trong các cấu hình đã thử, chưa phải tuyên bố deployment đạt SLO.

| | Giá trị | Lấy từ |
|---|---|---|
| Bản quant khuyến nghị | Qwen3-0.6B-Q8_0.gguf — QUA gate | `results/quant.json` |
| Số slot (-np) | 2 | `results/sweep.json` |
| Knee dưới SLO (req/s) | Không quan sát được | `results/sweep.json` |
| SLO đã ghi trước khi đo | TTFT p95 ≤ 2 s · ITL ≤ 100 ms | `submission/gate.json`, `results/sweep.json` |

## 1 · KV calculator

Công thức: `2 × num_hidden_layers × num_key_value_heads × head_dim × bytes_per_element`. Với Qwen3-0.6B, KV f16 là 114,688 bytes/token, tương đương 448 MiB ở context 4096. Các cấu hình tính được: 0.6B và 1.7B: 448 MiB; 4B và 8B: 576 MiB; 14B: 640 MiB.

Server khớp hoàn toàn: f16 448.0 MiB, lệch 0.00%; q8_0 238.0 MiB, lệch 0.00%.

## 2 · Thứ tự prompt

Dự đoán trước khi đo: prefix tĩnh ở đầu sẽ tăng cache reuse; timestamp ở đầu sẽ làm giảm prefix dùng lại; `cache-reuse 256` khó phục hồi suffix sau thay đổi ở đầu.

| Biến thể | TTFT trung vị | prompt_n trung vị | cache_n trung vị |
|---|---:|---:|---:|
| A · reuse 0 | 2676 ms | 42.5 | 2990 |
| B · reuse 0 | 17409 ms | 3018.5 | 14 |
| B · reuse 256 | 14500 ms | 3018.5 | 14 |

Kết quả phù hợp dự đoán: Layout A tái sử dụng prefix lớn; Layout B tính lại gần toàn bộ prompt. Reuse 256 không khôi phục được prefix đã mất.

![TTFT theo lượt](../results/prompt_order.svg)

## 3 · Quant ladder và gate

Ngưỡng ghi trước khi đo: mean KLD ≤ 0.05, same-top ≥ 90%, suy giảm điểm tiếng Việt ≤ 5 điểm phần trăm.

| Bản quant | Kích thước | tg128 tok/s ± SD | pp512 tok/s | Mean KLD | Same-top | Tiếng Việt | Gate |
|---|---:|---:|---:|---:|---:|---:|---|
| Qwen3-0.6B-Q4_K_M.gguf | 0.37 GiB | 83.5 ± 0.6 | 383 | 0.0592 | 85.4% | 17/30 | TRƯỢT |
| Qwen3-0.6B-Q8_0.gguf | 0.60 GiB | 60.4 ± 1.2 | 213 | 0.0013 | 97.6% | 22/30 | QUA |

Q4_K_M nhanh hơn nhưng không đạt gate. Q8_0 được chọn vì chất lượng đạt ngưỡng.

![Quant ladder](../results/quant.svg)

## 4 · Knee

Sweep dùng Q8_0, open-loop Poisson, prefix chung, `n_predict=32`, `ignore_eos=true`, seed 22, context 4096 mỗi slot, warm-up đầy đủ mọi slot, rate 0.01/0.02/0.04/0.08 req/s và `-np 1, 2`. Do CPU prefill chậm, lần sweep hoàn tất dùng 1 request/rate; đây là giới hạn mẫu, không tương đương 20 request/rate.

| Slots | Rate cao nhất đo | Goodput cao nhất | TTFT p95 | ITL p50 |
|---:|---:|---:|---:|---:|
| 1 | 0.08 req/s | 0.0668 req/s | 0.111 s | 76.1 ms |
| 2 | 0.08 req/s | 0.0676 req/s | 0.079 s | 70.8 ms |

Không có knee được báo bởi hàm chính thức vì điểm thấp nhất 0.01 req/s có TTFT p95 2.70 s với `-np 1` và 2.31 s với `-np 2`, vượt SLO. Không đủ cơ sở khẳng định joint-SLO knee.

![Knee](../results/sweep.svg)

## Giới hạn

Đo trên CPU llama.cpp b13077, dù máy có RTX 3050; CPU runtime được giữ nhất quán. Sweep bị giới hạn còn 1 request mỗi rate sau khi workload 20 request/rate gây tích lũy hàng đợi kéo dài; vì vậy Task 4 là bằng chứng diagnostic hợp lệ, chưa phải benchmark tải đầy đủ. Kết quả Q8_0 và Q4_K_M dùng 3 lần lặp tốc độ, KLD 8 chunk và 30 task tiếng Việt. Không cung cấp thông tin nhóm hoặc phản ánh cá nhân chưa được xác nhận.
