# Smart Bike Rental Prediction

Dự án phân tích và dự đoán nhu cầu thuê xe đạp theo ngày dựa trên bộ dữ liệu **Bike Sharing Dataset**. Nội dung được thực hiện trong notebook `boomBikes.ipynb`, sử dụng dữ liệu lịch sử về thời tiết, mùa, tháng, ngày làm việc và số lượt thuê xe.

## Mục tiêu

- Phân tích mối quan hệ giữa điều kiện môi trường, thời gian và nhu cầu thuê xe.
- Xây dựng mô hình **Hồi quy tuyến tính** để dự đoán số lượt thuê xe mỗi ngày.
- Đánh giá độ chính xác và kiểm tra các giả định của mô hình.

## Cấu trúc dự án

```text
.
├── boomBikes.ipynb  # Phân tích dữ liệu, trực quan hóa và huấn luyện mô hình
├── day.csv          # Dữ liệu thuê xe đạp theo ngày
└── README.md
```

## Bộ dữ liệu

File `day.csv` gồm **731 dòng** và **16 cột**. Biến mục tiêu của bài toán là `cnt`, biểu thị tổng số lượt thuê xe trong ngày:

```text
cnt = casual + registered
```

Một số biến quan trọng:

| Biến | Ý nghĩa |
|---|---|
| `dteday` | Ngày ghi nhận |
| `season` | Mùa trong năm |
| `yr` | Năm |
| `mnth` | Tháng |
| `holiday` | Ngày lễ |
| `weekday` | Ngày trong tuần |
| `workingday` | Ngày làm việc |
| `weathersit` | Tình trạng thời tiết |
| `temp` | Nhiệt độ đã chuẩn hóa |
| `atemp` | Nhiệt độ cảm nhận đã chuẩn hóa |
| `hum` | Độ ẩm đã chuẩn hóa |
| `windspeed` | Tốc độ gió đã chuẩn hóa |
| `casual` | Số người dùng không đăng ký |
| `registered` | Số người dùng đã đăng ký |
| `cnt` | Tổng số lượt thuê xe |

## Quy trình thực hiện

1. Đọc và kiểm tra dữ liệu.
2. Loại bỏ các biến không phù hợp, bao gồm `casual`, `registered` và `dteday`.
3. Khám phá dữ liệu bằng thống kê mô tả và trực quan hóa.
4. Chuyển đổi các biến phân loại bằng one-hot encoding.
5. Lựa chọn đặc trưng bằng phương pháp forward selection.
6. Huấn luyện mô hình hồi quy tuyến tính OLS.
7. Kiểm tra đa cộng tuyến, phần dư, outlier và hiện tượng overfitting.
8. Đánh giá mô hình trên tập kiểm tra bằng MAE, RMSE, R² và Adjusted R².

Các biến được đưa vào mô hình hồi quy cuối cùng bao gồm:

- `temp`
- `yr`
- `season_spring`
- `weathersit_Light_Rain_and_Snow`
- `weathersit_Mist_and_Cloudy`
- `holiday`
- `weekday_Sunday`
- `mnth_July`
- `mnth_March`
- `mnth_October`
- `mnth_September`

## Kết quả

Mô hình giải thích khoảng **82.6%** biến động của dữ liệu trên tập huấn luyện.

Một số kết luận chính:

- Nhiệt độ có mối quan hệ thuận với nhu cầu thuê xe.
- Mùa xuân có nhu cầu thấp hơn mùa thu.
- Thời tiết mưa nhẹ hoặc tuyết làm giảm đáng kể số lượt thuê xe.
- Ngày lễ thường có số lượt thuê xe ít hơn ngày thường.
- Các tháng 3, 9 và 10 có nhu cầu cao hơn tháng 4.
- Tháng 7 có nhu cầu thuê xe thấp hơn tháng 4.

Chỉ số đánh giá trên tập kiểm tra:

| Chỉ số | Giá trị |
|---|---:|
| MAE | 632.62 |
| RMSE | 845.70 |
| R² | 0.8036 |
| Adjusted R² | 0.7782 |

MAE tương đương khoảng **14.01%**, RMSE tương đương khoảng **18.73%** so với giá trị trung bình của `cnt`. Mô hình không có dấu hiệu overfitting rõ ràng.

## Cài đặt

Yêu cầu Python 3 và Jupyter Notebook hoặc JupyterLab.

Cài đặt các thư viện sử dụng trong notebook:

```bash
pip install pandas numpy matplotlib seaborn scipy statsmodels scikit-learn jupyter
```

## Chạy notebook

Từ thư mục dự án:

```bash
jupyter notebook boomBikes.ipynb
```

Sau đó chạy lần lượt các ô trong notebook theo thứ tự.

## Công nghệ sử dụng

- Python
- Pandas và NumPy
- Matplotlib và Seaborn
- SciPy
- Statsmodels
- Scikit-learn