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

Ở mode `decision`, loss chỉ rơi vào quyết định thứ 3 của task A-0002: lệnh `assign_vehicle` cho xe XL-89 cùng token `<|im_end|>`, tức 37 / 1194 token (3.1%). Đây đúng là bước model cần học: đọc kết quả `find_vehicles` rồi chọn xe đủ tải. Mọi thứ trước đó chỉ là context: system prompt (5 luật và schema tool), câu của người dùng, hai lượt gọi tool trước đó và các `<tool_response>`.

Tool result bị loại khỏi loss vì đó là dữ liệu database trả về, không phải thứ model viết ra. Nếu train lên phần này, model sẽ học cách tự bịa ra danh sách xe hay trạng thái lô thay vì gọi tool và chờ kết quả thật. Ở mode `everything`, cả 1194 token đều mang loss, gấp khoảng 32 lần. Phần lớn gradient khi đó dồn vào việc học thuộc system prompt và tool result, chứ không dồn vào quyết định. Mode `all-assistant` (106 token) thì tính loss cả hai lượt gọi tool trước, dù hai lượt đó đã có dòng train riêng.

Cuối cùng, khi render cả trajectory một lần, chỉ 1/4 lượt assistant có prompt inference là prefix của text train, vì template Qwen3 chỉ thêm khối `<think></think>` rỗng vào lượt cuối. Vì vậy mỗi quyết định phải được tách thành một dòng riêng. Ở dòng này, prompt inference khớp đúng text train (prefix check = True).
