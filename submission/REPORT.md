# LAB 21 · Báo cáo (1 trang)

**Thành viên** Nguyen Van Len · **Lớp** L3B · **Máy** Colab T4 · **Adapter** `live` (tự train)

**Đường** LogiX · **Model** `Qwen/Qwen3-0.6B` · **Đóng góp** xem `TEAM.md`

**Repo** `K5-L3B-Track3-Day21-NguyenVanLen-2A202604007-LoRA-SFT-Lab-Student`

**Link adapter và GGUF** [Thư mục Google Drive](https://drive.google.com/drive/folders/1eA5mi6cIR7a7HPzQ7CtnrmQTLVe34PW-?usp=sharing) (`lab21-adapter.zip` và ba file GGUF ở mục 4).

**Công cụ AI đã dùng** ChatGPT (hướng dẫn chạy lab, chẩn đoán lỗi Colab và hỗ trợ soạn báo cáo từ kết quả đã lưu).

## 1 · Mask audit
Mask `decision` tính loss trên 37/1.194 token của lời gọi tool cuối và token kết thúc trên dòng mẫu. Phản hồi tool được giữ làm ngữ cảnh để mô hình học cách ra quyết định dựa trên dữ liệu môi trường trả về. Prompt inference khớp với phần đầu của dòng training.

## 2 · Train
LoRA với `r=16`, `α=32`, `all-linear`, `lr=2e-4`, 1 epoch, FP16 trên T4. Sau khi lọc trajectory theo verdict và khử trùng, mỗi quyết định tạo một dòng, cho tổng cộng 1.040 dòng tool-call. Tách train và dev theo `task_id`. Thời gian train là 12,22 phút theo `train_meta.json`.

Loss giảm trong quá trình train cho thấy mô hình dự đoán các token mục tiêu tốt hơn trên dữ liệu train. Điểm trên dev đo khả năng hoàn thành task.

## 3 · Base vs adapted trên cùng dev task IDs (k = 3)

Mỗi contract dùng cùng 20 task dev cho base và adapted. Mỗi task có ba lượt thử.

| | prompt | pass^k | tokens / solved |
|---|---|---|---|
| Base tool-call | few-shot | 0.35 | 11.072 |
| Adapted tool-call | zero-shot | 1.00 | 3.053 |
| SQL regression (base → adapted) | few-shot | 0.20 → 0.20 | — |

Trên lát dev tool-call này, adapter zero-shot đạt pass³ cao hơn prompt tốt nhất của base và dùng ít token hơn trên mỗi lượt PASS. Hai phép đo SQL đều đạt 0.20. [Kết quả so sánh](../results/compare.json)

## 4 · Export
| file | MB | pass^k |
|---|---|---|
| Trước export (HF) | — | 1.00 |
| `n21-f16.gguf` | 1.198,2 | 0.95 |
| `n21-Q8_0.gguf` | 639,4 | 0.95 |
| `n21-Q4_K_M.gguf` | 396,7 | 0.90 |

Trên cùng 20 task, f16 và Q8_0 giảm 5 điểm phần trăm pass³ so với trước export, còn Q4_K_M giảm 10 điểm. Q8_0 đạt cùng điểm với f16 ở khoảng 53% dung lượng. Kết quả export xác nhận GGUF chứa chat template. [Kết quả export](../results/export.json)

## 5 · Điều chúng tôi chưa chắc
Phép đo dùng 20 task đầu mỗi contract của LogiX mô phỏng và một lần train với seed 21. Với 20 task, một task đổi kết quả làm pass³ thay đổi 5 điểm phần trăm. Điểm có thể khác trên lượt chạy khác hoặc trên tập task lớn hơn.
