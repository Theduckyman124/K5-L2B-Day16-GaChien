# Đề B — COCO 2017, 200 ảnh

Chạy notebook `DeB_COCO2017_200_anh.ipynb` tuần tự. Notebook tải 200 ảnh val2017, so sánh TF-IDF trên caption với CLIP image-text, rồi yêu cầu xác minh thủ công.

- **Mã nhóm:** `2A202603293` (Nhóm Gà Chiên)
- **Pool:** `coco2017-val-random-200-seed-16`
- **Tình huống:** Một người đang sử dụng ván trượt (skateboard).
- **K:** `10` | **Trạng thái:** `completed`
- **Báo cáo kết quả và phân tích lỗi:** [`REPORT_COCO_200.md`](REPORT_COCO_200.md)
- **Tệp nộp chuẩn hóa:** [`submission.json`](submission.json)
- **Bảng kết quả xác minh:** [`evidence/selected.csv`](evidence/selected.csv) và [`evidence/review_queue.csv`](evidence/review_queue.csv)
- **Manifest dữ liệu:** [`data_manifest.csv`](data_manifest.csv)

## Thành viên và đóng góp

| Thành viên | Mã học viên | Đóng góp chính | Tỷ lệ |
|---|---|---|---:|
| Phạm Đức Việt | `2A202603265` | Chuẩn bị môi trường, tải 200 ảnh COCO (`seed=16`), xuất `data_manifest.csv` và kiểm tra quyền dữ liệu. | 25% |
| Nguyễn Phương Nga | `2A202603335` | Kiểm tra caption tình huống, chạy baseline TF-IDF (unigram/bigram) và tổng hợp top-10 baseline. | 25% |
| Trần Trọng Hoàng Vũ | `2A202603261` | Chạy CLIP ViT-B/32, tạo contact sheet và phối hợp xác minh thủ công (`evidence/review_queue.csv`, `evidence/selected.csv`). | 25% |
| Nguyễn Thái Đức | `2A202603293` | Đánh giá Precision@10, phân tích lỗi, hoàn thiện `REPORT_COCO_200.md`, `submission.json`, `README.md` và kịch bản demo. | 25% |

## Quyền dữ liệu

COCO cấp phép CC BY 4.0 cho annotation nhưng không sở hữu ảnh. Manifest giữ `rights_status=review` và `share_allowed=review`; không chia sẻ ảnh gốc khi chưa xác minh quyền. Nguồn: https://cocodataset.org/#termsofuse
