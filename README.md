# 🌍 MyTravelHelper

MyTravelHelper là ứng dụng Python sử dụng Streamlit và các mô hình NLP của Hugging Face để phân tích nội dung liên quan đến du lịch bằng tiếng Việt.

## Tính năng

Ứng dụng hỗ trợ ba chức năng:

- **Phân tích đánh giá chuyến đi:** Xác định cảm xúc tổng thể và cảm xúc theo từng khía cạnh như giá cả, dịch vụ, phòng nghỉ và ẩm thực.
- **Phân tích yêu cầu du lịch:** Nhận diện ý định của người dùng và trích xuất thông tin như địa điểm, thời gian, tổ chức hoặc số tiền.
- **Xác định chủ đề đánh giá:** Phân loại nội dung đánh giá theo các chủ đề du lịch như dịch vụ, lưu trú, ẩm thực và phương tiện di chuyển.

## Công nghệ

- Python
- Streamlit
- PyTorch
- Hugging Face Transformers
- Hugging Face Pipelines

## Mô hình sử dụng

- **Phân tích cảm xúc:** `5CD-AI/Vietnamese-Sentiment-visobert`
- **Phân loại ý định và chủ đề:** `MoritzLaurer/multilingual-MiniLMv2-L6-mnli-xnli`
- **Nhận diện thực thể:** `Keithsel/Aster-Vietnamese-NER-MiniLM`

Ứng dụng chạy các mô hình trên CPU và chỉ giữ một pipeline trong bộ nhớ tại một thời điểm nhằm giảm mức sử dụng RAM.

## Cài đặt

Yêu cầu:

- Python 3.9 trở lên
- `pip`

Tạo môi trường ảo và cài đặt thư viện:

```bash
python -m venv .venv
```

Kích hoạt môi trường trên Linux/macOS:

```bash
source .venv/bin/bin/activate
```

Hoặc trên Windows:

```bat
.venv\Scripts\activate
```

Cài đặt dependencies:

```bash
pip install -r requirements.txt
```

## Chạy ứng dụng

```bash
streamlit run app.py
```

Sau đó mở địa chỉ được Streamlit hiển thị trong terminal, thường là:

```text
http://localhost:8501
```

## Ví dụ sử dụng

### Phân tích đánh giá

```text
Phòng sạch, nhân viên nhiệt tình nhưng giá hơi cao.
```

### Phân tích yêu cầu du lịch

```text
Tôi muốn đặt tour đi Đà Lạt vào ngày 20/12/2026.
```

### Xác định chủ đề

```text
Khách sạn có vị trí đẹp, đồ ăn ngon nhưng dịch vụ lễ tân chưa tốt.
```

## Cấu trúc dự án

```text
.
├── app.py           # Giao diện Streamlit và luồng xử lý ứng dụng
├── nlp.py           # Các hàm phân tích NLP
├── requirements.txt # Thư viện cần thiết
└── README.md
```

## Ghi chú

- Khi chạy lần đầu, ứng dụng cần tải các mô hình Hugging Face, vì vậy có thể mất thời gian tùy vào kết nối mạng.
- Điểm dự đoán của mô hình chỉ mang tính tham khảo và không phản ánh độ chính xác tuyệt đối.
- Ngày tháng đúng định dạng `dd/mm/yyyy` hoặc `dd-mm-yyyy` được nhận diện bổ sung bằng Regex.
