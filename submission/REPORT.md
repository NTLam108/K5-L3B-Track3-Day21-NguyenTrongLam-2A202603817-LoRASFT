# LAB 21 · Báo cáo (1 trang)

Nhóm: Nguyễn Trọng Lâm (cá nhân) · Máy: Colab T4 (train, so sánh, export); bước 1 chạy thêm trên laptop Windows, chỉ cần tokenizer · Adapter: live do tôi tự train
Đường: LogiX · Model: Qwen/Qwen3-0.6B
Repo: K5-L3B-Track3-Day21-NguyenTrongLam-2A202603817-LoRASFT · Thành viên và đóng góp: xem `TEAM.md`
Link adapter / GGUF: Google Drive https://drive.google.com/drive/folders/12wYVPcyFTbNxal6i18356SUwdQlvmXKT (thư mục `lab21_backup`: adapter `n21-lora`, `gguf/` có Q8_0 và Q4_K_M, `results/`) · Công cụ AI đã dùng: Claude (Claude Code) để đọc repo, sửa lỗi notebook Colab, giải thích output và soạn nháp báo cáo; mọi số liệu lấy từ `results/` và output của các script

## 1 · Mask audit
Ở mode `decision`, loss chỉ rơi vào quyết định cuối của dòng (task A-0002, quyết định 3/4): một `<tool_call>` gọi `assign_vehicle` cùng `<|im_end|>`, tức 37 / 1194 token (3.1%). Toàn bộ dữ liệu train có 3.1% token mang loss (34,400 / 1,118,648). System prompt, câu hỏi của người dùng, các lượt gọi tool trước đó và mọi `<tool_response>` chỉ là context. Tool result bị loại vì đó là dữ liệu do database trả về, không phải thứ model phải viết ra; nếu tính loss lên đó thì model học cách tự bịa kết quả tool. Khi render cả trajectory một lần, chỉ 1/4 lượt assistant có prompt inference là prefix của text train (template Qwen3 chỉ thêm `<think></think>` rỗng vào lượt cuối), nên mỗi quyết định phải được tách thành một dòng riêng.

## 2 · Train
Config: r=16, α=32, target all-linear, lr 2e-4, 1 epoch, batch hiệu dụng 8 (2 × tích luỹ 4), cosine, fp16 trên T4, seed 21 · rows: 1040 (1058 trajectory → 782 PASS → 727 sau khử trùng → 1040 dòng tool, mỗi quyết định một dòng; split theo `task_id`, `assert_no_leak` đã kiểm) · 10,092,544 tham số train được (1.67% của 606M) · 130 step · thời gian: 11.5 phút.
Loss giảm từ 0.6455 (step 5) xuống khoảng 0.01 từ step 30, kết thúc ở 0.0038. Loss gần 0 chỉ cho thấy model chép rất tốt các quyết định trong dữ liệu train, vốn sinh từ mẫu câu và có tính lặp lại cao. Nó không cho biết model có làm đúng task dev chưa từng thấy hay không, và cũng không cho biết model có học lỗi ở chỗ khác, nên tôi không chọn adapter theo loss mà đo ở bước 3.

## 3 · Base vs adapted trên cùng dev task / benchmark item IDs (k = 3)

60 task dev mỗi contract, temperature 0.7, chấm bằng state cuối của database (tool) hoặc chạy SQL (sql).

| | prompt | pass^k | tokens / solved |
|---|---|---|---|
| base (prompt tốt nhất) | few | 0.25 | 14121 |
| adapted | zero | 0.97 | 3424 |
| regression: contract còn lại | base → adapted | 0.13 → 0.22 | |

Base zero chỉ đạt pass^k 0.08 (14425 tok/solved), nên few-shot là baseline mạnh nhất. Chi tiết: `results/summary.md`.

Kết luận: Trên contract tool, train thắng rõ prompt mạnh nhất của base: pass^k 0.25 → 0.97 (58/60 task đúng cả 3 lượt), với tokens/solved giảm khoảng 4 lần (14121 → 3424) vì không còn 4 ví dụ trong prompt và ít lượt hỏng. Base không fail vì sai cú pháp (format 1.00) mà vì sai quy trình: trả lời hoặc từ chối mà không gọi `get_shipment` trước, dừng giữa chừng nên không đổi xe, không gửi tin nhắn hay không mở ticket. Few-shot còn khiến base nói "đã huỷ" khi database không đổi (5 lượt). Adapted chỉ còn 3/180 lượt fail (2 lần không đổi được xe, 1 lần trả lời không có căn cứ). Ở contract SQL (không được train) không thấy regression: pass^k 0.13 → 0.22. Phần tăng chủ yếu đến từ format: số lượt sai khối ```sql``` giảm từ 56 xuống 24. Còn tỉ lệ đúng trong các câu đúng format thì gần như không đổi (pass^1/format ≈ 0.33 → 0.36), và adapter sinh lỗi mới `ambiguous column name: status` (7 lượt). Vì vậy tôi không kết luận adapter làm SQL giỏi hơn. Cái giá phải trả: 11.5 phút train trên T4, thêm bước export và đánh giá lại, và kết quả chỉ chắc chắn trên task cùng phân phối với dữ liệu train.

## 4 · Export
Merge adapter vào base, chuyển sang GGUF rồi chạy lại bằng `llama-server --jinja` trên 30 task dev đầu tiên của contract tool (cùng task IDs, k = 3, zero-shot).

| file | MB | pass^k |
|---|---|---|
| trước export (HF, cùng 30 task) | — | 0.93 |
| n21-f16.gguf | 1198.2 | 0.97 |
| n21-Q8_0.gguf | 639.4 | 0.97 |
| n21-Q4_K_M.gguf | 396.7 | 0.73 |

Export sang f16 và Q8_0 không làm mất gì: pass^k 0.97 so với 0.93 của bản HF. Hai con số này chỉ lệch 1/30 task, nằm trong mức nhiễu của sampling, nên tôi không coi là GGUF tốt hơn. Q8_0 cho đúng cùng kết quả với f16 mà nhỏ bằng khoảng một nửa (639 so với 1198 MB). Q4_K_M thì mất thật: pass^k giảm xuống 0.73 (pass^1 0.87, format vẫn 1.00). Model vẫn gọi tool đúng cú pháp nhưng sai quyết định nhiều hơn, nên nếu deploy tôi chọn Q8_0. Chat template nằm trong GGUF (4168 ký tự, `template_in_gguf: true`). Server dùng template đó với `enable_thinking=false` (`template_kwargs_sent: true`), tức prompt lúc serve giống prompt lúc train.

## 5 · Điều chúng tôi chưa chắc
- **Quy mô nhỏ:** 60 task dev mỗi contract, k = 3, một seed train (21), một lần chạy đánh giá. Mỗi task tương ứng khoảng 0.017 pass^k, nên mức +0.08 ở SQL (+5 task) có thể chỉ là nhiễu. Mức 0.25 → 0.97 ở tool thì lớn hơn nhiễu rất nhiều.
- **Dev cùng phân phối với train:** dev tách theo `task_id`, nhưng dùng chung mẫu câu, 6 loại task và cùng database LogiX. 0.97 không nói được gì về câu hỏi lạ, luật mới hay database khác.
- **Checker là thước đo:** bộ lọc verdict và điểm dev chỉ tốt bằng checker v3. Một lỗi mà checker không bắt được sẽ không hiện ra trong cả dữ liệu train lẫn điểm số.
- **Môi trường chạy:** bước 3 lần đầu bị CUDA OOM ở run `base-tool-few` (batch 16, prompt few-shot dài, model chạy fp32 trên T4). Số trong báo cáo lấy từ lần chạy lại hoàn tất của cùng lệnh. Mask audit nộp kèm được sinh trên laptop; chạy lại trên Colab cho ra cùng số (37/1194, 1/4). Bước 4 chạy ở một phiên Colab khác. Adapter và kết quả bước 3 được chép lại từ bản backup trên Drive, không train lại.
- **Export chỉ đo trên 30 task** (`--limit 30`) và một lần chạy cho mỗi file. Mức 0.73 của Q4_K_M là 22/30 task, nên khoảng cách với Q8_0 có thể lệch vài task nếu chạy lại. Tôi chưa xem chi tiết lý do fail của Q4_K_M.
- **Base few-shot** dùng 4 ví dụ cố định (seed 0). Bộ ví dụ khác, hoặc many-shot (`--many`, chưa chạy), có thể cho baseline mạnh hơn.
