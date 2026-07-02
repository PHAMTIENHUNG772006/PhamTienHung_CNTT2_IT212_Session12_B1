# TÀI LIỆU PHÂN TÍCH NGHIỆP VỤ (BUSINESS ANALYSIS DOCUMENT)
## Hệ thống định danh điện tử eKYC mở tài khoản trực tuyến – ABC Bank

| Thông tin | Chi tiết |
|-----------|----------|
| **Dự án** | Số hóa quy trình mở thẻ và tài khoản trực tuyến (eKYC) |
| **Đơn vị yêu cầu** | Ban Giám Đốc & Khối Ngân hàng số ABC Bank |
| **Tác giả** | Senior Business Analyst (10 years experience) |
| **Mục tiêu cốt lõi** | Zero manual operation (Tự động hóa ≥ 95%) |
| **Trạng thái** | Đã phê duyệt (Approved) |

---

## 1. Actors (Tác nhân tham gia hệ thống)

Hệ thống eKYC tương tác với các tác nhân sau:

### 1.1 Tác nhân con người (Human Actors)
*   **Khách hàng mới (New Customer):** Cá nhân có nhu cầu mở tài khoản tại ABC Bank, sử dụng Mobile App để đăng ký, chụp ảnh CCCD và quét khuôn mặt (Liveness Check).
*   **Giao dịch viên / Kiểm soát viên (Compliance/Operations Officer):** Nhân viên ngân hàng chịu trách nhiệm phê duyệt thủ công (Manual Review) đối với các trường hợp ngoại lệ hoặc nghi ngờ gian lận do hệ thống cảnh báo.
*   **Quản trị viên hệ thống (System Administrator):** Nhân viên IT vận hành, cấu hình hệ thống, quản lý danh sách đen (Blacklist) và giám sát hiệu năng.

### 1.2 Tác nhân hệ thống (System Actors)
*   **eKYC Backend Service:** Hệ thống điều phối toàn bộ luồng nghiệp vụ, lưu trữ trạng thái đăng ký và tích hợp các dịch vụ xác thực.
*   **OCR Engine (AI Service):** Dịch vụ trí tuệ nhân tạo nhận dạng ký tự quang học, tự động trích xuất thông tin văn bản từ ảnh chụp CCCD mặt trước và mặt sau.
*   **Liveness Detection Engine (AI Service):** Dịch vụ xác thực khuôn mặt sinh trắc học, kiểm tra thực thể sống (chống giả mạo hình ảnh/video) và so khớp khuôn mặt (Face Matching) với ảnh trên CCCD.
*   **Core Banking System (CBS):** Hệ thống ngân hàng lõi tiếp nhận dữ liệu khách hàng hợp lệ để tự động tạo CIF (Customer Information File) và số tài khoản thanh toán.
*   **CSDL Quốc gia về Dân cư (Gateway):** Dịch vụ công của Bộ Công an cung cấp API đối chiếu thông tin CCCD gắn chip để xác minh tính chính danh.
*   **SMS/Email Gateway:** Dịch vụ gửi mã xác thực OTP và thông báo trạng thái tài khoản.

---

## 2. Business Flow (Luồng nghiệp vụ từng bước)

Quy trình nghiệp vụ mở tài khoản qua eKYC diễn ra theo các bước tuần tự sau:

```
[Khách hàng]       [Mobile App]        [eKYC System]         [AI Engines]        [Core Banking]
     |                  |                   |                     |                     |
     |--- Tải & Mở app->|                   |                     |                     |
     |--- Nhập SĐT, Mail|                   |                     |                     |
     |    & Họ tên ---->|--- Gửi thông tin->|                     |                     |
     |                  |<-- SMS OTP -------|                     |                     |
     |--- Nhập OTP ---->|--- Xác thực OTP ->|                     |                     |
     |                  |                   |                     |                     |
     |--- Chụp 2 mặt --->|--- Gửi ảnh ------->|-- Trích xuất OCR ->|                     |
     |    CCCD          |<-- Trả thông tin--|<-- Kết quả OCR -----|                     |
     |--- Xác nhận OCR->|                   |                     |                     |
     |                  |                   |                     |                     |
     |--- Quét khuôn --->|--- Stream video-->|-- Liveness Check ->|                     |
     |    mặt           |                   |-- Face Match ------>|                     |
     |                  |<-- Đạt xác thực --|<-- Kết quả OK ------|                     |
     |                  |                   |                     |                     |
     |                  |                   |-- Đối chiếu CSDLQG->|                     |
     |                  |                   |-- Check Blacklist ->|                     |
     |                  |                   |                     |                     |
     |                  |                   |-- Tạo CIF & Acc --->|-------------------->|
     |                  |                   |                     |<-- Cấp số tài khoản-|
     |<-- Cấp tài khoản-|<-- Hiển thị Acc---|                     |                     |
     |--- Setup Pass/PIN|                   |                     |                     |
```

### Chi tiết các bước xử lý:
1.  **Bước 1: Tải App & Đăng ký thông tin cơ bản:** Khách hàng nhập Họ tên, SĐT, Email. Hệ thống kiểm tra trùng lặp SĐT trên hệ thống. Nếu hợp lệ, hệ thống tạo OTP và gửi qua SMS.
2.  **Bước 2: Xác thực OTP:** Khách hàng nhập mã OTP để xác minh quyền sở hữu số điện thoại.
3.  **Bước 3: Chụp ảnh CCCD:** Khách hàng chụp ảnh mặt trước và mặt sau của CCCD. App kiểm tra chất lượng ảnh (độ sáng, độ nét) ngay tại thiết bị trước khi upload.
4.  **Bước 4: Trích xuất OCR:** Hệ thống OCR tự động đọc ảnh và điền thông tin vào form. Khách hàng kiểm tra và xác nhận thông tin (được phép sửa nếu OCR nhận dạng sai dấu/chữ).
5.  **Bước 5: Liveness Check & Face Matching:** Khách hàng quét khuôn mặt theo các hành động ngẫu nhiên yêu cầu bởi camera. Hệ thống Liveness AI kiểm tra người thật và so khớp với ảnh chân dung trên CCCD.
6.  **Bước 6: Đối chiếu & Phê duyệt tự động:** Hệ thống đối chiếu dữ liệu với CSDLQG về dân cư và kiểm tra danh sách đen (Blacklist/Sanctions list).
    *   **Happy Path (Tự động hoàn toàn):** Dữ liệu hợp lệ, trùng khớp → Cấp CIF và số tài khoản tự động trên Core Banking trong 30 giây.
    *   **Exception Path (Manual Review):** Liveness nghi ngờ, thông tin OCR lệch nhiều hoặc lỗi kết nối CSDLQG → Chuyển hồ sơ vào hàng đợi phê duyệt của Giao dịch viên.
7.  **Bước 7: Thiết lập mật khẩu & PIN:** Khách hàng tạo mật khẩu đăng nhập ứng dụng và PIN giao dịch để bắt đầu sử dụng.

---

## 3. Functional Requirements (Yêu cầu chức năng)

Hệ thống được chia thành các nhóm chức năng chính:

### 3.1 Nhóm chức năng dành cho Khách hàng (Mobile App)
*   **FR-KH-01 (Đăng ký thông tin):** Cho phép nhập thông tin cơ bản, hiển thị điều khoản và xác thực OTP qua SMS.
*   **FR-KH-02 (Chụp ảnh CCCD):** Hướng dẫn chụp ảnh CCCD bằng khung định vị camera, kiểm tra chất lượng ảnh thời gian thực, tự động cắt và nén ảnh.
*   **FR-KH-03 (Xác nhận thông tin):** Hiển thị các trường thông tin trích xuất từ OCR để khách hàng kiểm tra và chỉnh sửa.
*   **FR-KH-04 (Xác thực khuôn mặt):** Quét khuôn mặt với các hành động ngẫu nhiên (chớp mắt, quay đầu) và hiển thị kết quả đối chiếu sinh trắc học.
*   **FR-KH-05 (Thiết lập mật khẩu/PIN):** Cho phép tạo mật khẩu phức tạp và mã PIN bảo mật cho tài khoản mới.

### 3.2 Nhóm chức năng xử lý hệ thống (eKYC Backend & AI Integration)
*   **FR-SYS-01 (Xử lý OCR):** Gửi ảnh CCCD đến OCR Engine, nhận kết quả JSON chứa các trường dữ liệu và ảnh chân dung cắt ra từ CCCD.
*   **FR-SYS-02 (Xử lý Liveness & Matching):** Phân tích luồng video/khung hình để kiểm tra người thật và tính toán độ tương đồng (Similarity Score) giữa khuôn mặt thật và ảnh CCCD.
*   **FR-SYS-03 (Đối chiếu dữ liệu ngoại vi):** Kết nối cổng CSDLQG về dân cư để verify thông tin CCCD gắn chip.
*   **FR-SYS-04 (Kiểm tra Anti-Fraud & Blacklist):** So khớp thông tin khách hàng với danh sách đen nội bộ và quốc tế.
*   **FR-SYS-05 (Tự động mở tài khoản):** Gọi API Core Banking để tạo CIF, tạo tài khoản và kích hoạt dịch vụ Digital Banking.

### 3.3 Nhóm chức năng Quản trị (Admin Portal)
*   **FR-ADM-01 (Hàng đợi Manual Review):** Danh sách các bộ hồ sơ eKYC bị nghi ngờ hoặc cảnh báo lỗi để Giao dịch viên kiểm tra, xem ảnh so sánh và ra quyết định Duyệt/Từ chối.
*   **FR-ADM-02 (Dashboard & Thống kê):** Thống kê số lượng mở tài khoản thành công, tỷ lệ tự động hóa, thời gian xử lý trung bình và các lỗi eKYC phổ biến nhất.
*   **FR-ADM-03 (Quản lý cấu hình & Blacklist):** Quản lý các ngưỡng điểm tin cậy (threshold) cho OCR và Face Matching; quản lý danh sách đen CCCD.
*   **FR-ADM-04 (Audit Trail):** Ghi nhận nhật ký toàn bộ thao tác của khách hàng và admin để phục vụ công tác thanh tra.

---

## 4. Non-Functional Requirements (Yêu cầu phi chức năng)

### 4.1 Security (Bảo mật - Ưu tiên hàng đầu)
*   **Mã hóa dữ liệu:** Mã hóa toàn bộ dữ liệu cá nhân nhạy cảm (PII) như số CCCD, Họ tên, Ảnh chân dung, Ảnh CCCD bằng thuật toán AES-256 (at-rest) và truyền tải qua HTTPS TLS 1.3 (in-transit).
*   **An toàn thông tin:** Tuân thủ tiêu chuẩn an toàn thông tin ngành ngân hàng (Thông tư 09/2020/TT-NHNN) và các khuyến nghị của OWASP cho Mobile/API.
*   **Mã hóa PIN:** Mã PIN giao dịch phải được mã hóa và lưu trữ trực tiếp trong HSM (Hardware Security Module), tuyệt đối không lưu plaintext hoặc MD5/SHA thông thường.
*   **Bảo vệ quyền riêng tư (Consent):** Thiết lập cơ chế cho phép khách hàng nhấn chọn đồng ý thu thập và xử lý dữ liệu cá nhân theo Nghị định 13/2023/NĐ-CP.

### 4.2 Performance (Hiệu năng)
*   **Thời gian phản hồi API:** Tốc độ phản hồi trung bình của API hệ thống ≤ 1 giây, P95 ≤ 3 giây.
*   **Thời gian xử lý OCR:** Từ khi nhận ảnh đến khi trả kết quả trích xuất ≤ 5 giây.
*   **Thời gian so khớp khuôn mặt:** So khớp sinh trắc học ≤ 3 giây.
*   **Khả năng chịu tải (Scalability):** Hệ thống chịu tải tối thiểu 1,000 giao dịch đồng thời (TPS) và có khả năng scale tự động (Auto-scaling) trên nền tảng Kubernetes khi tải tăng đột biến.

### 4.3 Availability (Tính sẵn sàng)
*   **SLA Uptime:** Hệ thống hoạt động liên tục với tính sẵn sàng đạt tối thiểu **99.9%** (Uptime 24/7/365).
*   **Dự phòng thảm họa (Disaster Recovery):** Kiến trúc Active-Active cho cụm máy chủ Backend và replication database theo thời gian thực. RTO ≤ 4 giờ, RPO ≤ 1 giờ.

---

## 5. Assumptions & Business Rules (Giả định & Quy tắc nghiệp vụ)

### 5.1 Giả định hệ thống (Assumptions)
1.  Khách hàng sử dụng thiết bị di động có camera hoạt động tốt (độ phân giải ≥ 720p) và có kết nối internet ổn định (3G/4G/5G/Wifi).
2.  Hệ thống CSDL Quốc gia về dân cư hoạt động ổn định và phản hồi trong vòng tối đa 5 giây cho mỗi request đối chiếu. Nếu timeout, hệ thống sẽ tự động chuyển sang cơ chế fallback (mở tài khoản tạm với hạn mức thấp và gắn cờ kiểm tra sau).

### 5.2 Quy tắc nghiệp vụ của ngân hàng (Business Rules)
*   **BR-AGE:** Chỉ cho phép khách hàng từ đủ 15 tuổi trở lên (tính theo ngày sinh trên CCCD) đăng ký mở tài khoản.
*   **BR-UNIQUE:** Mỗi số điện thoại và mỗi số CCCD chỉ được liên kết với duy nhất 1 tài khoản/CIF tại ABC Bank.
*   **BR-OTP-LIMIT:** Mã OTP gửi qua SMS chỉ có hiệu lực trong 120 giây. Khách hàng chỉ được yêu cầu gửi lại tối đa 5 lần/ngày. Nhập sai OTP 3 lần liên tiếp sẽ khóa phiên giao dịch trong 30 phút.
*   **BR-IMAGE-LIMIT:** Tối đa 3 lần chụp ảnh CCCD bị lỗi chất lượng (mờ, lóa sáng) trước khi hệ thống tạm ngắt phiên và yêu cầu thực hiện lại từ đầu hoặc ra quầy.
*   **BR-THRESHOLD:** Ngưỡng điểm tin cậy đối với sinh trắc học khuôn mặt:
    *   Điểm Liveness Check (Người thật) ≥ 0.95.
    *   Điểm Face Matching (Trùng khớp ảnh CCCD) ≥ 0.85.
    *   Nếu điểm nằm trong khoảng nghi ngờ [0.70 - 0.85), chuyển hồ sơ sang hàng đợi **Manual Review**. Dưới 0.70 từ chối trực tiếp.
*   **BR-LIMIT-EKYC:** Tài khoản mở qua eKYC tự động sẽ có hạn mức giao dịch tối đa là 100 triệu VNĐ/tháng (theo quy định của Ngân hàng Nhà nước). Để nâng hạn mức, khách hàng phải ra quầy hoặc thực hiện Video Call xác thực nâng cao.

---

## 6. Danh sách User Story (Sinh ra từ phân tích)

*   *As a* Khách hàng mới, *I want to* đăng ký thông tin cá nhân cơ bản và nhận mã OTP SMS trên ứng dụng di động, *so that* tôi có thể bắt đầu hành trình mở tài khoản từ xa một cách nhanh chóng.
*   *As a* Khách hàng, *I want to* chụp ảnh CCCD 2 mặt với khung hướng dẫn tự động, *so that* ảnh chụp của tôi đạt chất lượng cao nhất giúp hệ thống đọc thông tin chính xác.
*   *As a* Khách hàng, *I want to* kiểm tra và điều chỉnh thông tin do OCR trích xuất trước khi gửi đi, *so that* dữ liệu cá nhân lưu trữ tại ngân hàng hoàn toàn chính xác.
*   *As a* Khách hàng, *I want to* thực hiện quét khuôn mặt sinh trắc học (Liveness Check) đơn giản qua camera trước, *so that* tôi có thể chứng minh mình là chủ sở hữu hợp pháp của giấy tờ tùy thân.
*   *As a* Khách hàng hợp lệ, *I want to* nhận được số tài khoản ngân hàng tự động ngay sau khi xác thực thành công, *so that* tôi có thể nạp tiền và bắt đầu giao dịch ngay lập tức.
*   *As a* Giao dịch viên, *I want to* có một hàng đợi duyệt hồ sơ eKYC cảnh báo nghi vấn, *so that* tôi có thể kiểm tra chi tiết các trường thông tin lỗi và đưa ra quyết định phê duyệt kịp thời nhằm đảm bảo an toàn cho ngân hàng.

---

## 7. Danh sách Use Case (Sinh ra từ phân tích)

1.  **UC-01: Đăng ký thông tin & Xác thực OTP** (Actor: Khách hàng, SMS Gateway)
2.  **UC-02: Chụp và Upload ảnh CCCD** (Actor: Khách hàng, eKYC Backend)
3.  **UC-03: Nhận dạng và trích xuất OCR** (Actor: OCR Engine, eKYC Backend)
4.  **UC-04: Xác thực khuôn mặt sinh trắc học** (Actor: Khách hàng, Liveness Detection Engine)
5.  **UC-05: Đối chiếu dữ liệu CSDLQG** (Actor: eKYC Backend, CSDLQG Gateway)
6.  **UC-06: Tự động cấp tài khoản** (Actor: eKYC Backend, Core Banking System)
7.  **UC-07: Duyệt thủ công hồ sơ eKYC** (Actor: Giao dịch viên, Admin Portal)
8.  **UC-08: Xem báo cáo thống kê eKYC** (Actor: Quản trị viên / BGĐ)

---

*— Hết tài liệu Phân tích Nghiệp vụ (Session12_B1) —*
