# DS201 - Lab 5: Transformer Encoder cho phân loại và gán nhãn chuỗi

MSSV: 24521114

- `24521114_Lab5.ipynb`: notebook thực hành đã hoàn thành 6 TODO và chạy với cấu hình Phần C (giữ nguyên output).
- `BaoCao_Lab5_24521114.pdf`: báo cáo kết quả và nhận xét.

Dữ liệu (UIT-ViOCD, PhoNER_COVID19) được notebook tự tải vào `data/` và không đưa lên GitHub.

| Bài | Độ đo | F1 dev | F1 test |
| --- | --- | --- | --- |
| Bài 1. Phân loại domain (UIT-ViOCD) | macro-F1 | 0.8425 | 0.8675 |
| Bài 2. NER (PhoNER_COVID19) | F1 thực thể | 0.6793 | 0.6685 |
| Bài 3*. Bài 1 không PE | macro-F1 | 0.8390 | 0.8471 |
| Bài 3*. Bài 2 không PE | F1 thực thể | 0.6714 | 0.6604 |
