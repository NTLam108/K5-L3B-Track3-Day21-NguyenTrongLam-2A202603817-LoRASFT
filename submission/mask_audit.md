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

Ở mode `decision`, loss chỉ rơi vào đúng quyết định thứ 3 của task A-0002: một lệnh `assign_vehicle` cùng token `<|im_end|>`, tức 37 / 1194 token (3.1%). Toàn bộ phần còn lại là context, gồm system prompt kèm 5 luật và schema tool, câu của người dùng, hai lượt gọi tool trước đó và các `<tool_response>`. Tool result bị loại khỏi loss vì đó là dữ liệu do thế giới (database) trả về, không phải thứ model phải viết ra. Nếu train lên nó, model sẽ học cách tự bịa kết quả tool thay vì gọi tool và chờ kết quả thật. Ở mode `everything`, cả 1194 token đều mang loss (gấp khoảng 32 lần), và phần lớn gradient đổ vào việc chép lại system prompt và tool result, chứ không vào quyết định cần học. Ngoài ra, khi render cả trajectory một lần thì chỉ 1/4 lượt assistant có prompt inference là prefix của text train (template Qwen3 chỉ thêm khối `<think></think>` rỗng vào lượt cuối). Vì vậy mỗi quyết định phải được tách thành một dòng riêng, và ở dòng đó prompt inference khớp đúng với text train (prefix check = True).
