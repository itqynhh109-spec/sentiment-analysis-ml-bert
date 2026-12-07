# Ứng dụng thuật toán Học máy phân tích phản hồi người dùng trên các nền tảng mạng xã hội

Repository chứa mã nguồn và dữ liệu thực nghiệm cho báo cáo cuối kì học phần **Nhập môn Học máy** (Trường Đại học Quy Nhơn).

## 1. Cấu trúc thư mục
* `Code_Tiểu_Luận.ipynb`: Notebook cài đặt toàn bộ quy trình tiền xử lý dữ liệu, trích xuất đặc trưng, huấn luyện, đánh giá các mô hình và triển khai giao diện web thực nghiệm bằng Flask.
* `Tweets.csv`: Bộ dữ liệu thực nghiệm **Twitter US Airline Sentiment** (nguồn: Kaggle — 14.640 dòng gốc, 14.608 mẫu sau làm sạch, gồm 3 nhãn cảm xúc: `Negative`, `Neutral`, `Positive`).

## 2. Các mô hình thực nghiệm
* **Nhóm Học máy truyền thống (kết hợp TF-IDF):** Logistic Regression, Naïve Bayes (`GaussianNB`), Random Forest, Support Vector Machine (`SVM`).
* **Nhóm Học sâu:** Fine-tuning mô hình ngôn ngữ tiền huấn luyện **BERT** (`bert-base-uncased`).

## 3. Kết quả chính trên tập kiểm thử (2.922 mẫu)
| Mô hình | Accuracy | F1-score (Weighted) | F1-score (Macro) | AUC (Weighted OvR) |
| :--- | :---: | :---: | :---: | :---: |
| Logistic Regression | 0.7827 | 0.7689 | 0.7011 | 0.8939 |
| Naïve Bayes | 0.4613 | 0.4885 | 0.4182 | 0.6205 |
| Random Forest | 0.7611 | 0.7427 | 0.6649 | 0.8710 |
| SVM | 0.7738 | 0.7502 | 0.6745 | 0.8877 |
| **BERT** | **0.8005** | **0.7974** | **0.7442** | **0.9112** |

## 4. Hướng dẫn chạy thực nghiệm
1. Mở file `Code_Tiểu_Luận.ipynb` trên Google Colab (khuyến nghị bật Runtime GPU T4 để huấn luyện BERT nhanh hơn) hoặc Jupyter Notebook.
2. Tải file `Tweets.csv` lên môi trường chạy và cập nhật đường dẫn đọc file tương ứng trong notebook.
3. Chạy tuần tự các cell từ trên xuống dưới để huấn luyện, xem bảng kết quả và khởi chạy trang web dự đoán cảm xúc.
