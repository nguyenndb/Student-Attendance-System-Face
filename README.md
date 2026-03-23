# 🎓 Student Attendance System By Face (SASF)

<p align="center">
  <img src="https://img.shields.io/badge/Python-3.10+-3776AB?style=for-the-badge&logo=python&logoColor=white" />
  <img src="https://img.shields.io/badge/Django-4.x-092E20?style=for-the-badge&logo=django&logoColor=white" />
  <img src="https://img.shields.io/badge/TensorFlow-AI-FF6F00?style=for-the-badge&logo=tensorflow&logoColor=white" />
  <img src="https://img.shields.io/badge/MSSQL-Database-CC2927?style=for-the-badge&logo=microsoft-sql-server&logoColor=white" />
  <img src="https://img.shields.io/badge/OpenCV-Computer_Vision-5C3EE8?style=for-the-badge&logo=opencv&logoColor=white" />
</p>

## 📌 Tổng quan dự án
**SASF** là một giải pháp quản trị đào tạo thông minh, ứng dụng công nghệ **Deep Learning** để tự động hóa quy trình điểm danh sinh viên. Hệ thống giúp loại bỏ các sai sót của phương pháp điểm danh thủ công, tăng tính minh bạch và tối ưu hóa thời gian vận hành lớp học.

Đặc biệt, hệ thống được tối ưu hóa để **nhận diện khuôn mặt ngay cả khi đeo khẩu trang**, đảm bảo tính thích nghi cao trong các môi trường y tế hoặc phòng dịch.

---

## 🚀 Tính năng cốt lõi

### 🤖 Công nghệ Trí tuệ nhân tạo (AI Engine)
* **Mô hình FaceNet**: Sử dụng kiến trúc FaceNet để trích xuất đặc trưng khuôn mặt (128-dimensional embeddings) mang lại độ chính xác vượt trội.
* **Nhận diện Mask-on**: Module xử lý hình ảnh chuyên biệt hỗ trợ nhận diện sinh viên đang đeo khẩu trang.
* **Real-time Processing**: Xử lý luồng Video trực tiếp từ Webcam, đối soát dữ liệu và ghi nhận hiện diện tức thì.

### 🛠 Quản lý đa tầng (Multi-role Dashboards)
* **Admin**: Quản lý tập trung dữ liệu Giảng viên, Sinh viên, Lớp học và hệ thống thông báo nội bộ (Blog).
* **Giảng viên**: Theo dõi lịch giảng dạy, thực hiện điểm danh AI, điều chỉnh trạng thái thủ công và tự động tổng hợp điểm chuyên cần.
* **Sinh viên**: Tra cứu thời khóa biểu cá nhân, lịch sử điểm danh và theo dõi tiến độ rèn luyện (Checkpoint).

---

## 🏗 Kiến trúc Kỹ thuật (Technical Stack)
Dự án được xây dựng dựa trên mô hình **MVT (Model-View-Template)** bền vững và bảo mật:

* **Backend**: Python & Django Framework.
* **AI Core**: TensorFlow/Keras, OpenCV, Scikit-learn.
* **Database**: Microsoft SQL Server (Quản lý dữ liệu quan hệ chặt chẽ).
* **Security**: Mã hóa mật khẩu chuẩn `pbkdf2_sha256` và bảo vệ truy cập qua Middleware/Decorators.

---

## 🔧 Hướng dẫn cài đặt

1. **Clone dự án**:
   ```bash
   git clone [https://github.com/nguyenndb/Student-Attendance-System-Face.git](https://github.com/nguyenndb/Student-Attendance-System-Face.git)
   cd Student-Attendance-System-Face

2. **Cài đặt môi trường ảo**:
   ```bash
   python -m venv venv
   venv\Scripts\activate
   pip install -r requirements_v3.10.txt

3. **Cấu hình Database**:
   Cập nhật thông tin kết nối SQL Server trong FaceByAttendance/settings.py.
   Thực hiện đồng bộ: python manage.py migrate

4. **Chạy Server**:
   ```bash
   python manage.py runserver
   
