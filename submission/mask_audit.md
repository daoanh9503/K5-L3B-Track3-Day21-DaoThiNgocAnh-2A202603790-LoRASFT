# Mask audit · A-0002 · decision 3/4

Người dùng: Lo lx-0260 bi tre, doi sang xe khac phu hop giup toi.

## Phần được tính loss (37 / 1194 token)

```text
<tool_call>
{"name": "assign_vehicle", "arguments": {"shipment_id": "LX-0260", "vehicle_id": "XL-89"}}
</tool_call><|im_end|>
```

## Phần bị loại khỏi loss (trích)

```text
"customer_id": "C-002", "origin_hub": "CT1", "dest_city": "Cần Thơ", "status": "in_transit", "cold_chain": 0, "weight_kg": 1800, "promised_date": "2027-03-13", "vehicle_id": "XL-90"}
</tool_response><|im_end|>
<|im_start|>assistant
<tool_call>
{"name": "find_vehicles", "arguments": {"hub": "CT1", "vehicle_type": "truck", "min_capacity_kg": 1800}}
</tool_call><|im_end|>
<|im_start|>user
<tool_response>
[{"vehicle_id": "XL-89", "type": "truck", "capacity_kg": 3000}, {"vehicle_id": "XL-87", "type": "truck", "capacity_kg": 5000}]
</tool_response><|im_end|>
<|im_start|>assistant
<think>

</think>


```

| Kiểm tra | Kết quả |
|---|---|
| Tool result có bị tính loss không | False |
| Prompt lúc inference là prefix của text training | True |
| Số token supervised theo mode | {'decision': 37, 'all-assistant': 106, 'everything': 1194} |
| Render cả trajectory: số lượt có prefix đúng | 1/4 |

## Nhận xét của bạn

1. **Chỉ quyết định của model mới mang loss.** Ở row A-0002 (quyết định thứ 3/4), chỉ 37 trên 1194 token (3,1%) được tính loss. Đó là lệnh `<tool_call>` gọi `assign_vehicle` và token `<|im_end|>`. Mọi phần còn lại, gồm system prompt, câu hỏi của user và các lượt trước, chỉ làm context.
2. **Tool result không mang loss.** Phần `<tool_response>` chứa danh sách xe là dữ liệu database trả về, không phải output của model. Nếu train lên phần này, model sẽ học cách tự bịa kết quả tool thay vì gọi tool thật.
3. **`<|im_end|>` có mang loss.** Nhờ học token này, model biết dừng lại ngay sau lệnh gọi tool để chờ kết quả, thay vì sinh tiếp.
4. **Mode `everything` làm loãng tín hiệu học.** Ở mode này, cả 1194/1194 token đều mang loss, kể cả tool result. Phần lớn gradient vì thế dùng vào việc học thuộc system prompt và observation. Chỉ khoảng 3% đi vào quyết định thật sự cần học.
5. **Mỗi quyết định phải là một dòng train riêng.** Prompt lúc inference cần là prefix của text lúc train. Nhưng chat template của Qwen3 viết lại các lượt cũ. Vì vậy, nếu render cả trajectory thành một text duy nhất, chỉ 1 trong 4 lượt khớp prefix.
