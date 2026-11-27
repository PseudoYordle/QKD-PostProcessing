# Chỉ mục báo cáo bằng chứng

Mỗi thư mục là một lượt chạy hoặc một chặng, có báo cáo và proof SHA riêng. Không sửa nội dung bên trong: chúng là bằng
chứng đã niêm phong. Tóm tắt số đo và phạm vi: [docs/KET_QUA.md](../docs/KET_QUA.md).

## Trạng thái hiện hành

| File | Nội dung |
|---|---|
| [RECONCILIATION_CURRENT.json](RECONCILIATION_CURRENT.json) | Con trỏ tới báo cáo và mapping hiện hành |
| [TIEN_DO_TOAN_BO_DU_AN.md](TIEN_DO_TOAN_BO_DU_AN.md) | Tiến độ 35 đầu việc (do `report_project_progress.py` sinh) |
| [zc702_work_items.csv](zc702_work_items.csv) | 35 đầu việc: tiêu chí, trạng thái, việc tiếp theo |
| [zc702_claim_evidence.csv](zc702_claim_evidence.csv) | Từng claim, bằng chứng và giới hạn |
| [FER_CATALOG.md](FER_CATALOG.md) | Mọi cụm FER đã kiểm chứng (do `export_fer_catalog.py` sinh) |
| [EXECUTION_TRACKER.md](EXECUTION_TRACKER.md), [ONGOING_RESEARCH_STAGES.md](ONGOING_RESEARCH_STAGES.md) | Nhật ký thực hiện 26–27/10 (lịch sử) |

## Theo chủ đề

| Chủ đề | Báo cáo chính | Các lượt khác |
|---|---|---|
| Chức năng ARM + IR + tag + PA | [functional 26/10 T123225Z](zc702_functional_20261026T123225Z/REPORT.md) | T121524Z, T122202Z, T122603Z |
| UART, CSV BB84, quét QBER | [uart T114819Z](zc702_uart_20261026T114819Z/README.md), [NMS+GS T123153Z](zc702_uart_20261026T123153Z/README.md) | T115803Z, T121014Z |
| FER decoder | [FER_CATALOG.md](FER_CATALOG.md) | `zc702_fer_*` (9 cụm) |
| So sánh từng tối ưu | [board ablation T024201Z](zc702_board_ablation_20261027T024201Z/REPORT.md) | T023849Z; [mô hình](model_ablation_20261026T162423Z/REPORT.md); [mở rộng, có phóng chiếu](zc702_extended_ablation/REPORT.md) |
| K/RTT, lập lịch | [schedule validation](zc702_schedule_validation_20261027T044317Z/REPORT.md) | [latency 26/10](zc702_latency_20261026T155148Z/REPORT.md) |
| Đo pha PS/PL/UART | [profiling 27/10](zc702_profiling_20261027/REPORT.md) | `zc702_phase_profile_*`, [hw profiler](zc702_hw_profiler/REPORT.md) |
| Lưu lượng theo nhịp, điểm giao profile | [execution 02/11](zc702_research_execution_20261102T050705Z/REPORT.md) | [paced (mô phỏng)](zc702_paced_benchmark/REPORT.md), [crossover model](zc702_crossover_model/REPORT.md) |
| Gom khối → PA | [EMIT T153858Z](zc702_key_stream_20261026T153858Z/REPORT.md), [split T153016Z](zc702_key_stream_20261026T153016Z/REPORT.md), [nguồn mới 02/11](zc702_key_stream_20261102T061515Z/REPORT.md) | `zc702_key_stream_*`; [mô hình khóa hữu hạn](zc702_finite_key_model/REPORT.md) |
| Tag, ngân sách xác minh | [wrong codeword](zc702_wrong_codeword_20261027T044256Z/REPORT.md), [budget T014110Z](zc702_verification_budget_20261027T014110Z/REPORT.md) | T013759Z, T021157Z; [mô hình](zc702_verification_budget_model/REPORT.md); [VERIFICATION_AND_FER_BUDGET.md](VERIFICATION_AND_FER_BUDGET.md) |
| Xác thực QAS2 | [secure accumulator 02/11](zc702_secure_accumulator_20261102/REPORT.md) | `zc702_secure_app_*`, `zc702_auth_session_*`, `zc702_qas2_*`, `zc702_arm_bootstrap_*`, `zc702_bootstrap_board_*` |
| Timing | [STA trial](ZC702_STA_FREQUENCY_TRIAL.md) | [70 MHz](zc702_70mhz/REPORT.md), [floorplan](zc702_floorplan/REPORT.md) (xem lưu ý) |
| Rà soát, đối soát | [review mô hình 02/11](zc702_math_experiment_review_20261102/REPORT.md) | `zc702_independent_review_*`, `zc702_independent_recheck_*`, `zc702_reconciliation_*`, `zc702_followthrough_*`, [cleanup 30/10](cleanup_20261030/REPORT.md) |
| Kế hoạch bài báo | [publication_plan_20261026](publication_plan_20261026/MANUSCRIPT_OUTLINE.md) | EXPERIMENT_PLAN, CROSSOVER_MODEL_SPEC, RESOURCE_MODEL_DERIVATION, PRIMARY_SOURCE_AUDIT |

## Hướng phát triển (mô hình hoặc khung, chưa phải kết quả phần cứng)

| Mục | Báo cáo | Thực tế |
|---|---|---|
| R01 code dài | [zc702_long_ldpc](zc702_long_ldpc/REPORT.md) | RTL là khung; kết quả là mô hình Python |
| R02 rate 0.95 / 0.40 | [zc702_rate_095](zc702_rate_095/REPORT.md), [RATE_095_FEASIBILITY.md](RATE_095_FEASIBILITY.md) | Đánh giá khả thi |
| R04 PA bằng NTT | [zc702_pa_ntt](zc702_pa_ntt/REPORT.md) | RTL là khung; oracle trên host đúng |
| R05 syndrome encoder | [zc702_syndrome_encoder](zc702_syndrome_encoder/REPORT.md) | Theo báo cáo: mô phỏng RTL khớp mô hình; chưa chạy trên board |
| R06 kênh quang | [zc702_optical_channel](zc702_optical_channel/REPORT.md) | Mô hình |
| P02 PE | [zc702_pe_accounting](zc702_pe_accounting/REPORT.md) | Chưa nối vào đường PA |
| P03 TRNG | [zc702_trng](zc702_trng/REPORT.md) | Chưa đo entropy trên chip |
| P04 kênh xác thực | [zc702_auth_channel](zc702_auth_channel/REPORT.md) | Mặt nạ SipHash: an toàn tính toán |
| P07 scheduler theo ngắt | [zc702_event_scheduler](zc702_event_scheduler/REPORT.md) | Kiểm thử C |

Lý do của cột "Thực tế": [docs/KET_QUA.md, mục 8](../docs/KET_QUA.md#8-điểm-cần-lưu-ý).
