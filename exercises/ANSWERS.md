# Bài làm Ngày 27 · FinOps

Họ tên: Nguyễn Hữu An
Mã sinh viên: 2A202604024

> Trả lời ngắn gọn, dẫn số liệu bạn chạy được. Câu hỏi đầy đủ nằm trong README của từng bài.

## Bài 1 · Unit economics

1. Mỗi lần gọi Haiku (B) tốn 0.0005 USD, rẻ hơn 20 lần so với 0.0100 USD của Sonnet (A). Nhưng mỗi ticket agent tự giải quyết được lại tốn 0.6486 USD với B và 0.1652 USD với A. Như vậy B đắt gấp khoảng 3.93 lần A.

   Khoản lớn nhất của B là tiền nhân viên xử lý 30 ticket, chiếm 45 trong tổng số 45.40 USD (99.12%). So với A, B tiết kiệm 2.80 USD tiền gọi model nhưng phải chuyển thêm 22 ticket cho nhân viên, tốn thêm 33 USD. Số ticket agent tự giải quyết được cũng giảm từ 92 xuống 70.

2. Em gọi `h` là chi phí chuyển một ticket cho nhân viên, tính bằng USD. Trên 100 ticket, tiền gọi model và công cụ của A là `3.00 + 0.20 = 3.20` USD, còn của B là `0.20 + 0.20 = 0.40` USD. Để chi phí mỗi ticket agent giải quyết được bằng nhau, em giải phương trình

   `(3.20 + 8h) / 92 = (0.40 + 30h) / 70`

   Em tính được `h = 187.2 / 2200 = 117/1375 ≈ 0.08509` USD. Tại mức này, cả hai cấu hình đều tốn khoảng 0.04218 USD mỗi ticket agent giải quyết được. Dưới mức này B rẻ hơn, còn trên mức này A rẻ hơn. Với giả định 1.50 USD của bài lab, em chọn A.

3. Nếu chỉ đếm số lần gọi, B xử lý 400 lượt còn A xử lý 300 lượt, dù mỗi cấu hình đều nhận 100 ticket. Một bước xử lý thêm hoặc một lần thử lại cũng làm số lượt gọi tăng. Đơn giá token lại không cho biết agent cần bao nhiêu lần gọi, tốn bao nhiêu tiền công cụ và phải chuyển bao nhiêu ticket cho nhân viên.

   Vì vậy, em cộng chi phí của cả 100 ticket, kể cả những ticket agent chưa giải quyết được, rồi chia cho số ticket agent tự giải quyết được (92 với A và 70 với B).

## Bài 2 · Visibility & attribution

1. Trong 10 request prod, acme đứng đầu với 0.1320 USD (40.8%), tiếp theo là lawfirm với 0.1160 USD (35.8%). Tuy nhiên, khoản 0.0270 USD chưa rõ tenant của `req-012` lớn hơn mức chênh lệch 0.0160 USD giữa hai bên. Nếu khoản này thuộc lawfirm thì lawfirm sẽ đứng đầu với 0.1430 USD. Dữ liệu chỉ có 12 dòng log của một ngày, nên em chưa thể kết luận cho cả tháng.

   Phần chưa rõ tenant chiếm 8.3% chi phí prod, dù `req-012` có đủ ba tag bắt buộc. Khoản thiếu `feature` chiếm 5.6% (`req-008`). Khi tính thêm `req-007` thiếu `user_id`, tỉ lệ chi phí thiếu tag bắt buộc (`untagged_share`) là 5.8%. Cả hai request này vẫn được tính cho startup_x.

2. Em đề xuất gateway lấy `user_id` từ thông tin xác thực của người dùng hoặc tài khoản dịch vụ, lấy `feature` từ route hoặc khóa truy cập và ghi `model` theo model thực sự được gọi. Nếu nhiều tính năng dùng chung một khóa, gateway kiểm tra `x-feature` theo danh sách được phép. Em cũng sẽ gắn `team_id` với khóa để truy được tenant khi thiếu tag này.

   Ban đầu, gateway chỉ cảnh báo để các nhóm bổ sung thông tin cho những khóa đang dùng. Sau khi kiểm tra xong, gateway mới từ chối request prod vẫn thiếu một trong ba tag bắt buộc. Điền `unknown` có thể đưa chỉ số về 0 nhưng vẫn không xác định được chi phí thuộc về ai.

3. Em chọn showback trước để từng tenant kiểm tra phần chi phí của mình. Nếu tính tiền ngay, riêng khoản 8.3% chưa rõ tenant đã có thể làm sai hóa đơn. Rủi ro là các nhóm chỉ xem báo cáo rồi bỏ qua vì chưa phải trả tiền. Em sẽ giao người phụ trách đối soát phần chưa phân bổ và chỉ chuyển sang chargeback khi dữ liệu đã khớp với hóa đơn nhà cung cấp qua vài kỳ.

## Bài 3 · Routing & cascade theo Pareto

1. Trong 5 ngưỡng đạt yêu cầu giải quyết ít nhất 90% số ticket, ngưỡng 0.6 có chi phí thấp nhất. Haiku chuyển 17.4% số ticket lên Sonnet và hệ thống giải quyết được 905/1,000 ticket (90.5%). Ngưỡng 0.5 rẻ hơn nhưng chỉ đạt 87.4%.

   Em lấy 1.8048437 USD tiền model của cả 1,000 ticket chia cho 905, được khoảng 0.0019943 USD mỗi ticket giải quyết được. So với gọi thẳng Sonnet (98.3%, khoảng 0.0081862 USD mỗi ticket), em tiết kiệm được 75.64%. Trong tổng chi phí vẫn có 0.09177 USD tiền gọi model cho 95 ticket trả lời sai. Với `human_cost_usd = 0`, em chỉ bỏ qua tiền nhân viên xử lý thêm.

   ![Chi phí và tỉ lệ giải quyết ticket theo ngưỡng cascade](pareto.png)

2. Khi em chạy lại trên cùng 1,000 ticket (seed 42) với `human_cost_usd = 1.5`, ngưỡng tốt nhất trong nhóm cascade chuyển từ 0.6 lên 1.0. Ở ngưỡng 0.6, riêng 95 ticket chưa giải quyết được đã tốn 142.50 USD tiền nhân viên, trong khi tiền model chỉ khoảng 1.80 USD. Chi phí mỗi ticket giải quyết được tăng lên 0.15945 USD.

   Ở ngưỡng 1.0, Haiku chuyển tất cả ticket lên Sonnet nhưng chỉ 17 ticket cuối cùng cần nhân viên xử lý. Chi phí còn 0.034536 USD mỗi ticket giải quyết được, vẫn cao hơn khoảng 1.20% so với 0.034127 USD khi gọi thẳng Sonnet. Nếu được chọn cả hai cách, em sẽ gọi thẳng Sonnet.

3. Khi chưa tính tiền nhân viên, chỉ ngưỡng 1.0 đắt hơn gọi thẳng Sonnet, cao hơn 5%. Điểm tự tin cao nhất của Haiku là 0.99 nên mọi ticket đều phải trả tiền gọi cả hai model. Kết quả vẫn do Sonnet quyết định, còn tiền gọi Haiku bằng 5% tiền gọi Sonnet trên cùng tập ticket.

   Khi tính thêm 1.50 USD cho mỗi ticket cần nhân viên xử lý, cả 11 ngưỡng đều đắt hơn gọi thẳng Sonnet. Ở các ngưỡng dưới 1.0, số ticket cần nhân viên xử lý tăng, đồng thời số ticket agent tự giải quyết được lại giảm.

4. Em sẽ kiểm tra trên các ticket thật đã có nhãn, chia theo tenant và loại yêu cầu. Tỉ lệ 70% dễ và 30% khó trong mô phỏng có thể khác thực tế. Với từng nhóm, em sẽ đối chiếu điểm tự tin của Haiku với tỉ lệ trả lời đúng và tính lại chi phí gồm cả công cụ, lần thử lại và phần nhân viên xử lý.

   Em sẽ chạy song song với cấu hình cũ, sau đó thử trên một phần nhỏ lưu lượng. Các ticket phải gọi cả hai model có thể mất thêm thời gian, nên em sẽ đo p95 latency và p95 TTFT, kiểm tra đủ điều kiện ở Bài 7 và chuẩn bị cách chuyển về Sonnet nếu cần.

## Bài 4 · Prompt caching

1. Em gọi `h` là tỉ lệ cache hit. Phần sau prefix và phần trả lời có cùng chi phí ở hai cách, nên em chỉ tính điểm hòa vốn cho prefix. Từ `h × read + (1 − h) × write = 1`, em được `h = (write − 1) / (write − read)`.

   Với Sonnet, hệ số đọc là 0.05. TTL 5 phút có hệ số ghi 1.25 nên cần khoảng 20.83% hit để hòa vốn. TTL 1 giờ có hệ số ghi 2.0 nên cần khoảng 51.28% hit. Cả hai mức đều so với khi không dùng cache.

   Em sẽ xem khoảng cách giữa các lần dùng lại cùng prefix trong log. Nếu nhiều lần dùng lại rơi vào khoảng sau 5 phút đến 1 giờ, số hit tăng thêm có thể bù được phí ghi cao hơn. Ví dụ, nếu TTL 5 phút đạt 50% hit còn TTL 1 giờ đạt 90%, chi phí mỗi request lần lượt là 0.0158 và 0.00932 USD. Khi đó em chọn 1 giờ.

2. Cache so khớp từ token đầu tiên. Nếu đặt mã đơn hàng trước 8,000 token dùng chung, mỗi mã mới sẽ tạo một khóa cache mới dù phần còn lại giống nhau.

   Trong 10 request mẫu, đặt phần cố định trước cho 9 hit và 1 miss (90% hit). Đặt mã đơn hàng trước chỉ cho 2 hit và 8 miss (20% hit) vì chỉ A1 và B2 lặp lại. Nếu hầu hết mã đơn đều khác nhau, tỉ lệ hit có thể gần 0. Mỗi lần miss vẫn phải ghi prefix với giá gấp 1.25 lần giá đầu vào ở TTL 5 phút, nên mức 20% chưa đủ hòa vốn.

3. Với 500 token đầu ra, em trả 0.005 USD mỗi request. Khi tỉ lệ hit đạt 80% và TTL là 5 phút, tổng chi phí giảm từ 0.02140 xuống 0.01004 USD mỗi request. Phần đầu ra lúc này chiếm `0.005 / 0.01004 ≈ 49.8%`, so với 23.4% trước khi dùng cache. Với 100,000 request mỗi ngày trong 30 ngày, chi phí giảm từ 64,200 xuống 30,120 USD.

   Em sẽ thử yêu cầu model trả lời ngắn hơn và đặt `max_tokens` theo từng loại yêu cầu. Trước khi áp dụng, em sẽ kiểm tra bao nhiêu câu trả lời bị cắt giữa chừng và điểm đánh giá có giảm hay không.

4. (tuỳ chọn) Em chạy `llama-server` bản b13264 trên Apple M1 Max (Metal) với Qwen2.5-0.5B-Instruct Q4_K_M, một slot, context 16,384 token, temperature 0 và tối đa 16 token đầu ra. Em thay các đoạn minh họa trong `build_prompt()` bằng nội dung chăm sóc khách hàng dài hơn. Cả hai cách sắp xếp đều dùng cùng nội dung, chỉ khác vị trí mã đơn. Theo tokenizer của model, mỗi prompt dài 7,995 token.

   Với mỗi cấu hình cache, em chạy 3 vòng, mỗi vòng dùng 10 mã đơn theo thứ tự trong bài. Em đổi thứ tự thử hai cách sắp xếp giữa các vòng. Trước mỗi lượt 10 request, em khởi động lại server, chạy hai request làm nóng rồi xóa KV cache của slot.

   Em tính là hit khi số token dùng lại (`cache_n`) phủ hết prefix đến breakpoint của bài, tức 7,933 token nếu đặt phần cố định trước và 7,940 token nếu đặt mã đơn trước. Em đo TTFT từ lúc gửi request đến khi nhận được phần nội dung đầu tiên qua streaming. Mỗi dòng trong bảng gồm 30 request, tính cả hit và miss.

   | Phần đặt trước | Cache | Hit | Tỉ lệ token dùng lại | TTFT p50 | TTFT p95 |
   |---|---|---:|---:|---:|---:|
   | Prefix ổn định | Chỉ KV của slot | 27/30 (90%) | 89.4% | 34.2 ms | 1,492.6 ms |
   | Mã đơn | Chỉ KV của slot | 0/30 (0%) | 0.1% | 1,492.9 ms | 1,502.1 ms |
   | Prefix ổn định | Thêm 8,192 MiB RAM cache | 27/30 (90%) | 89.4% | 34.3 ms | 1,495.5 ms |
   | Mã đơn | Thêm 8,192 MiB RAM cache | 6/30 (20%) | 20.1% | 1,500.7 ms | 1,505.9 ms |

   Khi đặt phần cố định trước, từ request thứ hai của mỗi vòng, server dùng lại 7,938 token và chỉ cần xử lý 57 token. Trong các lần hit này, TTFT cao nhất là 79.53 ms. Tính cả 30 request mỗi dòng, TTFT trung vị khi đặt mã đơn trước cao gấp khoảng 44 lần. Chênh lệch ở p95 lại nhỏ vì request đầu mỗi vòng luôn miss, kể cả khi đặt phần cố định trước.

   Khi đặt mã đơn trước, hai request liên tiếp chỉ chung 7 token đầu. Nếu chỉ dùng KV của một slot, đến lúc A1 và B2 lặp lại thì prompt trước đó đã bị thay thế. Cả 30 request đều miss. Khi bật thêm RAM cache, server dùng lại được 7,994 token cho 6 lần lặp, nên tỉ lệ hit đạt 20% như mô phỏng. Sáu lần hit này mất 25.17 đến 28.72 ms để nhận token đầu tiên. Các lần miss ở cả hai cấu hình đặt mã đơn trước mất khoảng 1.48 đến 1.51 giây. Em chỉ đo trên một model nhỏ chạy trên máy cá nhân nên thời gian này có thể khác khi đổi model hoặc phần cứng.

## Bài 5 · Semantic-cache trap

1. Với embedding trigram của bài lab, ở ngưỡng 0.85 có 8 trong 16 cặp được tính là hit. Chỉ 1 cặp dùng lại được câu trả lời, nên tỉ lệ hit sai là `7/8 = 87.5%`.

   Ví dụ, hai câu hỏi về mã SALE50 và SALE20 có độ tương đồng 0.930. Khách hỏi về SALE20 có thể nhận câu trả lời dành cho SALE50 rồi bị từ chối mã khi thanh toán. Với hai đơn #30015 và #30051 (0.915), dùng nhầm câu trả lời còn có thể làm lộ thông tin đơn hàng của khách khác.

2. Ở ngưỡng 0.95, cả 16 cặp đều trượt, kể cả 8 cặp diễn đạt khác nhau nhưng có cùng đáp án. Chương trình trả về 0% hit sai vì không có hit nào. Khi đó mọi request vẫn phải gọi model.

   Trên tập này, cặp SALE50 và SALE20 có điểm 0.930, cao hơn cả cặp cùng đáp án có điểm cao nhất (0.924). Nếu hạ ngưỡng đủ để giữ cặp đúng đó thì cặp sai cũng lọt qua.

3. `entity_guard` so sánh hai tập từ có chứa chữ số sau khi bỏ dấu `#` ở đầu và chuyển sang chữ hoa. Ở ngưỡng 0.85, từ 8 hit với 7 hit sai, em chỉ còn 1 hit đúng và không còn hit sai.

   Cách này dễ bỏ sót từ phủ định, ngày tháng viết bằng chữ hoặc thay đổi ý định khi mã đơn vẫn giống nhau. Em thử hai câu “Đơn #48213 có hủy được không?” và “Đơn #48213 có đổi được không?” thì cả hai đều cho ra cùng mã nên guard vẫn cho qua. Với câu hỏi về đơn hàng, em sẽ tra dữ liệu của đơn đó và chỉ dùng cache cho câu hỏi chung có đáp án cố định.

4. (tuỳ chọn) Ở ngưỡng 0.85, khi đổi từ trigram sang `gemini-embedding-001`, em thấy số cặp near-miss bị nhận nhầm tăng từ 7/8 lên 8/8. Trong khi đó, số cặp cùng đáp án được nhận đúng cũng tăng từ 1 lên 8. Vì vậy, dù cả 8 cặp near-miss đều bị nhận nhầm, tỉ lệ hit sai trên tổng số hit vẫn giảm từ `7/8 = 87.5%` xuống `8/16 = 50%`.

   Em dùng `score_pairs(load_pairs(), embed_fn=get_embedding)` trên cùng 16 cặp. Mỗi câu chỉ gọi API một lần để lấy vector 3,072 chiều. Điểm tương đồng trung bình của nhóm paraphrase tăng từ 0.747 lên 0.963, còn nhóm near-miss tăng từ 0.898 lên 0.908. Mỗi ô trong bảng ghi số hit đúng và số hit sai, theo thứ tự đó.

   | Ngưỡng | Trigram (đúng/sai) | Gemini (đúng/sai) | Gemini + guard (đúng/sai) |
   |---:|---:|---:|---:|
   | 0.80 | 3/8 | 8/8 | 8/0 |
   | 0.85 | 1/7 | 8/8 | 8/0 |
   | 0.90 | 1/6 | 8/5 | 8/0 |
   | 0.95 | 0/0 | 5/0 | 5/0 |

   Ví dụ, hai yêu cầu hủy đơn `#55501` và `#55510` có điểm trigram 0.826 nên không đạt ngưỡng 0.85. Với Gemini, điểm của cặp này cao hơn cả cặp paraphrase có điểm thấp nhất (0.9296). Khi làm tròn đến 4 chữ số thập phân, điểm hiện là 0.9500. Chương trình so sánh bằng giá trị gốc thấp hơn 0.95 nên cặp này bị nhận nhầm ở ngưỡng 0.85 nhưng trượt ở ngưỡng 0.95.

   Kết quả thay đổi theo ngưỡng. Ở 0.90, Gemini nhận nhầm 5 cặp, ít hơn trigram 1 cặp. Ở 0.95, cả hai đều không có hit sai, nhưng Gemini giữ được 5/8 paraphrase còn trigram không có hit nào. Trên tập này, em chọn dùng thêm `entity_guard` vì ở cả ba ngưỡng 0.80, 0.85 và 0.90, Gemini giữ được cả 8 paraphrase và loại được cả 8 near-miss. Với 16 cặp, em chưa đủ dữ liệu để chọn ngưỡng cho production.

## Bài 6 · Log sampling

1. Sau khi lấy mẫu, em giữ lại 8,538 trong 50,000 log, giảm khoảng `50,000 / 8,538 ≈ 5.86` lần và vẫn giữ đủ 98/98 log ERROR.

   Trong 5,000 trace có 369 trace chứa ERROR hoặc WARN, 176 trace chậm hơn 10 giây và 45 trace tốn trên 1 USD. Một trace có thể thuộc nhiều nhóm. Sau khi loại phần trùng, em phải giữ trọn 567 trace, tức 5,670 log. Riêng phần này đã chiếm 11.34% tổng số log, nên kể cả bỏ hết log của trace bình thường thì cũng chỉ giảm được 8.82 lần, chưa đạt mức 10 đến 100 lần trên slide.

   Em dùng số đếm thực tế vì xác suất trong bộ sinh dữ liệu có thể khác tỉ lệ quan sát được. Ví dụ, nhánh tạo độ trễ cao có xác suất 3%, còn số trace chậm hơn 10 giây là 176/5,000 (3.52%).

2. Các log trong cùng một trace có chung giá trị `bucket(trace_id)`. Với trace bình thường, chương trình so giá trị này với ngưỡng 0.10 cho INFO và 0.01 cho DEBUG. Ví dụ, trace `tr-00010` có bucket khoảng 0.01589 nên giữ cả 6 log INFO và bỏ 4 log DEBUG.

   Trong 4,433 trace bình thường, 45 trace được giữ đủ 10 log, 403 trace chỉ giữ INFO và 3,985 trace bị bỏ hết. Nhờ dùng chung bucket, em có thể lần theo đủ các bước ghi ở mức INFO khi xem một trace được giữ. Nếu lấy mẫu độc lập từng log với xác suất 10%, cơ hội giữ đủ 6 log INFO chỉ là `0.1⁶`.

3. Khi trace bắt đầu, em chưa biết tổng thời gian xử lý và chi phí của các lần gọi model, công cụ. Nếu quyết định ngay lúc đó (head sampling), em có thể bỏ mất những trace về sau mới vượt 10 giây hoặc 1 USD.

   Trong mô phỏng có 198 trace chậm hoặc đắt mà không có ERROR hay WARN. Nếu chọn ngẫu nhiên 10% ngay từ đầu, trung bình em chỉ giữ được khoảng 20 trace trong nhóm này. Đợi đến khi trace kết thúc (tail sampling) cho phép em kiểm tra cả hai điều kiện và giữ đủ 198 trace.

4. Em đề xuất tăng tỉ lệ giữ DEBUG từ 1% lên 5% trong 7 ngày cho tính năng hoặc tenant cần kiểm tra, còn INFO vẫn giữ 10%. Với trace bình thường trong nhóm này, bucket dưới 0.05 thì giữ cả INFO và DEBUG, từ 0.05 đến dưới 0.10 thì chỉ giữ INFO, từ 0.10 trở lên thì bỏ cả hai.

   Các nhóm khác giữ mức 10% INFO và 1% DEBUG. Trace có ERROR, WARN, chậm hơn 10 giây hoặc tốn trên 1 USD vẫn được giữ toàn bộ. Em sẽ đặt hạn mức chi phí mỗi ngày cho phần log tăng thêm và tự động quay về mức cũ khi hết hạn hoặc chạm hạn mức.

   Khi em tính thử cho toàn bộ trace bình thường, số trace giữ đủ 10 log tăng từ 45 lên 238. Tổng số log giữ lại tăng từ 8,538 lên 9,310, tức vẫn giảm 5.37 lần so với ban đầu. Nếu hệ thống có 1 triệu log mỗi ngày, trung bình 4 KB/log, chi phí dự kiến tăng từ 0.359 lên 0.391 USD/ngày. Đây là mức tăng tối đa trên cùng tập mô phỏng. Nếu chỉ áp dụng cho một tính năng, mức tăng có thể thấp hơn, nhưng dữ liệu chưa cho biết từng trace thuộc tính năng nào.

## Bài 7 · Cut-validation gate

1. Chỉ dùng Haiku là phương án rẻ nhất, tốn 0.00049 USD mỗi ticket agent giải quyết được, giảm 94.02% so với mức gốc 0.00819 USD. Tuy nhiên, điểm đánh giá 0.818 thấp hơn mức tối thiểu 0.90 (`eval_below_min`). Điểm cũng giảm 0.102 so với mức gốc 0.920, vượt mức cho phép 0.02 (`eval_regression`). Vì vậy phương án này vẫn bị loại dù p95 latency và p95 TTFT đều đạt.

   Chỉ cascade ở ngưỡng 0.6 qua cả năm điều kiện. Điểm đạt 0.905, giảm 0.015, p95 latency là 3,900 ms và p95 TTFT là 700 ms. Chi phí còn 0.00199 USD mỗi ticket, giảm 75.70%. Mức này hơi khác 75.64% ở Bài 3 vì Bài 7 dùng chi phí đã làm tròn trong tệp JSON.

2. Scale-to-zero giữ nguyên điểm 0.920 và giảm 16.97% chi phí. Tuy nhiên, hai lần khởi động nguội chiếm vị trí 19 và 20 khi sắp xếp 20 mẫu theo thứ tự tăng dần. Mẫu thứ 19 quyết định p95, khiến độ trễ lên 9,400 ms (`latency_p95`) và thời gian chờ token đầu tiên lên 8,900 ms (`ttft_p95`).

   Em sẽ thử giữ một instance sẵn sàng vào ban đêm, tắt các bản sao dư và khởi động thêm trước giờ cao điểm. Trong lúc chờ khởi động, em sẽ chuyển yêu cầu sang API Sonnet. Dữ liệu chưa có đơn giá theo giờ của instance nên em chưa tính được phần tiết kiệm còn lại.

   Em sẽ đo lại cả trong giờ thấp điểm với nhiều hơn 20 mẫu. Phương án mới chỉ đạt khi điểm đánh giá từ 0.90 trở lên, mức giảm điểm không quá 0.02, p95 latency không quá 4,000 ms, p95 TTFT không quá 800 ms và chi phí mỗi ticket giải quyết được dưới 0.00819 USD.

3. Nếu chỉ kiểm tra chất lượng và độ trễ, phương án đặt mã đơn hàng ở đầu prompt sẽ qua gate vì vẫn đạt 0.920 điểm, p95 latency 3,350 ms và p95 TTFT 560 ms. Nhưng chi phí lại tăng từ 0.00819 lên 0.00910 USD mỗi ticket, tức tăng 11.11%. Vì mục tiêu là giảm chi phí, gate trả lỗi `no_savings` cả khi chi phí tăng lẫn khi giữ nguyên.

   Kết quả ở Bài 4 giúp em giải thích rủi ro của cách đặt mã đơn này. Khi mã thay đổi, cache khó dùng lại phần đầu prompt nhưng mỗi lần ghi vẫn phải trả thêm phí. Mức tăng 11.11% ở đây được tính từ dữ liệu riêng của Bài 7.

4. Em sẽ đặt gate trong CI trước khi duyệt thay đổi model, prompt, cấu hình router hoặc hạ tầng. Em dùng cấu hình đang chạy làm mốc, đánh giá hai cấu hình trên cùng phiên bản dữ liệu, đo độ trễ và tính chi phí mỗi ticket giải quyết được. Sau đó CI chạy `gate.py baseline.json candidate.json`. Mã thoát 1 chặn thay đổi và hiển thị lý do. Với mã 0, em sẽ thử trên một phần nhỏ lưu lượng rồi chạy lại gate trước khi áp dụng rộng hơn.

   Em đề xuất chỉ cho phép bỏ qua gate khi có lý do như bản vá bảo mật. Người phụ trách dịch vụ và đại diện FinOps hoặc sản phẩm phải cùng duyệt. Nếu vi phạm điều kiện chất lượng hoặc SLO, cần thêm người phụ trách chất lượng duyệt. Người gửi thay đổi không được tự duyệt ngoại lệ.

   Em sẽ ghi lý do, mã lỗi, người duyệt và thời hạn vào PR và nhật ký kiểm tra. Sau khi triển khai, em tiếp tục theo dõi điểm đánh giá, chi phí, p95 latency và p95 TTFT để quay về cấu hình cũ nếu vi phạm ngưỡng.
