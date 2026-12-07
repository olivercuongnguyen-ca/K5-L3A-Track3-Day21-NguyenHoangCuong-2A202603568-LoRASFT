# LAB 21 · Báo cáo (1 trang)

Nhóm: cá nhân · Nguyễn Hoàng Cương (2A202603568) · Máy: Colab GPU · Adapter: live (tự train)
Đường: LogiX · Model: Qwen3-0.6B
Repo: K5-L3A-Track3-Day21-NguyenHoangCuong-2A202603568-LoRASFT · Thành viên và đóng góp: xem `TEAM.md`
Link adapter / GGUF: https://drive.google.com/drive/folders/1aLLMB4jbrkI-d5CRDKGVk3xJek1Wu_lm?usp=sharing (adapter + 3 GGUF) · Công cụ AI đã dùng: Claude Code

## 1 · Mask audit
Mode `decision` chỉ tính loss ở khối cuối `<tool_call>…</tool_call><|im_end|>` (37/1194 token, 3.1% trên row mẫu A-0002). System prompt, câu hỏi, các lượt gọi tool cũ và mọi `tool_response` bị loại: tool result là lời của thế giới (kết quả đọc từ SQLite), train lên nó thì model học bịa observation thay vì chờ tool trả về. Prompt lúc inference là prefix của text lúc train.

## 2 · Train
Config: r=16, α=32, all-linear (q/k/v/o/gate/up/down_proj), dropout 0.05, lr 2e-4, 1 epoch · rows: 1040 (3,1% token có loss) · 10.092.544 tham số trainable · thời gian: 12,2 phút.
Loss giảm chỉ cho biết model khớp dần với token của quyết định trong dữ liệu train, không cho biết model làm đúng task. Vì vậy kết luận dựa trên pass^k ở §3, không dựa trên loss.

## 3 · Base vs adapted trên cùng dev task / benchmark item IDs (k = 3)

| | prompt | pass^k | tokens / solved |
|---|---|---|---|
| base (prompt tốt nhất) | few | 0.27 | 13283 |
| adapted | zero | 0.95 | 3435 |
| regression: contract còn lại (sql) | base → adapted | 0.17 → 0.35 | |

Kết luận: adapter thắng prompt mạnh nhất của base (few-shot) trên contract `tool` được train: pass^3 0.27 → 0.95, và dùng ít token hơn mỗi task giải được (3435 so với 13283) vì chạy zero-shot, không cần ví dụ trong prompt. Contract `sql` không được train không bị hỏng, còn tăng nhẹ 0.17 → 0.35 (format 0.68 → 1.00). Chúng tôi không thấy cái giá phải trả nào trong phép đo này.

## 4 · Export
| file | MB | pass^k |
|---|---|---|
| trước export (HF) | — | 0.97 |
| n21-f16.gguf | 1198.2 | 0.97 |
| n21-Q8_0.gguf | 639.4 | 0.97 |
| n21-Q4_K_M.gguf | 396.7 | 0.87 |

f16 và Q8_0 giữ nguyên điểm (pass^k 0.97, pass^1 0.99); Q4_K_M mất 10 điểm pass^k (0.97 → 0.87) và 3 điểm pass^1 (0.99 → 0.96), đổi lại file nhỏ hơn f16 khoảng 3 lần. Chat template có nằm trong GGUF và chạy lại trên cùng task IDs (`--limit 30`), nên các số này so với nhau được (token / task giải được của GGUF f16 và Q8_0 là 3005, Q4_K_M là 3108, so với 3435 trước export), nhưng không so trực tiếp với 0.95 ở §3 (slice dev khác).

## 5 · Điều chưa chắc
Chỉ một seed, k = 3, và slice export nhỏ: 30 task × 3 lượt = 90 episode (`--limit 30`), nên một task đổi kết quả làm pass^k lệch 3,3 điểm. Cú rơi 0.97 → 0.87 của Q4_K_M chỉ là 3 task (29 → 26 trên 30), cần thêm seed mới chắc là do lượng tử hoá. Base và adapted chạy trên Colab, quantize cũng trên Colab, chưa thử máy khác. Regression chỉ đo một contract (SQL) nên không loại trừ hỏng ở chỗ khác.
