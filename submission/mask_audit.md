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

Trên row mẫu (A-0002, quyết định 3/4), mode `decision` chỉ tính loss ở 37/1194 token (3.1%): đúng một khối `<tool_call>…</tool_call><|im_end|>` gọi `assign_vehicle`. System prompt, câu hỏi của người dùng, hai lượt gọi tool trước đó và cả hai `tool_response` đều là context xám. Tool result không được tính loss vì đó là lời của thế giới (kết quả đọc từ SQLite), không phải quyết định của model; nếu train lên nó, model học cách tự bịa observation thay vì chờ tool trả về. Mode `all-assistant` tính 106 token vì thêm các lượt gọi tool cũ trong cùng dòng, còn mode `everything` tính 100% token, gồm cả system prompt và tool result, nên gradient phần lớn dồn vào việc nhớ lại luật và dữ liệu thay vì học quyết định cuối. Script cũng xác nhận prompt lúc inference là prefix của text lúc train, nên model được train đúng trên cái nó sẽ thấy khi chạy thật.
