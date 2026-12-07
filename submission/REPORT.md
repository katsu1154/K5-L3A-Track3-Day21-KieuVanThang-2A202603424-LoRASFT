# LAB 21 · Báo cáo

Nhóm: Kieu Van Thang · MSSV: 2A202603424 · Máy: Google Colab T4 · Adapter: live, do nhóm train  
Đường: LogiX · Model: Qwen/Qwen3-0.6B  
Repo: katsu1154/K5-L3A-Track3-Day21-KieuVanThang-2A202603424-LoRASFT · Thành viên và đóng góp: xem `TEAM.md`  
Link adapter / GGUF: https://drive.google.com/drive/folders/1SxaBioNoUZODDEAvvlGh_7lyYlFPMGKR?usp=sharing
Công cụ AI đã dùng: Copilot.

## 1 · Mask audit

Ở mẫu A-0002, decision 3, loss được tính trên 37/1194 token (3.1%), tương ứng với tool call cuối và token kết thúc. Prompt và tool result là ngữ cảnh, không mang loss; tool result là observation của môi trường chứ không phải nội dung model cần tự tạo. `prompt_alignment_ok` là true, nghĩa là prompt inference của decision này là prefix của text training. Nếu dùng mode `everything`, cả 1194 token đều mang loss; mode `all-assistant` tính 106 token, rộng hơn mode `decision`.

## 2 · Train

Config: LoRA r=16, α=32, target all-linear, lr=2e-4, 1 epoch. Số rows và thời gian train: chưa có trong các file kết quả hiện có; cần lấy từ `adapters/n21-lora/train_meta.json` hoặc output train trên Colab.  
Loss phản ánh mức khớp trên dữ liệu train, không chứng minh model giải đúng task. Vì vậy kết luận dựa trên đánh giá held-out ở bước 3, không chọn adapter chỉ vì loss giảm.

## 3 · Base vs adapted trên cùng dev task IDs (k = 3)

So sánh dùng 20 task tool giống nhau cho base và adapted; mỗi task chạy 3 lượt.

| | prompt | pass^k | tokens / solved |
|---|---|---:|---:|
| base (prompt tốt nhất) | few | 0.35 | 9,880 |
| adapted | zero | 0.85 | 3,177 |
| regression: SQL | base few → adapted few | 0.20 → 0.25 | — |

Trên 20 task tool đã đo, adapted đạt pass^k cao hơn base few-shot (0.85 so với 0.35) và giảm token/task giải được từ 9,880 xuống 3,177. Regression SQL tăng từ 0.20 lên 0.25, không thấy giảm điểm trong phép đo này. Kết quả chỉ phản ánh tập task và các lượt chạy đã đánh giá.

## 4 · Export

| file | MB | pass^k |
|---|---:|---:|
| trước export (HF) | — | 0.85 |
| n21-f16.gguf | 1,198.2 | 0.95 |
| n21-Q8_0.gguf | 639.4 | 0.95 |
| n21-Q4_K_M.gguf | 396.7 | 0.85 |

Trên cùng dev task IDs, F16 và Q8_0 đạt 0.95 trong lần đo này; Q4_K_M đạt 0.85, bằng kết quả HF trước export. Chat template có trong GGUF (`template_in_gguf: true`). Kết quả giữa HF và llama.cpp có thể dao động do backend và sampling.

## 5 · Điều chúng tôi chưa chắc

Đánh giá dùng 20 task tool và 20 task SQL, k=3, temperature=0.7; đây là một mẫu nhỏ và một lần train nên chưa khẳng định kết quả tổng quát cho toàn bộ task. Kết quả export cũng chỉ là round-trip trên dev slice này. Cần bổ sung số rows/thời gian train từ metadata Colab trước khi nộp.
