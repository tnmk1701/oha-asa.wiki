
| | |
|---|---|
| **Document** | User Requirements Specification (URS) |
| **Version** | 1.0 |
| **Date** | 31/07/2026 |
| **Author** | BA |
| **Status** | Draft — chờ review |
| **Liên quan** | SRS-310726.md, BRD-310726.md |

---

## 1. Giới thiệu

### 1.1 Mục đích
Tài liệu này mô tả các yêu cầu của **người dùng** cho ứng dụng Oha Asa, viết bằng ngôn ngữ của người dùng, không phụ thuộc kỹ thuật. Đây là nguồn đầu vào cho SRS (chuyển thành yêu cầu chức năng) và là căn cứ để kiểm chứng sản phẩm có đáp ứng đúng nhu cầu thật.

### 1.2 Đối tượng người dùng
| Người dùng | Mô tả |
|---|---|
| Người đọc tử vi hằng ngày | Người dùng muốn xem tử vi hôm nay của 12 cung vào buổi sáng, nhanh chóng, tiện lợi |
| Người dùng iOS | Có iPhone, muốn dùng app trên điện thoại thay vì mở máy tính |
| Người dùng xem lướt qua | Chỉ muốn xem nhanh vài cung đứng đầu mà không cần mở app (widget) |

### 1.3 Bối cảnh
Oha Asa hiện có bản macOS và Web. Nguồn dữ liệu là trang tử vi TV Asahi (tiếng Nhật), được dịch tự động sang tiếng Việt. Giai đoạn này mang trải nghiệm lên **iPhone** và thêm **widget xem nhanh**, đồng thời bỏ phụ thuộc vào việc phải chạy một server dịch riêng trên máy.

---

## 2. Yêu cầu người dùng

### 2.1 Truy cập trên iPhone
- **UR-01:** Tôi muốn xem tử vi hôm nay của 12 cung hoàng đạo ngay trên iPhone của mình.
- **UR-02:** Tôi muốn mở app là thấy ngay dữ liệu hôm nay, không phải chờ đợi lâu.
- **UR-03:** Nếu chưa có dữ liệu mới trong ngày, tôi muốn app tự tải về cho tôi mà không cần thao tác gì thêm.

### 2.2 Xem danh sách 12 cung
- **UR-04:** Tôi muốn thấy 12 cung được xếp hạng theo thứ tự (hạng 1 → hạng 12) của ngày hôm đó.
- **UR-05:** Với mỗi cung, tôi muốn thấy: biểu tượng cung, tên cung bằng tiếng Việt, thứ hạng, và nội dung tử vi đã dịch ra tiếng Việt.
- **UR-06:** Tôi muốn cuộn qua cả 12 cung trên một màn hình, không cần mở từng cung riêng.

### 2.3 Làm mới dữ liệu
- **UR-07:** Tôi muốn có nút để ép tải lại dữ liệu mới nhất (khi tôi nghi dữ liệu đã cũ hoặc muốn xem lại).

### 2.4 Xem nhanh qua widget
- **UR-08:** Tôi muốn nhìn thấy vài cung đứng đầu hôm nay ngay trên màn hình chính của iPhone, không cần mở app.
- **UR-09:** Widget phải hiển thị dữ liệu đúng ngày hôm nay và tự cập nhật khi có dữ liệu mới.
- **UR-10:** Nếu hôm nay chưa có dữ liệu mới, tôi muốn widget báo rõ trạng thái (thay vì hiển thị dữ liệu sai ngày).

### 2.5 Chất lượng nội dung
- **UR-11:** Tôi muốn nội dung tử vi được dịch sang tiếng Việt tự nhiên, dễ đọc, không bị mất ý.
- **UR-12:** Nếu bản dịch chưa sẵn sàng, tôi vẫn muốn thấy nội dung gốc thay vì ô trống.

### 2.6 Không cần cấu hình phức tạp
- **UR-13:** Tôi muốn dùng app mà không cần tự mình chạy thêm bất kỳ chương trình hay server nào trên máy tính.
- **UR-14:** Tôi không muốn phải nhập hay cấu hình bất kỳ khóa/ký tự nào để dùng bình thường.

### 2.7 Thông báo lỗi rõ ràng
- **UR-15:** Nếu không lấy được dữ liệu (hết mạng, dịch vụ lỗi), tôi muốn thấy thông báo rõ ràng và có thể thử lại.

---

## 3. Tiêu chí chấp nhận phía người dùng

| Mã | Tiêu chí người dùng | Đạt khi |
|---|---|---|
| UR-AC1 | Mở app → thấy tử vi | Không cần hành động gì thêm ngoài mở app khi có mạng |
| UR-AC2 | Xem 12 cung có thứ hạng | 12 cung hiển thị đủ, đúng thứ tự, có tên + emoji + nội dung tiếng Việt |
| UR-AC3 | Widget xem nhanh | Widget trên màn hình chính hiện top vài cung đúng ngày |
| UR-AC4 | Không phải tự cấu hình | Chạy được ngay trên simulator, không cần chạy server nào |
| UR-AC5 | Lỗi rõ ràng | Có message tiếng Việt khi thất bại + nút thử lại |
| UR-AC6 | Dịch đầy đủ | Nội dung trả về bằng tiếng Việt tự nhiên; fallback tiếng Nhật khi chưa dịch được |

---

## 4. Yêu cầu ngoài phạm vi (người dùng chưa cần ngay)
- Nhận thông báo đẩy mỗi sáng (push notification).
- Xem chi tiết riêng từng cung, đánh dấu cung yêu thích.
- Xem tử vi của những ngày trước / tuần tới.

---

## 5. Liên kết với SRS
| Yêu cầu người dùng | Yêu cầu chức năng tương ứng (SRS) |
|---|---|
| UR-01, UR-02, UR-03 | FR-09, FR-10, FR-11, FR-12 |
| UR-04, UR-05, UR-06 | FR-09 |
| UR-07 | FR-10 (nút refresh) |
| UR-08, UR-09, UR-10 | FR-13, FR-14, FR-15 |
| UR-11, UR-12 | FR-01, FR-02 |
| UR-13, UR-14 | FR-05, FR-16, FR-17, FR-18 |
| UR-15 | FR-03, FR-04 |
