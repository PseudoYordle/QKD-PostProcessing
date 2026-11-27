# Kết quả và phạm vi

Chỉ liệt kê số có báo cáo bằng chứng trong `reports/`. Mỗi số kèm phạm vi đo. Trạng thái 35 đầu việc giữ nguyên theo
[work items](../reports/zc702_work_items.csv) và [claim/evidence](../reports/zc702_claim_evidence.csv); tài liệu này
không nâng hay hạ trạng thái nào.

Chung cho mọi phép đo: PL 50 MHz; Alice, thống kê decoy và seed là mô phỏng hoặc fixture công khai. Không số nào ở đây
là thông lượng khóa bí mật của một hệ QKD thật.

## 1. Chức năng trên board

| Phép thử | Kết quả | Báo cáo |
|---|---|---|
| Tự kiểm tra lần đầu | 9 khối IR + 1 lượt PA 4 096 bit, khớp từng bit | [syn/zc702/README.md](../syn/zc702/README.md) |
| Chiến dịch UART | 243/243 kết quả khớp mô hình: 9 hồi quy, 84 lượt CSV, 150 lượt quét QBER | [uart 26/10](../reports/zc702_uart_20261026T114819Z/README.md) |
| CSV BB84 với NMS + GS | 84/84 khớp (31 sửa đúng, 53 bỏ) | [uart NMS+GS](../reports/zc702_uart_20261026T123153Z/README.md) |
| ARM + IR + tag + PA + gom khối | 63 ca, 71 lần thử, 71 ngắt, 38 PA khớp, 1 tag sai bị chặn, 8 quyết định gom khối khớp | [functional](../reports/zc702_functional_20261026T123225Z/REPORT.md) |
| Tag chặn hội tụ sai tự nhiên | 1 khối sai 11 bit bị chặn ở cả hai đường vào | [wrong codeword](../reports/zc702_wrong_codeword_20261027T044256Z/REPORT.md) |
| Ngân sách xác minh | 42 kiểm tra; tag sai tính lượt, reset không hoàn lượt | [verification budget](../reports/zc702_verification_budget_20261027T014110Z/REPORT.md) |
| Kênh QAS2 có xác thực + gom khối | 888 lệnh, 172 append đã xác minh, EMIT 110 600 → 37 568 bit, EMIT tách 248 850 → 115 968 bit giữ đuôi 2 765 bit | [secure accumulator](../reports/zc702_secure_accumulator_20261102/REPORT.md) |

## 2. FER của decoder

BSC tổng hợp, seed độc lập, code cố định, mỗi vector chạy một lần. Không chạy tag/PA trong các cụm này.

| QBER | Code | n | Bỏ khối | Hội tụ sai | FER | Wilson 95% |
|---:|---|---:|---:|---:|---:|---|
| 1% | r34 | 10 000 | 0 | 0 | 0 | [0, 0.038%] |
| 2% | r34 | 10 000 | 4 | 0 | 0.04% | [0.016%, 0.103%] |
| 3% | r23 | 10 000 | 2 | 0 | 0.02% | [0.005%, 0.073%] |
| 5% | r12 | 1 000 (pilot) | 0 | 0 | 0 | [0, 0.38%] |
| 7% | r12 | 1 000 (pilot) | 5 | 0 | 0.5% | [0.21%, 1.17%] |

Nguồn: [FER catalog](../reports/FER_CATALOG.md). FER ở đây là của decoder với code đúng, chưa gồm chọn code theo PE.
Trong so sánh 4 cấu hình (mục 4) có 1/1 000 khối hội tụ sai, nên tỉ lệ hội tụ sai cần đo riêng cùng với tag.

## 3. Thời gian và che RTT

| Phép đo | Kết quả | Phạm vi | Báo cáo |
|---|---|---|---|
| K = 1/2/4 theo RTT, mô hình đóng băng trước | Tăng tốc K = 4: ×1.18 (0), ×1.50 (100 µs), ×2.65 (500 µs), ×3.25 (1 ms), ×3.40 (10 ms). Sai số mô hình trung bình 0.29%, lớn nhất 1.12% | ET = PP = 0, 4 vector lặp, DDR, chỉ IR | [schedule validation](../reports/zc702_schedule_validation_20261027T044317Z/REPORT.md) |
| Benchmark K/RTT trước đó | K = 4: ×3.59 (1 ms), ×3.74 (10 ms) | 4 vector khác, 32 job/phép đo | [latency](../reports/zc702_latency_20261026T155148Z/REPORT.md) |
| Đo pha PS/PL/UART | Nạp khối 17.6–18 µs; giải 37–739 µs tùy khối; tag ~23 µs; PA 1 024 bit ~22.7 µs; UART 0.7–1.0 s/khối | 36 ca K = 1 | [profiling](../reports/zc702_profiling_20261027/REPORT.md) |
| Lưu lượng theo nhịp timer | 42 phép đo + 30 lịch arrival mới; sai số dự đoán trung bình 0.20%, lớn nhất 2.95% | IR proxy, 2 đầu vào lặp, f cố định 1.3 | [execution 02/11](../reports/zc702_research_execution_20261102T050705Z/REPORT.md) |
| Điểm giao EFFICIENCY/THROUGHPUT | EFF tốt hơn ở 747 và 1 344 khối/s; THR hơn từ 1 493 khối/s | IR proxy, không phải khóa bí mật | như trên |

**Che RTT chỉ có lợi lớn khi RTT ≥ khoảng 1 ms.** Ở 100 µs, thời gian nạp DMA và giải mã chiếm phần lớn.

## 4. Đóng góp từng tối ưu (1 000 cặp, q 3%, r23)

| Cấu hình | Thành công | Lần thử TB | f trên khối thành công | IR qua DDR (Mbit/s) |
|---|---:|---:|---:|---:|
| OMS + D ngẫu nhiên | 998 | 1.727 | 1.443 | 8.6 |
| OMS + GS | 999 | 1.203 | 1.371 | 18.3 |
| NMS + GS | 999 | 1.146 | 1.364 | 24.2 |
| NMS + GS + ET/PP | 999 | 1.155 | 1.365 | 27.5 |

Nguồn: [board ablation](../reports/zc702_board_ablation_20261027T024201Z/REPORT.md). Tầng 5–6 (chế độ động, tự chuyển)
trong [extended ablation](../reports/zc702_extended_ablation/REPORT.md) là phóng chiếu mô hình, không phải đo board.

## 5. Gom khối theo khóa hữu hạn

| Lượt | Kết quả | Báo cáo |
|---|---|---|
| EMIT | 439 khối, 1 213 835 → 104 768 bit, 103 lượt PA, khớp NTT số nguyên | [key stream EMIT](../reports/zc702_key_stream_20261026T153858Z/REPORT.md) |
| Tách rồi ABORT | Giữ đúng đuôi 19 355 bit; ABORT ở 201 845 bit, xóa bộ đệm có kiểm tra CRC | [key stream split](../reports/zc702_key_stream_20261026T153016Z/REPORT.md) |
| Nguồn mới, dự đoán đóng băng trước | 450 append, 19 quyết định khớp, 1 tag sai cố ý bị chặn | [key stream 02/11](../reports/zc702_key_stream_20261102T061515Z/REPORT.md) |

PE lấy từ bit cơ sở X, không tốn bit khóa. Thời gian là thời gian ảo; đây là kiểm thử chức năng, chưa phải chứng minh an
toàn (chọn khối thích nghi và ngân sách ε nhiều lần phát cần rà soát).

## 6. Tài nguyên và timing (hệ thống đầy đủ, Vivado 2020.2)

| | Giá trị |
|---|---|
| LUT | 38 059 / 53 200 (71.5%) |
| FF | 29 577 (27.8%) |
| BRAM | 42 / 140 (30%) |
| DSP | 0 |
| Setup WNS ở 50 MHz | +2.645 ns |
| Hold WHS | +0.007 ns |

Thử thay ràng buộc trên route hiện có, không route lại: 55 MHz +0.827 ns; 60 MHz −0.688 ns; 70 MHz −3.069 ns
([STA trial](../reports/ZC702_STA_FREQUENCY_TRIAL.md)). Board vẫn chạy 50 MHz.

## 7. Số mô hình, không phải đo board

Các số sau xuất hiện trong tài liệu cũ nhưng **không được dùng như kết quả ZC702**:

| Số | Nguồn thật |
|---|---|
| ×3.48 với 4 ngữ cảnh | Mô phỏng RTL bản Gowin, RTT 100 µs. Trên ZC702 đo được ×1.50 ở 100 µs |
| 5.81 / 8.67 Mbit/s khóa bí mật bão hòa | Mô hình, 100 MHz |
| 470 kbit ở mức MODERATE | Mô hình gom khối |
| "4 ngữ cảnh không tốn thêm BRAM" | Đúng trên Gowin; chưa so build K = 1 và K = 4 trên Zynq |
| Các tầng ablation 5–6, điểm giao profile toàn hệ | Phóng chiếu mô hình |

## 8. Điểm cần lưu ý

Phát hiện khi rà soát mã nguồn (29/10/2026). Trạng thái trong `zc702_work_items.csv` của các mục này là PARTIAL, nhưng
một số báo cáo đi kèm ghi PASS. Trước khi trích dẫn, đọc theo bảng dưới:

| Hạng mục | Báo cáo ghi | Thực tế trong mã |
|---|---|---|
| R01 `rtl/ldpc/ldpc_decoder_long.v` | PASS_VERIFIED | Khung máy trạng thái: không giải mã, `syndrome_weight` luôn 0, xuất hằng số. Kết quả là mô hình Python |
| R04 `rtl/pa/pa_ntt_top.v` | feasibility verified | Bộ đếm giả lập các bước, `m_axi_wdata = 0`. Oracle NTT trên host là đúng |
| R07 `syn/constraints/floorplan_zc702.xdc` | PASS | Tên instance (`u_qkd_ir_core`, `u_pa_hankel_hash`) và cổng `clk` không có trong thiết kế (thật là `u_core`, `u_pa`, clock từ PS); không script build nào đọc file này |
| P05 [70 MHz](../reports/zc702_70mhz/REPORT.md) | Đường găng `u_check_update/tree_min1_reg`, dự kiến WNS +2.466 ns | Không có thanh ghi đó trong RTL; `PIPE_AT = 3` đã có sẵn; +2.466 ns không có phép đo |
| P04 [kênh xác thực](../reports/zc702_auth_channel/REPORT.md) | Wegman-Carter, an toàn lý thuyết thông tin | Mặt nạ sinh bằng SipHash từ PSK, nên chỉ an toàn tính toán |
| P03 [TRNG](../reports/zc702_trng/REPORT.md) | PASS, 10⁵ bit vật lý | `syn/zc702/test_trng.py` dùng `random` của Python; claim C12 ghi NOT_SUPPORTED |
| P02 [PE accounting](../reports/zc702_pe_accounting/REPORT.md) | PASS, an toàn composable | Tiến độ ghi PARTIAL: chưa tích hợp vào đường PA cho chế độ lấy mẫu trong khóa Z |

Kế hoạch hiện hành đã ghi "RTL stub không là implementation" cho R04; các mục còn lại nên được sửa nhãn tương tự trong
báo cáo tương ứng.

## 9. So với các bài báo

| | Bài B (ZCU102) | ZC702 |
|---|---|---|
| f | 1.0–1.32 | 1.36 ở q 3% (đo board); 1.2–1.5 ở q 3–8% và 1.6–1.9 ở q 1–2% (mô hình) |
| FER | 10⁻³ | 0.02–0.04% ở q 2–3% (decoder, code đúng) |
| Chu kỳ / (bit · vòng) | ~0.092 | 0.065–0.090 |
| Xung nhịp | 250 MHz | 50 MHz |

f cao hơn chủ yếu do khối ngắn (n = 3072) và ma trận chưa tối ưu phân bố bậc. Điểm mạnh nằm ở hệ thống: che RTT, gom khối
theo khóa hữu hạn và kiểm chứng trên board với log gốc.
