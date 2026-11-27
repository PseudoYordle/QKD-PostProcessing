# Hậu xử lý QKD trên Xilinx ZC702

Hậu xử lý phía Bob cho DV-QKD (BB84 decoy): sửa lỗi bằng QC-LDPC blind reconciliation, xác minh bằng tag 64 bit,
gom khối theo độ dài khóa hữu hạn và privacy amplification bằng hash Hankel. Datapath chạy trong PL của Zynq-7020,
điều khiển bằng ARM Cortex-A9 qua bốn AXI DMA.

- Phần cứng: ZC702, `xc7z020clg484-1`, PL **50 MHz** (đã route và chạy trên board).
- Lõi: LDPC n = 3072, ZC = 128, 4 mother code, layered NMS ×0.75, 4 ngữ cảnh khối dùng chung một decoder.
- Dữ liệu thử: Alice, thống kê decoy và seed đều là **mô phỏng**. PASS chức năng không phải là khóa bí mật đã được chứng minh.

## Trạng thái ngắn gọn

35 đầu việc (`reports/zc702_work_items.csv`): **13 đạt** trong phạm vi đã thử, 20 một phần, 2 chưa làm. Tỉ lệ này là
theo số đầu mục, không phải công sức hay mức an toàn. Chi tiết: [tiến độ](reports/TIEN_DO_TOAN_BO_DU_AN.md).

| Nhóm | Đạt | Một phần | Chưa làm |
|---|---:|---:|---:|
| Chức năng trên board (F01–F12) | 12 | 0 | 0 |
| Hoàn thiện hệ thống (P01–P08) | 1 | 7 | 0 |
| Mô hình, thí nghiệm, bài báo (PUB01–PUB08) | 0 | 7 | 1 |
| Hướng phát triển (R01–R07) | 0 | 6 | 1 |

## Kết quả đo trên board (tóm tắt)

| Hạng mục | Kết quả | Phạm vi |
|---|---|---|
| FER decoder | q 1%: 0/10 000; q 2%: 4/10 000; q 3%: 2/10 000 khối bị bỏ; 0 hội tụ sai trong các cụm này | BSC tổng hợp, code cố định, không có tag/PA |
| Che RTT bằng 4 ngữ cảnh | ×1.50 ở RTT 100 µs, ×3.25 ở 1 ms, ×3.40 ở 10 ms; mô hình lập lịch sai số trung bình 0.29% | DDR, chỉ IR, vector lặp lại |
| Đóng góp từng tối ưu | Số lần thử 1.73 → 1.16, IR qua DDR 8.6 → 27.5 Mbit/s (OMS ngẫu nhiên → NMS + GS + ET/PP) | 1 000 cặp, q 3%, r23 |
| Gom khối → PA | 439 khối, 1 213 835 → 104 768 bit; split và ABORT đúng | Nguồn mô phỏng, thời gian ảo |
| Tài nguyên | 38 059 LUT (71.5%), 29 577 FF, 42 BRAM, 0 DSP; WNS +2.645 ns ở 50 MHz | Hệ thống đầy đủ |

Toàn bộ số đo, phạm vi và các số **chưa** phải đo board: [docs/KET_QUA.md](docs/KET_QUA.md).

## Tài liệu

| Muốn biết | Đọc |
|---|---|
| Kiến trúc lõi IR/PA, ngữ cảnh, tích hợp Zynq | [docs/KIEN_TRUC.md](docs/KIEN_TRUC.md) |
| Số đo, phạm vi, điểm cần lưu ý | [docs/KET_QUA.md](docs/KET_QUA.md) |
| Build, nạp board, chạy kiểm thử | [docs/HUONG_DAN.md](docs/HUONG_DAN.md) |
| Kế hoạch hiện hành (nguồn chính) | [Kế hoạch tổng thể](KE_HOACH_TONG_THE_VA_HUONG_PHAT_TRIEN.md), [mô hình toán và thực nghiệm](MO_HINH_TOAN_HOC_VA_KE_HOACH_THUC_NGHIEM.md) |
| Tiến độ 35 đầu việc | [reports/TIEN_DO_TOAN_BO_DU_AN.md](reports/TIEN_DO_TOAN_BO_DU_AN.md), [claim và bằng chứng](reports/zc702_claim_evidence.csv) |
| Chỉ mục báo cáo bằng chứng | [reports/README.md](reports/README.md) |
| Quy tắc khi tiếp tục làm (người hoặc AI) | [GUIDE_BAN_GIAO_AI_TIEP_THEO.md](GUIDE_BAN_GIAO_AI_TIEP_THEO.md) |
| Tài liệu cũ đã được tổng hợp lại | [docs/archive/](docs/archive/README.md) |

## Cấu trúc repo

| Thư mục | Nội dung |
|---|---|
| `rtl/` | Lõi LDPC/IR, PA, AXI, wrapper ZC702 |
| `firmware/` | Driver ARM, dịch vụ UART, xác thực QAS2, gom khối |
| `model/`, `data/` | Mô hình Python bit-exact, bộ sinh dữ liệu, fixture |
| `tb/`, `sim/` | Testbench và script mô phỏng |
| `syn/zc702/` | Build Vivado/Vitis, runner board, verifier |
| `reports/`, `results/` | Báo cáo bằng chứng theo từng lượt chạy, kết quả mô hình |
| `artifacts/` | Tổng hợp riêng IP bằng Vivado |

`build/` (bitstream, XSA, ELF, log gốc) nằm trên máy chạy và không đưa vào git, nên nhiều đường dẫn bằng chứng trong
báo cáo cần bản lưu cục bộ tương ứng.

## Lưu ý

- Clone trên Windows cần bật đường dẫn dài: `git -c core.longpaths=true clone ...`.
- Một số module mới (`ldpc_decoder_long.v`, `pa_ntt_top.v`) và vài báo cáo hướng phát triển mới ở mức khung hoặc mô
  hình. Xem mục "Điểm cần lưu ý" trong [docs/KET_QUA.md](docs/KET_QUA.md) trước khi trích dẫn.
- Lõi RTL dùng chung với bản Tang Mega 138K (Gowin): 7 file lõi giống hệt nhau.
