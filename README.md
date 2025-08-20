<img width="1616" height="558" alt="478896891-d146f0a2-b2ff-4586-bb6c-cf84c94c04f9" src="https://github.com/user-attachments/assets/b0756efb-814e-4f31-a8ae-1aa88fa48491" />

# 🧾 Ứng Dụng Trích Xuất Thông Tin Hóa Đơn

## 📌 Giới thiệu
Ứng dụng web này cho phép người dùng **tải lên hóa đơn (ảnh/PDF)** và sử dụng công nghệ **OCR (Tesseract.js)** kết hợp với **AI (Gemini)** để:
- Nhận diện văn bản từ hóa đơn.
- Phân tích, trích xuất thông tin quan trọng: tên cửa hàng, ngày, tổng tiền, danh sách sản phẩm.
- Lưu trữ và tra cứu hóa đơn đã xử lý trên **Firebase Firestore**.

<img width="1416" height="906" alt="image" src="https://github.com/user-attachments/assets/1b42f882-5738-495f-8e1f-bee58a879e41" />


## 🚀 Tính năng chính
- **OCR đa ngôn ngữ**: Hỗ trợ tiếng Việt, tiếng Anh hoặc tự động nhận diện.
- **Phân tích thông minh**: AI tự động bóc tách dữ liệu từ văn bản OCR.
- **Xem trước & tra cứu**: 
  - Xem kết quả phân tích trực quan.
  - Tra cứu hóa đơn đã lưu theo tên cửa hàng, ngày hoặc số tiền.
- **Xuất dữ liệu**:
  - Sao chép thông tin hóa đơn vào clipboard.
  - Xuất Excel (.xlsx) đầy đủ.
  - Lưu trực tiếp vào Firestore.
- **Quản lý hóa đơn**:
  - Xem lại hóa đơn đã lưu.
  - Xóa hóa đơn không cần thiết.


## 🛠️ Công nghệ sử dụng
- **Frontend**: HTML5, CSS3 (TailwindCSS), JavaScript
- **OCR**: [Tesseract.js](https://tesseract.projectnaptha.com/)
- **AI**: Google Gemini API
- **Database**: Firebase Firestore
- **Auth**: Firebase Authentication (ẩn danh)

## 📂 Cấu trúc chính
- `app.html` → Giao diện và toàn bộ logic xử lý.
- Sử dụng **Tab** để chuyển đổi giữa:
  - `Tải lên & Phân tích`
  - `Hóa đơn đã lưu`

## ⚡ Cách chạy
1. Tải file `app.html` về máy.
2. Mở file trực tiếp bằng trình duyệt (Chrome/Edge/Firefox).
3. Tải lên một hóa đơn ảnh/PDF để thử nghiệm.
4. Kết quả sẽ hiển thị ở cột bên phải, có thể xuất hoặc lưu.

## 📸 Giao diện
- Giao diện hiện đại, sử dụng **TailwindCSS**.
- Hỗ trợ chế độ **upload & preview** trực quan.
- Hiển thị bảng sản phẩm + tổng tiền nổi bật.

---

✨ Đây là một công cụ hữu ích cho kế toán, cá nhân hoặc doanh nghiệp muốn **số hóa & quản lý hóa đơn** một cách dễ dàng.
