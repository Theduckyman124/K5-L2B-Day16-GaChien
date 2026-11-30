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

Ví dụ sai đã kiểm: coco-000000109992 ở baseline hạng 9 (COCO val2017/000000109992.jpg) không thỏa quy tắc xác minh.

Bước tiếp theo: xác minh quyền từng ảnh, kiểm tra nhãn hai người nếu có thời gian, và lặp lại với nhiều seed hoặc pool lớn hơn. Precision@K không cho biết recall trên toàn bộ COCO; kết quả trên 200 ảnh không chứng minh khả năng tổng quát.

## Demo và đóng góp

Demo: chạy tải dữ liệu → xếp hạng → xem contact sheet → xác minh thủ công → chạy ô xuất báo cáo. Điền đóng góp thành viên và mã nhóm trước khi nộp: `2A202603293`.
