# Báo cáo đề B — COCO 2017, 200 ảnh

## Vấn đề và nghiên cứu

Câu hỏi: với cùng pool và cùng truy vấn, CLIP xếp hạng ảnh theo ngữ nghĩa có cải thiện precision@10 so với truy vấn từ khóa trên caption COCO không? Giả thuyết: truy vấn ảnh–văn bản có thể tìm được ảnh phù hợp dù caption không dùng chính xác cùng từ khóa. CLIP ánh xạ ảnh và văn bản vào không gian biểu diễn chung; nguồn kỹ thuật: [Radford et al., Learning Transferable Visual Models From Natural Language Supervision](https://proceedings.mlr.press/v139/radford21a.html). Model card cảnh báo năng lực phụ thuộc ngữ cảnh và hỗ trợ ngôn ngữ được ghi cho model này là tiếng Anh: [OpenAI CLIP ViT-B/32](https://huggingface.co/openai/clip-vit-base-patch32).

## Dữ liệu và quyền sử dụng

Nguồn: COCO 2017 val2017; chọn 200 ảnh bằng seed 16; pool `coco2017-val-random-200-seed-16`. Đơn vị đánh giá là ảnh. Manifest có 200 dòng và 200 nhóm ảnh tạm tính (mỗi ảnh được xem như một cảnh riêng vì bộ metadata này không cung cấp mã phiên/chuyến để nối ảnh). Caption COCO được dùng làm văn bản cho baseline. COCO cấp phép CC BY 4.0 cho annotation, nhưng không sở hữu ảnh; quyền ảnh phải theo điều khoản Flickr. Do đó trạng thái trong manifest là `review`, không chia sẻ ảnh gốc khi chưa xác minh quyền. [Điều khoản COCO](https://cocodataset.org/#termsofuse).

## Cài đặt và chạy lại

Chạy lần lượt các ô trong notebook. Notebook cài `transformers`, `scikit-learn`, `pandas`, `Pillow`, `requests` và dùng PyTorch; lần chạy đầu tải caption annotation, 200 JPEG cần thiết và checkpoint CLIP `openai/clip-vit-base-patch32`. Seed lấy mẫu là 16; query CLIP (tiếng Anh): “A person is riding a skateboard.”. Thiết bị: `cpu`; PyTorch `2.14.1+cpu`.

## Đối chứng và kết quả

Pool, query, K=10 và kiểm tra thủ công giống nhau. Baseline xếp hạng TF-IDF unigram/bigram trên năm caption; phương pháp đề xuất xếp hạng theo logit tương đồng ảnh–văn bản CLIP. Đúng khi: Đúng nếu người trong ảnh đang đặt chân/cưỡi trên ván trượt trong tư thế trượt; sai nếu chỉ thấy ván trượt hoặc người đứng cạnh ván.

| Phương pháp | Đúng / đã kiểm | Precision@10 | Trạng thái |
|---|---:|---:|---|
| Baseline TF-IDF trên caption | 9/10 | 90.0% | Đã xác minh đủ K |
| CLIP ảnh–văn bản | 9/10 | 90.0% | Đã xác minh đủ K |

Các dòng xác minh: `evidence/selected.csv`; hàng đợi kiểm: `evidence/review_queue.csv`.

## Phân tích lỗi và bước tiếp theo

Các ví dụ sai đã kiểm trong top-10 (`evidence/selected.csv`):

- **Baseline TF-IDF hạng 9** — `coco-000000109992` (`COCO val2017/000000109992.jpg`): không thỏa quy tắc xác minh vì nội dung là người trượt tuyết/snowboard; baseline xếp hạng cao do caption chứa nhiều từ trùng khớp một phần với câu truy vấn (*person*, *riding*, *board*).
- **CLIP hạng 9** — `coco-000000402096` (`COCO val2017/000000402096.jpg`): không thỏa quy tắc xác minh vì ảnh là biển báo giao thông bên vỉa hè, không có người trượt ván; cho thấy khi số lượng ảnh thực sự chứa tình huống trong mẫu 200 ảnh có hạn, điểm tương đồng ngữ nghĩa vẫn có thể kéo theo các bối cảnh đường phố gây nhiễu.

Bước tiếp theo: xác minh quyền từng ảnh, kiểm tra nhãn độc lập bởi hai người (inter-annotator review) để rà soát lại các ảnh dễ nhầm lẫn giữa ván trượt đường phố (*skateboard*) với các môn tương tự (như *surfboard*, *snowboard*), và lặp lại với nhiều seed hoặc pool lớn hơn. Precision@K không cho biết recall trên toàn bộ COCO; kết quả trên 200 ảnh không chứng minh khả năng tổng quát.

## Demo và đóng góp

**Kịch bản demo:** chạy tải dữ liệu (200 ảnh COCO val2017, `seed=16`) → xếp hạng bằng baseline TF-IDF và CLIP ViT-B/32 → xem contact sheet → xác minh thủ công trên `evidence/review_queue.csv` → chạy ô xuất báo cáo và tệp nộp.

**Mã nhóm:** `2A202603293` (Nhóm Gà Chiên)

**Đóng góp thành viên (chia đều 25% mỗi thành viên):**

| Thành viên | Mã học viên | Phần việc phụ trách | Tỷ lệ |
|---|---|---|---:|
| Phạm Đức Việt | `2A202603265` | Thiết lập môi trường chạy notebook, tải và kiểm tra đủ 200 ảnh COCO val2017 (`seed=16`), tạo `data_manifest.csv` và kiểm tra thông tin giấy phép/quyền dữ liệu. | 25% |
| Nguyễn Phương Nga | `2A202603335` | Chạy và kiểm tra phân bố từ khóa tình huống trong caption, triển khai đối chứng baseline TF-IDF (unigram/bigram) và tổng hợp danh sách top-10 baseline. | 25% |
| Trần Trọng Hoàng Vũ | `2A202603261` | Chạy mô hình đề xuất CLIP ViT-B/32 (`openai/clip-vit-base-patch32`), tạo contact sheet và phối hợp xác minh thủ công hàng đợi ứng viên (`evidence/review_queue.csv`, `evidence/selected.csv`). | 25% |
| Nguyễn Thái Đức | `2A202603293` | Tổng hợp kết quả Precision@10, phân tích lỗi hai phương pháp, hoàn thiện báo cáo (`REPORT_COCO_200.md`), tệp nộp (`submission.json`, `README.md`) và chuẩn bị kịch bản demo. | 25% |
