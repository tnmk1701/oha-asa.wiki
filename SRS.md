# SRS — Oha Asa: Tử Vi Hằng Ngày (iOS + Widget, HF Inference API)

| | |
|---|---|
| **Document** | Software Requirements Specification (SRS) |
| **Version** | 1.0 |
| **Date** | 31/07/2026 |
| **Author** | BA |
| **Status** | Draft — chờ review |

---

## 1. Giới thiệu

### 1.1 Mục đích
Tài liệu này mô tả chi tiết yêu cầu chức năng và phi chức năng cho giai đoạn phát triển tiếp theo của hệ thống **Oha Asa** — ứng dụng đọc tử vi hằng ngày lấy dữ liệu từ trang TV Asahi, dịch tự động Nhật → Việt.

Giai đoạn này tập trung vào:
1. **iOS app** mới (danh sách 12 cung hoàng đạo theo thứ hạng).
2. **Widget** cho iOS (hiển thị nhanh vài cung đứng đầu, đọc dữ liệu dùng chung qua App Group).
3. **Migrate toàn bộ dịch thuật** từ Python server local sang **Hugging Face Inference API**.

### 1.2 Phạm vi
**Trong phạm vi:**
- iOS app: màn hình danh sách 12 cung.
- Widget (iOS): hiển thị vài cung đứng đầu.
- Thay thế `HFTranslator` (gọi `127.0.0.1:8765`) bằng HF Inference API.
- Migrate macOS và Web sang cùng HF Inference API.
- Storage dùng chung giữa app và widget qua **App Group**.
- Quản lý HF token qua `.env` + `Secrets.generated.swift` (đã triển khai).

**Ngoài phạm vi:**
- Push notification buổi sáng (để sau).
- Màn hình chi tiết từng cung, tab yêu thích (để sau).
- Đăng lên App Store / TestFlight (chỉ chạy simulator, không cần App Group provisioning thật).
- Thay đổi nguồn dữ liệu (vẫn dùng TV Asahi).
- Model dịch khác (vẫn dùng `Helsinki-NLP/opus-mt-ja-vi`).

### 1.3 Định nghĩa và thuật ngữ

| Thuật ngữ | Định nghĩa |
|---|---|
| OhaAsaCore | Swift Package dùng chung cho mọi platform (macOS, iOS, Web) |
| HoroscopeEntry | Một entry tử vi cho một cung (sign, rank, text gốc, text dịch, ngày) |
| DailyHoroscope | Tập hợp 12 entries trong một ngày |
| HF Inference API | API trả phí/miễn phí của Hugging Face để chạy model hosted (`api-inference.huggingface.co`) |
| App Group | Cơ chế chia sẻ container lưu trữ giữa app và widget của Apple |
| JST | Japan Standard Time — múi giờ nguồn dữ liệu |
| WidgetKit | Framework của Apple cho widget iOS/macOS |

### 1.4 Tài liệu tham khảo
- `plan-architecture/design-110726.md` — kiến trúc hiện tại (macOS + Web, translation local).
- `plan-architecture/design-240626.md`, `design-200626.md` — thiết kế lịch sử.
- `OhaAsaCore/` — mã nguồn Swift Package hiện tại.
- Hugging Face Inference API docs.

---

## 2. Mô tả tổng quan sản phẩm

### 2.1 Bối cảnh sản phẩm
Hệ thống hiện có 3 mặt trước (macOS, Web) dùng chung OhaAsaCore và một Python server dịch local. Trong giai đoạn này, hệ thống thêm mặt trước iOS + Widget, đồng thời loại bỏ Python server để thống nhất dịch thuật qua HF Inference API.

### 2.2 Kiến trúc mục tiêu

```
                    ┌─────────────────────────────┐
                    │      Hugging Face           │
                    │  Inference API (opus-mt)    │
                    └──────────────┬──────────────┘
                                   │ HTTPS (Bearer token)
            ┌──────────────┬───────┴────────┬─────────────┐
            ▼              ▼                ▼             ▼
     OhaAsaCore      OhaAsaMac       OhaAsaWeb      iOS app
    (Scraper,        (SwiftUI)      (Vapor+Leaf)   (SwiftUI)
     HFTranslator,
     Store, Service)
            │              │                │             │
            └────── Store ─┴────────────────┴────── App Group (iOS + Widget)
```

**Luồng dữ liệu chính:**
```
HoroscopeService.getTodayHoroscope()
  ├── HoroscopeStore.load() → cache còn valid hôm nay (theo JST)?
  │      ├── CÓ → trả về cache (không gọi mạng)
  │      └── KHÔNG →
  │            HoroscopeScraper.fetchAndParse()  (fetch HTML TV Asahi)
  │            HFTranslator.translateEntries()   (gọi HF Inference API)
  │            HoroscopeStore.save()
  └── Trả về DailyHoroscope
```

### 2.3 Vai trò người dùng
| Vai trò | Mô tả |
|---|---|
| Người dùng cuối | Đọc tử vi hằng ngày trên iOS app hoặc qua widget |
| Developer | Chạy, build, test hệ thống trên simulator |

### 2.4 Ràng buộc
- Target iOS **16.0+**, macOS **13.0+**.
- Chỉ yêu cầu chạy trên **simulator** — App Group hoạt động trên simulator; không cần provisioning profile thật.
- Không hardcode token trong source — token qua `.env` (gitignored) và `Secrets.generated.swift` (gitignored).
- Nguồn dữ liệu TV Asahi không có API chính thức → vẫn scrape HTML (chấp nhận rủi ro ToS).

### 2.5 Giả định
- Có tài khoản Hugging Face với token đủ quyền gọi model `Helsinki-NLP/opus-mt-ja-vi`.
- Python server local sẽ **không còn bắt buộc** để hệ thống hoạt động.
- Người dùng có internet khi lần đầu tải dữ liệu mới trong ngày.

---

## 3. Yêu cầu chức năng

### 3.1 Dịch thuật — HF Inference API (thay HFTranslator)

**FR-01 — Gọi HF Inference API:**
`HFTranslator` gửi POST tới:
`https://api-inference.huggingface.co/models/Helsinki-NLP/opus-mt-ja-vi`
- Header: `Authorization: Bearer <HF_API_TOKEN>`, `Content-Type: application/json`.
- Body: `{"inputs": ["text1", ...]}`
- Response: `[{"translation_text": "..."}, ...]`

**FR-02 — Dịch batch 12 entry:**
`translateEntries(_:)` dịch toàn bộ entries trong một request, map kết quả theo thứ tự vào `translatedVietnamese`.

**FR-03 — Xử lý lỗi:**
- Server trả 4xx (token lỗi/hết hạn, model loading) → throw lỗi có message rõ ràng.
- Server trả 5xx → throw lỗi.
- Response thiếu/sai số lượng → throw `invalidResponse`.

**FR-04 — Timeout & retry:**
- Timeout mặc định 120s (cho request lần đầu model cold-start).
- Không tự retry (giữ đơn giản; UI hiển thị lỗi để user bấm refresh).

**FR-05 — Có thể inject token/serverURL:**
`init(serverURL:, apiToken:)` — mặc định trỏ HF Inference API, token lấy từ `Secrets.hfApiToken`.

### 3.2 Storage dùng chung (App Group)

**FR-06 — Inject App Group container:**
`HoroscopeStore` nhận `directoryURL` tương ứng App Group container:
`FileManager.default.containerURL(forSecurityApplicationGroupIdentifier: "group.ohaasa")`.
- iOS app và Widget truyền cùng `directoryURL` → đọc/ghi chung `daily_horoscope.json`.

**FR-07 — Không đổi format:**
Giữ nguyên file JSON, schema `DailyHoroscope` (tương thích cache hiện có trên macOS).

**FR-08 — Kiểm tra cache theo JST:**
`isCacheValidForToday(_:)` giữ nguyên — cache valid nếu cùng ngày theo `Asia/Tokyo`.

### 3.3 iOS App

**FR-09 — Màn hình danh sách 12 cung:**
- Hiển thị 12 cung sắp xếp theo `rank` tăng dần.
- Mỗi dòng: emoji, tên cung tiếng Việt, `#rank`, nội dung đã dịch (fallback text gốc nếu dịch null).
- Nút refresh (force refresh).

**FR-10 — Trạng thái UI:**
- Loading: `ProgressView`.
- Lỗi: hiển thị message + cho phép thử lại.
- Có dữ liệu: danh sách entries.

**FR-11 — ViewModel:**
`HoroscopeViewModel` (ObservableObject, @MainActor) gọi `HoroscopeService.getTodayHoroscope(forceRefresh:)`, expose `daily/isLoading/errorMessage`.

**FR-12 — Service dùng App Group:**
`HoroscopeService` khởi tạo với `storeDirectory = App Group container URL`.

### 3.4 Widget (iOS)

**FR-13 — TimelineProvider:**
- `getTimeline` đọc cache từ App Group → tạo timeline entry với dữ liệu hôm nay.
- Nếu chưa có cache hôm nay: hiển thị trạng thái "chưa cập nhật" (không fetch mạng trong widget — widget không fetch để tránh phức tạp).

**FR-14 — Hiển thị:**
- Widget medium/large hiển thị **top vài cung** theo rank (ví dụ top 3–5), kèm emoji + tên + rank.
- Header: ngày (theo JST).

**FR-15 — Cache chính là nguồn của widget:**
Widget **không gọi** scraper/translator trực tiếp; chỉ đọc `DailyHoroscope` từ App Group. Dữ liệu mới được app (hoặc user mở app) tải và ghi vào cache → widget cập nhật theo.

### 3.5 Migrate macOS & Web

**FR-16 — macOS:**
`ContentView` tiếp tục gọi `HoroscopeService` (không đổi UI). `HFTranslator` mới (HF Inference API) được dùng tự động qua `OhaAsaCore`.

**FR-17 — Web (Vapor):**
`routes.swift` không đổi. Server web gọi `HoroscopeService` với HF Inference API; cần inject token khi khởi tạo service (đọc từ env `HF_API_TOKEN`).

**FR-18 — Token injection cho web:**
Trong Vapor, `HFTranslator` được khởi tạo với `apiToken` từ `Environment.get("HF_API_TOKEN")`.

### 3.6 Bảo mật & bí mật

**FR-19 — Không hardcode token:**
- `.env` (gitignored) chứa giá trị thật.
- `Secrets.generated.swift` (gitignored) sinh từ build phase script.
- `.env.example` (committed) chứa placeholder.
- Không commit file chứa token mới; xóa token cũ đã lộ trong lịch sử git.

---

## 4. Yêu cầu phi chức năng

### 4.1 Hiệu năng
- **NFR-01:** Lần đọc đầu trong ngày (cache hết hạn): tổng thời gian fetch + parse + dịch ≤ 60s (phụ thuộc HF API).
- **NFR-02:** Lần đọc có cache hợp lệ: hiển thị dữ liệu ngay, không chờ mạng.

### 4.2 Khả năng mở rộng
- **NFR-03:** Không thay đổi logic core khi thêm nền tảng (nguyên tắc: UI mỏng, Core chứa logic).
- **NFR-04:** Storage qua App Group sẵn sàng cho widget thật khi có paid account.

### 4.3 Bảo mật
- **NFR-05:** Token không xuất hiện trong git history, source code, hay UI.

### 4.4 Khả năng bảo trì
- **NFR-06:** Giữ nguyên cấu trúc `OhaAsaCore` hiện có; chỉ thay đổi nội dung `HFTranslator`.
- **NFR-07:** Sử dụng `xcodegen` (`project.yml`) để generate Xcode project cho cả macOS, iOS, Widget.

### 4.5 Tương thích
- **NFR-08:** iOS 16.0+, macOS 13.0+, Xcode mới nhất, Swift 5.9+.

---

## 5. Giao diện ngoài (sơ bộ)

### 5.1 iOS App — Wireframe danh sách 12 cung
```
┌───────────────────────────────┐
│  Oha Asa — Tử Vi Hôm Nay  🔄 │  ← header + nút refresh
│  (ngày theo JST)              │
├───────────────────────────────┤
│  ♈️ Bạch Dương         #1     │
│     Nội dung đã dịch...       │
├───────────────────────────────┤
│  ♉️ Kim Ngưu          #2      │
│     Nội dung đã dịch...       │
├───────────────────────────────┤
│  ... (12 cung)                │
└───────────────────────────────┘
```

### 5.2 Widget — Wireframe (medium)
```
┌───────────────────────────────┐
│  Tử Vi Hôm Nay — 31/07        │
│  🥇 Bạch Dương   💬 ...       │
│  🥈 Kim Ngưu     💬 ...       │
│  🥉 Song Tử      💬 ...       │
│  (top 3-5 cung theo rank)     │
└───────────────────────────────┘
```

---

## 6. Tiêu chí chấp nhận (Acceptance Criteria)

### AC-1 — Dịch thuật HF API
- [ ] Với token hợp lệ, `getTodayHoroscope` trả về 12 entries có `translatedVietnamese` không rỗng.
- [ ] Không cần chạy `server/translate_server.py` nữa.
- [ ] Token lỗi → lỗi rõ ràng, không crash.

### AC-2 — iOS App
- [ ] Build & chạy trên simulator iOS.
- [ ] Lần đầu: fetch + dịch + hiển thị 12 cung theo rank.
- [ ] Lần sau trong ngày: đọc cache, hiển thị nhanh, không gọi mạng.
- [ ] Nút refresh ép tải lại.

### AC-3 — Widget
- [ ] Widget medium hiển thị top vài cung từ cache App Group.
- [ ] Mở app lần đầu (cache mới) → widget cập nhật dữ liệu mới.
- [ ] Widget hoạt động trên simulator.

### AC-4 — Migrate macOS & Web
- [ ] macOS app vẫn hiển thị tử vi (dùng HF API, không cần Python).
- [ ] Web app `/` vẫn render 12 cung (dùng HF API qua env token).
- [ ] `server/translate_server.py` không còn là dependency bắt buộc.

### AC-5 — Bảo mật
- [ ] Không file chứa token nào được commit lên git.
- [ ] `Secrets.generated.swift` trong `.gitignore`.

---

## 7. Rủi ro & mở đầu bị hoãn

| Rủi ro | Mức | Giảm thiểu |
|---|---|---|
| HF Inference API hết quota / tốc độ chậm | Trung bình | Cache hàng ngày; message lỗi rõ; có thể thêm retry |
| TV Asahi thay đổi HTML | Cao | Selector đóng gói trong `HoroscopeScraper`; test parse định kỳ |
| Token lộ trong git history | Cao | Đã xử lý commit chứa token; thêm file vào `.gitignore` |
| App Group trên simulator hạn chế | Thấp | App Group hoạt động được trên simulator |

**Hoãn (backlog):** push notification buổi sáng; màn hình chi tiết + yêu thích; đăng App Store; proxy dịch để giấu token (approach B); Core ML offline.

---

## 8. Phụ thuộc

| Thành phần | Dependency |
|---|---|
| OhaAsaCore | SwiftSoup 2.7+ (giữ nguyên) |
| Dịch thuật | HF Inference API (`Helsinki-NLP/opus-mt-ja-vi`), token từ `.env` |
| Xcode project | xcodegen (`project.yml`) |
| iOS/Widget | SwiftUI, WidgetKit, App Group `group.ohaasa` |
