# Đề B — COCO 2017, 200 ảnh

Chạy notebook `DeB_COCO2017_200_anh.ipynb` tuần tự. Notebook tải 200 ảnh val2017, so sánh TF-IDF trên caption với CLIP image-text, rồi yêu cầu xác minh thủ công.

- Mã nhóm: 2A202603293
- Pool: coco2017-val-random-200-seed-16
- Tình huống: Một người đang sử dụng ván trượt (skateboard).
- K: 10; trạng thái: partial
- Kết quả và lỗi: xem `REPORT_COCO_200.md`.
- Bảng kết quả: `evidence/selected.csv`; manifest: `data_manifest.csv`.

COCO cấp phép CC BY 4.0 cho annotation nhưng không sở hữu ảnh. Manifest giữ `rights_status=review` và `share_allowed=review`; không chia sẻ ảnh gốc khi chưa xác minh quyền. Nguồn: https://cocodataset.org/dataset/termsofuse.htm
