# Build, nạp board và chạy kiểm thử

Gộp từ hướng dẫn tổng hợp IP (nay ở [docs/archive](archive/README.md)), [syn/zc702/README.md](../syn/zc702/README.md) và
[firmware/zc702_uart/README.md](../firmware/zc702_uart/README.md). Hai file sau vẫn là tài liệu chi tiết của từng phần.
Mọi lệnh chạy từ thư mục gốc repo, trong PowerShell.

## Công cụ

- Vivado và Vitis 2020.2 (`D:\Xilinx\...`), Python 3 với numpy và pyserial.
- Máy 8 GB RAM: mỗi lần chỉ một tiến trình Vivado, tối đa 2 luồng.
- Board ZC702 qua JTAG và UART (COM3, 115200 baud). `hw_server` ở cổng 3121; nếu cần chạy lại:
  `D:\Xilinx\Vivado\2020.2\bin\hw_server.bat -s tcp::3121`.

## 1. Mô phỏng (không cần board)

```powershell
cd model; python gen_vectors.py; cd ..
vsim -c -do sim/run_sim.do        # 9 khối IR + 1 lượt PA, khớp từng bit với mô hình
vsim -c -do sim/run_sim_ctx.do    # nhiều ngữ cảnh xen kẽ
```

## 2. Tổng hợp riêng IP (kiểm tra tài nguyên, không cần board)

```powershell
cd artifacts\review_zc702_20261026
powershell.exe -NoProfile -ExecutionPolicy Bypass -File .\run_synth_8gb.ps1
powershell.exe -NoProfile -ExecutionPolicy Bypass -File .\run_synth_8gb.ps1 -ReportsOnly
```

Hoàn tất khi mã thoát 0, log có `ZC702_REVIEW_SYNTH_DONE`, có checkpoint và báo cáo mới trong `low_memory/`. Kết quả
đã có: 33 567 LUT, 21 905 FF, 33 BRAM; WNS sau tổng hợp +6.99 ns ở mục tiêu 70 MHz. Đây chưa phải kết quả sau route.

## 3. Build hệ thống (PS7 + IP + 4 DMA)

```powershell
python .\syn\zc702\generate_wrapper.py
python .\firmware\zc702\gen_smoke_vectors.py
powershell.exe -NoProfile -ExecutionPolicy Bypass -File .\syn\zc702\run_system.ps1 -Stage validate
powershell.exe -NoProfile -ExecutionPolicy Bypass -File .\syn\zc702\run_system.ps1 -Stage synth
powershell.exe -NoProfile -ExecutionPolicy Bypass -File .\syn\zc702\run_system.ps1 -Stage implement
& 'D:\Xilinx\Vitis\2020.2\bin\xsct.bat' .\syn\zc702\build_smoke.tcl
python .\syn\zc702\verify_bundle.py
```

- Chạy từng bước một; `validate` chỉ chạy một lần cho mỗi project.
- Cặp dùng được để nạp là `build/zc702/qkd_zc702.bit` và `qkd_zc702.xsa`, chỉ được xuất khi setup và hold đều dương.
- **Không nạp** các file có tên `before_aux_reset_fix` hoặc `INVALID_AUX_RESET`: bản đó giữ PL ở trạng thái reset.
- Firmware UART dùng chung cho mọi bộ dữ liệu: `python .\syn\zc702\build_uart.py` (chỉ cần khi sửa firmware).

## 4. Kiểm thử trên board

Các lệnh dưới đây **reset và nạp lại board**, và ghi kết quả vào thư mục mới theo thời gian.

| Mục đích | Lệnh |
|---|---|
| Tự kiểm tra 9 khối + PA | `python .\syn\zc702\run_board_test.py --port COM3` |
| Bộ CSV và quét QBER qua UART | `python .\syn\zc702\run_uart_campaign.py --port COM3` |
| Chỉ CSV gốc, cả 4 code | `python .\syn\zc702\generate_uart_campaign.py --native-only --out <thư mục mới>`, rồi `run_uart_campaign.py --campaign <thư mục>\campaign.json` |
| Báo cáo một lượt UART | `python .\syn\zc702\report_uart_campaign.py <thư mục run>` |

Kết quả đạt khi có dòng `QKD_ZC702_SELFTEST_PASS` và không có lỗi DMA, timeout hay sai lệch. `hardware_match` nghĩa là
phần cứng khớp mô hình (kể cả bỏ khối đúng dự kiến); `model_outcome=SUCCESS` mới là sửa đúng khóa của Alice.

## 5. Các chiến dịch nghiên cứu

Mỗi runner có verifier đi kèm; dùng `--help` để xem tham số. Không chạy lại vào thư mục đã có kết quả.

| Đo gì | Runner | Verifier / báo cáo |
|---|---|---|
| FER một mức QBER | `run_fer_campaign.py --trials 10000 --qber .03 --code r23 --seed-base <seed mới>` | `export_fer_catalog.py` |
| So sánh 4 cấu hình | `run_board_ablation.py` | `report_board_ablation.py` |
| K/RTT, mô hình lập lịch | `run_schedule_validation.py`, `run_latency_benchmark.py` | `report_schedule_validation.py` |
| Lưu lượng theo nhịp timer | `run_paced_board.py`, `run_paced_research_sequence.py` | `verify_paced_board.py`, `verify_paced_model.py` |
| Gom khối → PA | `run_key_stream.py --scenario emit` | `report_key_stream.py` |
| Gom khối qua kênh QAS2 | `run_secure_accumulator_board.py` | `verify_secure_accumulator_board.py` |
| Đo pha PS/PL/UART | `run_phase_profile.py` | `report_phase_profile.py` |
| Tag trên khối hội tụ sai | `run_wrong_codeword_test.py` | `report_wrong_codeword_test.py` |

Cập nhật bảng tiến độ từ bằng chứng: `python .\syn\zc702\refresh_research_status.py`.

## 6. Quy tắc khi dùng board

Tóm tắt từ [GUIDE_BAN_GIAO_AI_TIEP_THEO.md](../GUIDE_BAN_GIAO_AI_TIEP_THEO.md):

1. Chỉ một tiến trình giữ COM3. Đọc `RUNNING_JOBS.json` và kiểm tra PID trước khi dùng board.
2. Lượt thử firmware riêng phải nạp lại baseline sau khi xong, kiểm tra 27 hash baseline, nhận `QKD_UART_READY`, rồi đóng COM3.
3. Mỗi lượt dùng thư mục build và thư mục kết quả mới; không ghi đè checkpoint đã niêm phong.
4. Giữ cả lượt thất bại và bằng chứng phục hồi.
5. Không sửa PL hoặc baseline để làm test xanh; không nâng trạng thái khi thiếu bằng chứng.
6. Số mẫu FER phải cố định trước, seed không trùng, không dừng sớm khi khoảng tin cậy đẹp.

## 7. Giao thức UART v1 (tóm tắt)

Header 4 từ little-endian: magic `0x51564431`, số thứ tự, số từ payload, CRC32 payload; tối đa 4 096 từ, gửi từng đoạn
128 byte có ACK. CRC32 chỉ phát hiện lỗi truyền, không phải xác thực. Phiên có xác thực dùng QAS2:
[AUTH_SESSION_PROTOCOL.md](../firmware/zc702_uart/AUTH_SESSION_PROTOCOL.md).
