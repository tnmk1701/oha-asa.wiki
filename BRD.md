# BRD — Oha Asa: Tài liệu yêu cầu kinh doanh (Business Requirements Document)

| | |
|---|---|
| **Document** | Business Requirements Document (BRD) |
| **Version** | 1.0 |
| **Date** | 31/07/2026 |
| **Author** | BA |
| **Status** | Draft — chờ review |
| **Liên quan** | SRS-310726.md, URS-310726.md |

---

## 1. Tóm tắt dự án

### 1.1 Tên dự án
**Oha Asa** — mở rộng ứng dụng tử vi hằng ngày (Nhật → Việt) sang nền tảng **iOS** kèm **Widget**, đồng thời chuyển dịch vụ dịch thuật sang **Hugging Face Inference API**.

### 1.2 Tuyên bố giá trị (1 câu)
Đưa tử vi hằng ngày đã dịch sang tiếng Việt đến tận màn hình chính iPhone của người dùng, không cần bất kỳ cấu hình hay phụ thuộc server nào — trải nghiệm "mở là thấy".

---

## 2. Bối cảnh & vấn đề hiện tại

### 2.1 Hiện trạng
| Hạng mục | Hiện tại |
|---|---|
| Nền tảng | macOS app (SwiftUI) + Web (Vapor + Leaf) |
| Dịch thuật | Python server chạy local (`127.0.0.1:8765`, model `opus-mt-ja-vi` ~300MB) |
| Phụ thuộc | Người dùng/developer phải tự cài Python + torch + chạy server mới dùng được |
| iOS | Chưa có |

### 2.2 Vấn đề
1. **Rào cản sử dụng:** bản macOS/Web phụ thuộc một Python server chạy thủ công — người dùng thông thường không thể (và không nên phải) tự chạy server dịch.
2. **Không có mặt iOS:** người dùng muốn xem tử vi trên điện thoại, muốn xem nhanh bằng widget.
3. **Dịch vụ rời rạc:** hai đường dịch khác nhau nếu không thống nhất sẽ tăng chi phí bảo trì.

### 2.3 Vấn đề kinh doanh đặt ra
Làm thế nào để (a) loại bỏ mọi phụ thuộc server local, (b) mở rộng ra iOS + widget, (c) giữ một nguồn logic dùng chung duy nhất, với chi phí tối thiểu cho một dự án cá nhân?

---

## 3. Mục tiêu & lợi ích

### 3.1 Mục tiêu kinh doanh (Business Goals)
| Mã | Mục tiêu | Đo lường |
|---|---|---|
| BG-1 | Có mặt trên iOS | App chạy được trên simulator iOS |
| BG-2 | Loại bỏ phụ thuộc Python server | Hệ thống chạy được khi `translate_server.py` không chạy |
| BG-3 | Một code path dịch thuật duy nhất | macOS, Web, iOS cùng dùng chung `HFTranslator` → HF Inference API |
| BG-4 | Trải nghiệm xem nhanh | Widget hiển thị top cung trên màn hình chính |
| BG-5 | Bảo trì tối thiểu | Không đổi kiến trúc Core; chỉ sửa nội dung `HFTranslator` + thêm targets |

### 3.2 Lợi ích kỳ vọng
| Lợi ích | Mô tả |
|---|---|
| Người dùng dễ dùng hơn | Không cần cài Python / chạy server — "mở là thấy" |
| Thời gian tiếp cận nhanh hơn | Widget cho phép xem ngay trên màn hình chính |
| Giảm chi phí vận hành | Không còn duy trì model + torch local (~300MB, CPU) |
| Tăng tốc phát triển sau này | Nền tảng iOS có sẵn để thêm push notification, chi tiết cung, v.v. |

---

## 4. Phạm vi dự án

### 4.1 Trong phạm vi (In-scope)
1. iOS app: danh sách 12 cung (xem, refresh).
2. Widget iOS: hiển thị top vài cung, đọc cache chung.
3. Chuyển `HFTranslator` sang HF Inference API.
4. Migrate macOS & Web sang HF API.
5. Storage dùng chung app ↔ widget qua App Group.
6. Xử lý bí mật (`.env`, `.env.example`, `Secrets.generated.swift`, `.gitignore`).

### 4.2 Ngoài phạm vi (Out-of-scope)
- Push notification buổi sáng; màn hình chi tiết cung; cung yêu thích.
- Phát hành App Store / TestFlight / chạy thiết bị thật.
- Nguồn dữ liệu khác thay TV Asahi.
- Model dịch khác / Core ML offline / proxy dịch giấu token.

---

## 5. Các bên liên quan (Stakeholders)

| Bên | Vai trò | Kỳ vọng chính |
|---|---|---|
| Chủ sở hữu sản phẩm / Nhà phát triển | Quyết định, triển khai | Dùng được hằng ngày trên iPhone; code dễ bảo trì |
| Người dùng cuối | Sử dụng | Xem nhanh tử vi tiếng Việt, không cấu hình |
| Bảo trì sau này | Phát triển tiếp | Core tách rời UI, mở rộng được sang notification/chi tiết |

---

## 6. Yêu cầu kinh doanh (Business Requirements)

| Mã | Yêu cầu kinh doanh | Ưu tiên |
|---|---|---|
| BR-1 | Người dùng mở app iOS là thấy tử vi hôm nay, không cần cấu hình | Cao |
| BR-2 | Hệ thống không phụ thuộc Python server local để hoạt động | Cao |
| BR-3 | Tất cả nền tảng (macOS, iOS, Web, Widget) dùng chung một nguồn logic + một dịch vụ dịch | Cao |
| BR-4 | Có widget xem nhanh top cung trên màn hình chính | Trung bình |
| BR-5 | Không có bí mật nào lộ trong kho mã nguồn | Cao |
| BR-6 | Chi phí phát triển thấp: tái sử dụng tối đa code hiện có | Trung bình |

---

## 7. Giả định, ràng buộc & phụ thuộc

### 7.1 Giả định
- Có tài khoản Hugging Face với token đủ quyền gọi model `Helsinki-NLP/opus-mt-ja-vi`.
- Chỉ cần chạy trên simulator (không cần provisioning profile/thiết bị thật).
- Chi phí HF Inference API chấp nhận được cho tần suất 1 lần/ngày/cache.

### 7.2 Ràng buộc
- iOS 16.0+, macOS 13.0+, Xcode + Swift hiện có, xcodegen.
- Chỉ chạy simulator — App Group hoạt động trên simulator.

### 7.3 Phụ thuộc
- Hugging Face Inference API sẵn sàng.
- Model `Helsinki-NLP/opus-mt-ja-vi` tồn tại trên Hub.
- TV Asahi còn phục vụ trang tử vi (nguồn dữ liệu).

---

## 8. Tiêu chí thành công (KPIs)

| KPI | Định nghĩa | Mục tiêu giai đoạn này |
|---|---|---|
| Khả dụng (Availability) | App/widget có dữ liệu khi mở | ≥ 90% thao tác mở thấy dữ liệu (có cache hoặc tải mới) |
| Không phụ thuộc server | Số bước cài đặt người dùng phải làm | 0 bước (không chạy Python server) |
| Thời gian hiển thị | Từ mở app → thấy dữ liệu | Cache: < 1s; tải mới: ≤ 60s |
| Bảo mật | Số secret trong git history/code | 0 |
| Đúng ngày | Dữ liệu hiển thị đúng ngày (JST) | 100% cache/widget đúng ngày |

---

## 9. Phân tích chi phí – lợi ích (sơ bộ)

### 9.1 Chi phí
| Khoản | Ước lượng | Ghi chú |
|---|---|---|
| Thời gian phát triển | 1 sprint (kế hoạch chi tiết ở bước writing-plans) | Chủ yếu: HFTranslator, xcodegen targets iOS/Widget, App Group |
| HF Inference API | Miễn phí/giá thấp theo quota | 1 request/ngày do cache |

### 9.2 Lợi ích
- Xóa chi phí duy trì Python/torch local (thời gian chạy, RAM/CPU ~300MB model).
- Tăng giá trị sử dụng hằng ngày nhờ có iOS + widget.
- Giảm nợ kỹ thuật: một đường dịch duy nhất cho 4 nền tảng.

---

## 10. Rủi ro kinh doanh & kế hoạch ứng phó

| Rủi ro | Khả năng | Tác động | Ứng phó |
|---|---|---|---|
| HF API hết quota / chậm | Trung bình | Cao | Cache hàng ngày; lỗi rõ ràng; sau này thêm retry hoặc proxy |
| TV Asahi đổi HTML | Trung bình | Cao | Selector gom trong scraper; test parse; fail rõ ràng |
| Lộ token trong git | Cao (đã từng xảy ra) | Cao | `.gitignore`, xóa khỏi history, không hardcode |
| Simulator không test hết tính năng widget | Thấp | Thấp | App Group chạy được trên simulator; đủ cho giai đoạn này |

---

## 11. Khuyến nghị & quyết định then chốt

1. **Chọn HF Inference API** (thay local Python server) cho mọi nền tảng — đơn giản, một code path, đúng điều kiện dự án cá nhân. *(Đã chốt)*
2. **iOS app giai đoạn đầu = danh sách 12 cung** — đủ giá trị dùng hằng ngày, giữ backlog cho chi tiết/notification. *(Đã chốt)*
3. **Widget chỉ đọc cache** — không fetch mạng trong widget, tránh phức tạp, đảm bảo đúng ngày. *(Đã chốt)*
4. **Chỉ chạy simulator** giai đoạn này; khi cần lên thiết bị thật/App Store sẽ cần proxy dịch để giấu token (approach B trong SRS). *(Đã chốt)*

---

## 12. Phê duyệt

| Vai trò | Tên | Chữ ký | Ngày |
|---|---|---|---|
| Chủ sở hữu sản phẩm | | | |
| BA | | | |
