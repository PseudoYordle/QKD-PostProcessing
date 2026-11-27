# Kiến trúc

Tổng hợp từ tài liệu kiến trúc gốc (nay ở [docs/archive](archive/README.md)) và phần tích hợp ZC702 trong
[syn/zc702/README.md](../syn/zc702/README.md). Số đo nằm ở [KET_QUA.md](KET_QUA.md).

## 1. Luồng dữ liệu

```
Khóa thô (Bob) ─► PE ─► chọn code, r0 ─► IR (LDPC blind) ─► tag 64 bit ─► bộ đệm đã xác minh
                                ▲               │ FAIL                              │
                                └── Alice công bố thêm Δ bit ◄┘                       ▼
                                                              quyết định khóa hữu hạn (WAIT / EMIT / split / ABORT)
                                                                                     │ EMIT
                                                                                     ▼
                                                                    PA Hankel nhiều lượt ─► ℓ bit đầu ra
```

| Thành phần | Chạy ở | Nguồn |
|---|---|---|
| PE, chọn chế độ, lập kế hoạch code/r0/Δ | ARM | `firmware/qkd_pp_driver.c`, `model/dyn_ir.py` |
| Giải mã LDPC, công bố bit, đếm lỗi | PL | `rtl/ldpc/`, `rtl/top/qkd_ir_core.v` |
| Tag xác minh, ngân sách xác minh | ARM + PL (Hankel) | `firmware/zc702_uart/`, `rtl/pa/` |
| Gom khối, công thức Lim 2014 | ARM | `firmware/zc702_uart/key_stream.h`, `model/pa_accum.py` |
| PA Hankel | PL | `rtl/pa/pa_hankel_hash.v` |
| Alice (syndrome, bit công bố) | PC, mô phỏng | `syn/zc702/*.py` |

## 2. Lõi sửa lỗi (IR)

- **Code:** QC-LDPC 24 cột × ZC = 128, n = 3072. 4 mother code, rate gốc R₀ = 1 − m_b/24. Dành d = 307 vị trí (10%) làm
  bit đệm: ban đầu bị đục lỗ, công bố dần khi giải thất bại. Rate hiệu dụng `R = 1 − (m − d + r)/(n − d)`.

  | Code | m_b | R₀ | Rate đầu → cuối | Chu kỳ / vòng lặp |
  |---|---:|---:|---|---:|
  | r12 | 12 | 0.500 | 0.556 → 0.444 | 248 |
  | r23 | 8 | 0.667 | 0.741 → 0.630 | 211 |
  | r34 | 6 | 0.750 | 0.833 → 0.722 | 199 |
  | r56 | 4 | 0.833 | 0.926 → 0.815 | 179 |

  Ma trận tự sinh (girth ≥ 8 trừ 4 phần tử của r56), chưa tối ưu phân bố bậc bằng density evolution.
- **Giải mã:** layered normalized min-sum ×0.75 (`min − (min >> 2)`), hoặc offset min-sum. 128 lane, một cạnh mỗi chu kỳ.
  Các layer chồng nhau, khoảng cách giữa layer lấy từ ROM. RAM APP và C2V có thanh ghi đầu ra (đọc trễ 2 chu kỳ).
- **Vị trí đệm D:** grouping & sorting (Zhu et al., JLT 2022): nút khó khôi phục nhất được công bố trước.
- **Dừng sớm và hậu xử lý:** dừng khi số check chưa thỏa không giảm 12 vòng; đảo dấu bit nghi lỗi khi n_usc ≤ 16.
- **Hội tụ nghiêm ngặt:** mọi parity đúng và không bit nào đổi dấu trong vòng lặp cuối.

## 3. Bốn ngữ cảnh trên một decoder

Mỗi lần thử nạp lại APP từ CH RAM, nên chỉ CH RAM và SYN RAM cần một bank cho mỗi khối. APP, C2V, SGN dùng chung. Khi một
khối chờ Alice, decoder giải khối khác. Trạng thái mỗi ngữ cảnh: FREE → HOLD → QUEUE → DEC → OUT hoặc WAIT.

Trên ZC702, Simple DMA không lưu `tuser` (số ngữ cảnh) vào DDR, nên firmware phải tự gắn bộ đệm nhận với ngữ cảnh.
Scheduler mới thu hết đầu ra của lượt đang chạy trước khi nạp hoặc công bố cho lượt kế, để tránh chờ vòng giữa REVEAL và
đầu ra KEY (xem [báo cáo 02/11](../reports/zc702_research_execution_20261102T050705Z/REPORT.md)).

## 4. Hai chế độ điều khiển

| | EFFICIENCY | THROUGHPUT |
|---|---|---|
| Dùng khi hàng đợi | ≤ 1 khối | ≥ 4 khối (giữa hai ngưỡng giữ chế độ cũ) |
| Chọn code | Bảng theo QBER | Rate đích R* = 1 − f*·h(q), f* tự chỉnh |
| r0 (bit công bố sẵn) | 0 | Tính trước, gửi cùng syndrome |
| Δ mỗi lần thất bại | 77 | Theo n_usc (≥ 16) |
| Loại sớm | QBER ước lượng > 11% | như trái |

## 5. Xác minh, gom khối và PA

- **Tag:** hash 64 bit với seed riêng. Ngân sách xác minh theo cận hợp `N · 2⁻⁶⁴ ≤ ε_cor`; với ε_cor = 10⁻¹⁵ tối đa
  18 446 lượt mỗi lần khởi động. Tag sai cũng tính lượt.
- **Độ dài khóa hữu hạn:** công thức decoy của Lim et al. (2014), ε_sec = 10⁻⁹, ε_cor = 10⁻¹⁵:
  `ℓ = s₀ + s₁(1 − h(φ₁ + γ)) − leak_EC − 6 log₂(21/ε_sec) − log₂(2/ε_cor)`, làm tròn xuống bội 64.
- **Gom khối:** sau mỗi khối quyết định WAIT, EMIT (khi gấp đôi khối chỉ tăng < 10%, gần mức tiệm cận, đạt 16 Mbit hoặc
  quá 1 giờ), EMIT tách (kênh xấu đi) hoặc ABORT (tỉ lệ tiệm cận ≤ 0). Chỉ commit sau khi PA thành công.
- **PA:** `y[j] = ⊕ᵢ x[i]·s[i+j]`, 8 bit khóa + 8 bit seed mỗi chu kỳ, 1 024 bit ra mỗi lượt. Khối lớn chạy nhiều lượt.
  Thời gian tỉ lệ n·ℓ, nên khối ≥ 10 Mbit cần PA dạng NTT (R04, chưa có trong PL).
- **PE:** lấy từ bit cơ sở X (không tốn bit khóa). Nếu lấy mẫu trong khóa Z thì phải bỏ các bit đó khỏi khóa (P02).

## 6. Tích hợp Zynq

| Thiết bị | Địa chỉ | Đường dữ liệu |
|---|---|---|
| IP QKD | `0x43C00000` | Thanh ghi gốc, ghi 32 bit |
| dma_ch | `0x40400000` | MM2S → CH; KEY → S2MM |
| dma_syn | `0x40410000` | MM2S → SYN |
| dma_pa | `0x40420000` | MM2S → PA_X; PA_Y → S2MM |
| dma_seed | `0x40430000` | MM2S → PA_SEED |

- 4 DMA ở Simple mode, không scatter-gather; FCLK0 50 MHz; GP0 cho điều khiển, HP0 cho DDR.
- IRQ_F2P bit 0–6: QKD, CH MM2S, CH S2MM, SYN MM2S, PA MM2S, PA S2MM, SEED MM2S.
- PA_X và PA_SEED phải chạy cùng lúc, vì lõi PA chỉ nhận một từ khóa khi có kèm từ seed.
- Gửi đúng số từ đầy đủ; IP không dùng TLAST/TKEEP đầu vào và không hỗ trợ ghi AXI-Lite từng byte.

## 7. Thanh ghi chính

| Địa chỉ | Tên | Nội dung |
|---|---|---|
| 0x00 | ID | `0x49520080` |
| 0x04 | CTRL | [0] RETRY, [1] DISCARD, [9:8] ngữ cảnh |
| 0x08 | CFG | code, \|LLR\| kênh, iter_max, tham số hậu xử lý |
| 0x0C | STATUS | SUCCESS/FAIL (ghi 1 để xóa), bận, chờ, pp_used, n_usc, PA_DONE |
| 0x18 | REVEAL | vị trí, bit của Alice, ngữ cảnh |
| 0x20 | CFG2 | dừng sớm, HOLD, NMS |
| 0x24 | ERRCNT | số lỗi kênh đã sửa ở khối thành công gần nhất |
| 0x28–0x30, 0x80–0xCC | Ngữ cảnh | LOAD_CTX, CTX_SUM, CTX_CFG, CTX_A/B/CYC |
| 0x40, 0x44 | PA | START, số từ đầu vào |

Đầy đủ: phần đầu `rtl/top/qkd_pp_axi.v`.
