# Bài 7. Kiểm tra bốn phương án giảm chi phí

Em dùng cấu hình gọi Sonnet 5.5 cho mọi ticket làm mốc so sánh. Trong bốn phương án, chỉ có **cascade Haiku rồi chuyển sang Sonnet ở ngưỡng 0.6** qua cả năm điều kiện. Chi phí mỗi ticket agent giải quyết được giảm từ 0.00819 xuống 0.00199 USD, tức giảm 75.70%.

## Kết quả từng phương án

| Ứng viên (file) | Eval score | Eval drop | p95 latency (ms) | p95 TTFT (ms) | Cost per resolved (USD) | Thay đổi cost | Kết quả | Mã lỗi (theo thứ tự) | Exit |
|---|---:|---:|---:|---:|---:|---:|---|---|---:|
| `cut_cascade_th06.json` | 0.905 | 0.015 | 3,900 | 700 | $0.00199 | -75.70% | PASS | không có | 0 |
| `cut_haiku_only.json` | 0.818 | 0.102 | 1,900 | 300 | $0.00049 | -94.02% | FAIL | `eval_below_min`, `eval_regression` | 1 |
| `cut_prefix_order_id_first.json` | 0.920 | 0.000 | 3,350 | 560 | $0.00910 | +11.11% | FAIL | `no_savings` | 1 |
| `cut_scale_to_zero.json` | 0.920 | 0.000 | 9,400 | 8,900 | $0.00680 | -16.97% | FAIL | `latency_p95`, `ttft_p95` | 1 |

Em lấy điểm đánh giá và chi phí mỗi ticket từ các [tệp JSON của bài 7](ex07_cut_gate/data/). Cột *Eval drop* là điểm của cấu hình gốc trừ điểm của từng phương án. Em tính mức thay đổi chi phí theo công thức `(chi phí phương án / chi phí gốc − 1) × 100%`. Số âm là mức giảm, số dương là mức tăng. Trong bảng em giữ hai chữ số thập phân, còn chương trình làm tròn đến phần trăm nguyên.

## Vì sao chỉ một phương án qua gate?

Cấu hình gốc có điểm đánh giá 0.920, p95 độ trễ 3,350 ms và p95 thời gian chờ token đầu tiên (TTFT) 560 ms. Theo [các ngưỡng của bài](ex07_cut_gate/data/slo.json), điểm phải đạt ít nhất 0.90 và được giảm tối đa 0.02 so với cấu hình gốc. Độ trễ p95 phải từ 4,000 ms trở xuống, còn TTFT p95 tối đa là 800 ms. Chi phí mỗi ticket phải thấp hơn 0.00819 USD.

Mỗi dãy có 20 mẫu. Em sắp xếp từng dãy theo thứ tự tăng dần rồi lấy mẫu thứ 19 để tính p95 theo cách nearest-rank.

- **Cascade 0.6** đạt 0.905 điểm, giảm 0.015 so với cấu hình gốc. Có một lần độ trễ lên tới 4,300 ms, nhưng mẫu thứ 19 là 3,900 ms nên p95 vẫn trong giới hạn. TTFT p95 cũng đạt yêu cầu ở mức 700 ms.
- **Chỉ dùng Haiku** có chi phí thấp nhất, 0.00049 USD mỗi ticket. Điểm đánh giá chỉ đạt 0.818 và giảm tới 0.102, nên phương án này trượt cả hai điều kiện về chất lượng.
- **Đặt mã đơn hàng ở đầu prompt** giữ nguyên điểm và thời gian phản hồi. Chi phí tăng 11.11% lên 0.00910 USD mỗi ticket nên phương án này trượt điều kiện tiết kiệm.
- **Scale-to-zero** giảm được 16.97% chi phí và giữ nguyên điểm. Hai lần khởi động nguội có độ trễ 9,400 và 9,800 ms, còn thời gian chờ token đầu tiên là 8,900 và 9,300 ms. Hai lần này chiếm vị trí 19 và 20 trong mỗi dãy, khiến cả hai chỉ số p95 đều vượt giới hạn.

Ở bài 3, em tính được mức tiết kiệm 75.64% cho ngưỡng 0.6. Chênh lệch nhỏ với mức 75.70% ở đây là do bài 7 dùng chi phí đã làm tròn trong JSON. Điểm gốc của bài 7 là 0.920, còn tỉ lệ giải quyết của Sonnet trong mô phỏng bài 3 là 98.3%.

## Lệnh tái lập

Em chạy các lệnh sau từ thư mục gốc của repo. Chương trình trả mã 0 khi phương án đạt và mã 1 khi có ít nhất một điều kiện không đạt.

```bash
cd exercises
for f in ex07_cut_gate/data/cut_*.json; do
  ../.venv/bin/python -B ex07_cut_gate/gate.py ex07_cut_gate/data/baseline.json "$f"
  echo "exit=$?"
done
```

## Kết quả chạy từng tệp

### `cut_cascade_th06.json` (exit 0)

```text
Ứng viên: cascade Haiku → Sonnet, ngưỡng 0.6
  eval 0.905 (baseline 0.920) | p95 latency 3900 ms | p95 TTFT 700 ms | cost thay đổi -76%
  => PASS
```

### `cut_haiku_only.json` (exit 1)

```text
Ứng viên: 100% Haiku 5.5
  eval 0.818 (baseline 0.920) | p95 latency 1900 ms | p95 TTFT 300 ms | cost thay đổi -94%
  - FAIL [eval_below_min] eval score dưới ngưỡng tối thiểu
  - FAIL [eval_regression] eval score giảm quá mức cho phép so với baseline
```

### `cut_prefix_order_id_first.json` (exit 1)

```text
Ứng viên: bật prompt cache nhưng đặt order ID lên đầu prompt
  eval 0.920 (baseline 0.920) | p95 latency 3350 ms | p95 TTFT 560 ms | cost thay đổi +11%
  - FAIL [no_savings] cost per resolved ticket không giảm
```

### `cut_scale_to_zero.json` (exit 1)

```text
Ứng viên: self-hosted, scale-to-zero ban đêm
  eval 0.920 (baseline 0.920) | p95 latency 9400 ms | p95 TTFT 8900 ms | cost thay đổi -17%
  - FAIL [latency_p95] p95 latency vượt SLO
  - FAIL [ttft_p95] p95 time-to-first-token vượt SLO
```
