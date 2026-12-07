# LAB 21 · Báo cáo (1 trang)

Nhóm: Đào Thị Ngọc Ánh (cá nhân, L3B) · Máy: Kaggle GPU T4 (1 GPU) · Adapter: live (tự train trên Kaggle T4)
Đường: LogiX · Model: Qwen/Qwen3-0.6B
Repo: K5-L3B-Track3-Day21-DaoThiNgocAnh-2A202603790-LoRASFT · Thành viên và đóng góp: xem `TEAM.md`
Link adapter / GGUF: [điền link HF hoặc Drive] · Công cụ AI đã dùng: Claude Code (dựng notebook Kaggle, đọc lỗi, soạn khung báo cáo)

## 1 · Mask audit
Chỉ quyết định cuối của assistant (`<tool_call>…</tool_call><|im_end|>`) mang loss: 37/1194 token (3,1%) ở row A-0002. Tool result không mang loss vì đó là dữ liệu database trả về; train lên nó sẽ dạy model tự bịa observation. Mỗi quyết định là một dòng train riêng để prompt lúc inference luôn là prefix của text lúc train (render cả trajectory thì chỉ 1/4 lượt khớp).

## 2 · Train
Config: r=16, α=32, target all-linear, lr 2e-4, 1 epoch, contract A (tool), mask = quyết định cuối, split theo `task_id` · rows: 1040 (130 step, supervised 3,1% token, 10.092.544 tham số train được = 1,67%) · thời gian: 11,1 phút.
Loss giảm từ 0,64 (step 5) xuống ~0,01 chỉ sau 30 step và ~0,005 ở cuối (train_loss trung bình 0,058): model đã học thuộc định dạng tool-call trên dữ liệu train. Nhưng loss chỉ đo khả năng lặp lại token của trajectory train, không cho biết model có chọn đúng tool và đúng tham số trên task dev chưa thấy hay không, nên không dùng loss để kết luận; bước 3 mới trả lời câu đó.

## 3 · Base vs adapted trên cùng dev task / benchmark item IDs (k = 3, 20 task dev đầu)

| | prompt | pass^k | tokens / solved |
|---|---|---|---|
| base (prompt tốt nhất) | few (4 ví dụ) | 0.35 | 10898 |
| adapted | zero | 0.95 | 3025 |
| regression: contract B (SQL), prompt few | base → adapted | 0.15 → 0.25 | 1679 → 1527 |

Kết luận: Trên contract A (tool-call), adapter zero-shot thắng rõ prompt tốt nhất của base (few-shot): pass^3 0.35 → 0.95 (pass^1 0.37 → 0.97), trong khi base zero-shot chỉ đạt 0.15. Adapter còn rẻ hơn: 3025 token / task giải được so với 10898 của base few, vì prompt mỗi call ngắn hơn (1030 so với 1921 token, không cần 4 ví dụ) và ít lượt hỏng hơn. Contract B (SQL, không được train) không bị regression: pass^3 0.15 → 0.25, tỉ lệ đúng định dạng 0.62 → 0.92. Nhưng +0.10 chỉ tương đương 2/20 task nên tôi coi là "không tệ đi" chứ không kết luận adapter làm SQL tốt hơn.

## 4 · Export
| file | MB | pass^k |
|---|---|---|
| trước export (HF) | — | [số] |
| [điền file] | [số] | [số] |

[viết 1–2 câu: export có làm mất gì không? template có nằm trong GGUF không?]

## 5 · Điều chúng tôi chưa chắc
- Chỉ đo trên 20 task dev đầu (`--limit 20`) vì giới hạn thời gian, không phải toàn bộ dev split: một task chênh = 5 điểm phần trăm, nên chênh lệch nhỏ có thể là nhiễu.
- k = 3 lượt mỗi task, một seed train duy nhất, một cấu hình LoRA (không sweep): chưa biết kết quả ổn định đến đâu.
- Export chạy lại trên cùng 20 task đó, llama.cpp trên Kaggle T4; con số có thể khác nếu chạy trên máy/bản build khác.
- [điền: nhận xét riêng của bạn sau khi xem kết quả]
