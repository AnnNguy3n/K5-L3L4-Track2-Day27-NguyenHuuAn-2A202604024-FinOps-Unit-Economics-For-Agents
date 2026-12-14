# Bài 1. Chi phí cho mỗi ticket agent giải quyết được

Em so sánh hai cấu hình trên 100 ticket mỗi cấu hình. Một lần gọi Haiku rẻ hơn một lần gọi Sonnet 20 lần. Khi tính cả chi phí chuyển ticket cho nhân viên, mỗi ticket agent giải quyết được lại tốn **0.6486 USD với Haiku** và **0.1652 USD với Sonnet**.

## Chi phí của hai cấu hình

Trong kịch bản `build_scenario()`, mỗi lần gọi dùng 3,000 token đầu vào không cache và 400 token đầu ra. Mỗi ticket tốn 0.002 USD cho công cụ. Bài lab giả định mỗi ticket cần nhân viên xử lý thêm sẽ tốn 1.50 USD.

| Chỉ số | A · Sonnet 5.5 | B · Haiku 5.5 |
|---|---:|---:|
| Model | `claude-sonnet-5-5` | `claude-haiku-5-5` |
| Tổng số ticket | 100 | 100 |
| Số lần gọi model mỗi ticket | 3 | 4 |
| Tổng số lần gọi model | 300 | 400 |
| Số ticket agent giải quyết được | 92 | 70 |
| Số ticket chuyển cho nhân viên | 8 | 30 |
| Tỉ lệ agent giải quyết được | 92% | 70% |
| Chi phí mỗi lần gọi (USD) | 0.0100 | 0.0005 |
| Chi phí gọi model (USD) | 3.00 | 0.20 |
| Chi phí công cụ (USD) | 0.20 | 0.20 |
| Chi phí nhân viên xử lý (USD) | 12.00 | 45.00 |
| **Tổng chi phí (USD)** | **15.20** | **45.40** |
| **Chi phí mỗi ticket agent giải quyết được (USD)** | **0.1652** | **0.6486** |

## Cách em tính

Em lấy đơn giá trong [bảng giá của bài lab](common/pricing.py). Với một triệu token, giá đầu vào và đầu ra của Sonnet lần lượt là 2 và 10 USD, còn của Haiku là 0.10 và 0.50 USD.

- Sonnet tốn `(3,000 × 2 + 400 × 10) / 1,000,000 = 0.0100` USD mỗi lần gọi.
- Haiku tốn `(3,000 × 0.10 + 400 × 0.50) / 1,000,000 = 0.0005` USD mỗi lần gọi.

Em cộng tiền gọi model, tiền công cụ và tiền nhân viên xử lý cho cả 100 ticket, kể cả những ticket phải chuyển cho nhân viên. Sau đó em chia tổng chi phí cho số ticket agent tự giải quyết được.

- Cấu hình A tốn `(300 × 0.0100 + 100 × 0.002 + 8 × 1.50) / 92 ≈ 0.1652` USD mỗi ticket.
- Cấu hình B tốn `(400 × 0.0005 + 100 × 0.002 + 30 × 1.50) / 70 ≈ 0.6486` USD mỗi ticket.

So với A, cấu hình B tiết kiệm được 2.80 USD tiền gọi model nhưng phải chuyển thêm 22 ticket cho nhân viên, tốn thêm 33 USD. Riêng tiền nhân viên xử lý đã chiếm 45 USD trong tổng chi phí 45.40 USD của B. Khi chia cho số ticket agent tự giải quyết được, em thấy chi phí của B cao gấp khoảng 3.93 lần A.

## Lệnh tái lập

Em chạy các lệnh sau từ thư mục gốc của repo.

```bash
cd exercises
../.venv/bin/python -B ex01_unit_economics/cost_calculator.py
```

## Kết quả chạy

Dòng đầu là ví dụ RAG riêng, dùng 8,200 token đầu vào và 500 token đầu ra. Hai dòng sau là kết quả của hai cấu hình trong bảng.

```text
Request RAG (Sonnet 5.5, không cache): $0.0214
A · Sonnet: $0.0100/call, $0.1652/resolved ticket
B · Haiku : $0.0005/call, $0.6486/resolved ticket
```
