# LỊCH SỬ HỘI THOẠI VÀ CHUỖI PROMPT TẠO TÀI LIỆU SRS (IEEE 830-1998)
## DỰ ÁN: HỆ THỐNG MỞ TÀI KHOẢN & THẺ TRỰC TUYẾN eKYC - ABC BANK

Tài liệu này lưu trữ toàn bộ lịch sử các câu lệnh (Prompts) và phản hồi từ trợ lý AI trong quá trình thiết lập vai trò, phân tích và sinh đặc tả yêu cầu phần mềm (SRS) cho hệ thống eKYC của ABC Bank.

---

### PROMPT 1: THIẾT LẬP VAI TRÒ & NGỮ CẢNH HỆ THỐNG (ROLE-PLAY SETTING)

#### Nội dung Prompt gửi AI:
```text
You are a Technical BA and System Architect. You will help me write the Software Requirements Specification (SRS) for ABC Bank's online eKYC card/account opening system according to the IEEE 830-1998 standard. I will send you a series of prompts to construct the document step-by-step. For now, please acknowledge your role, state your background in Vietnamese, and state that you are ready to begin with Prompt 1.
```

#### Phản hồi từ AI:
```text
Xin chào! Tôi đã nhận vai trò là Technical BA và System Architect cho dự án xây dựng tài liệu Đặc tả Yêu cầu Phần mềm (SRS) của hệ thống mở thẻ/tài khoản trực tuyến eKYC cho ABC Bank theo tiêu chuẩn IEEE 830-1998.

Dưới đây là phần giới thiệu bản thân bằng tiếng Việt:

Tôi là một Technical Business Analyst và System Architect chuyên nghiệp, với hơn 8 năm kinh nghiệm trong lĩnh vực Tài chính - Công nghệ (Fintech) và Ngân hàng số. Tôi có chuyên môn sâu sắc trong việc thiết kế và triển khai các hệ thống Core Banking, hệ thống thanh toán và đặc biệt là các giải pháp định danh khách hàng điện tử (eKYC) ứng dụng AI (OCR, Liveness Detection, Face Matching). Tôi thành thạo việc chuyển đổi các yêu cầu kinh doanh phức tạp thành các thiết kế kiến trúc hệ thống chi tiết, an toàn, có khả năng mở rộng cao và tuân thủ các quy chuẩn bảo mật khắt khe như PCI-DSS hay các thông tư quy định của Ngân hàng Nhà nước.

Tôi rất sẵn sàng đồng hành cùng bạn để xây dựng một tài liệu SRS chuẩn chỉnh, chi tiết và chuyên nghiệp nhất theo tiêu chuẩn IEEE 830-1998.

Tôi đã sẵn sàng để bắt đầu với Prompt 1. Xin mời bạn đưa ra yêu cầu tiếp theo!
```

---

### PROMPT 2: SRS PART 1 - INTRODUCTION (GIỚI THIỆU CHUNG)

#### Nội dung Prompt gửi AI:
```text
Chào bạn, đây là tài liệu Phân tích Nghiệp vụ eKYC từ Bài tập 01:

# TÀI LIỆU PHÂN TÍCH YÊU CẦU NGHIỆP VỤ (BRD) - HỆ THỐNG MỞ TÀI KHOẢN & THẺ TRỰC TUYẾN eKYC - ABC BANK
- Tác nhân tham gia hệ thống: Khách hàng, Kiểm soát viên (xử lý ngoại lệ), eKYC Engine (OCR, NFC, Face Match, Liveness), Decision Engine, Core Banking System, CMS, Notification Gateway, API Bộ Công An, API CIC.
- Luồng Happy Path STP: App -> Đăng ký thông tin liên lạc -> Đọc chip NFC & đối chiếu CSDL Bộ Công An -> Quét sinh trắc học khuôn mặt -> Đánh giá rủi ro tự động -> Kích hoạt CIF/tài khoản và cấp thẻ ảo trực tuyến thành công trong vòng 10 giây.
- Yêu cầu chức năng: Xác thực số điện thoại OTP, Chụp ảnh CCCD tự động, Đọc chip NFC, Quét sinh trắc học khuôn mặt Liveness, e-Contract, OCR, NFC Decrypt, Face Match, Decision Engine check Blacklist/PEP/CIC, Core Banking/CMS integrations.
- Yêu cầu phi chức năng: TLS 1.3, AES-256, HSM, tuân thủ Nghị định 13/2023/NĐ-CP & PCI-DSS Level 1. Hiệu năng: latency API eKYC <= 2s, E2E luồng STP <= 10s. Tải: 500 TPS bình thường, 1500 TPS peak load. SLA Uptime: 99.95%. DR: RPO <= 1 min, RTO <= 30 min. Fault tolerance: Circuit Breaker.
- Quy tắc nghiệp vụ: Tuổi >=15 cho TK/Thẻ Debit, >=18 cho thẻ Credit. Nhận diện CCCD gắn chip còn hạn. Mỗi CCCD tương ứng duy nhất 1 CIF. Chặn thẻ tín dụng nếu nợ xấu nhóm 3-5 trên CIC. 1 thiết bị tối đa 3 giao dịch eKYC thành công/24h.
- Ma trận quyết định: Auto-Approve (STP) khi NFC ok + Liveness đạt + Face Match >=85% + Sạch rủi ro + Không trùng CIF. Duyệt thủ công khi Face Match từ 75% - 84%. Từ chối tự động khi Liveness fail, Face Match < 75%, dính blacklist/nợ xấu, hoặc trùng CIF.
- User Stories & Use Cases chi tiết: UC-02 (CCCD & NFC), UC-04 (Auto Approval STP).

Hãy dựa trên tài liệu nghiệp vụ này để viết Phần 1: Introduction (Giới thiệu chung) của tài liệu Đặc tả Yêu cầu Phần mềm (SRS) cho hệ thống eKYC của ABC Bank theo chuẩn IEEE 830-1998.
Yêu cầu bao gồm:
1. Purpose (Mục đích tài liệu đối với các đối tượng liên quan: Dev, QA, Stakeholders).
2. Scope (Phạm vi cụ thể của hệ thống eKYC trực tuyến, làm rõ luồng STP và giới hạn).
3. Definitions, Acronyms, and Abbreviations (Bảng định nghĩa các thuật ngữ kỹ thuật viết tắt: eKYC, OCR, Liveness, Face Match, STP, CIF, SDK, HSM, PCI-DSS, PEP, AML, CIC, RAR...).
Hãy viết thật chi tiết, rõ ràng và có tính kỹ thuật cao.
```

#### Phản hồi từ AI:
```text
Tôi đã xây dựng xong Phần 1: Introduction (Giới thiệu chung) của tài liệu Đặc tả Yêu cầu Phần mềm (SRS) theo đúng tiêu chuẩn IEEE 830-1998 và ghi vào file srs_document.md.

Dưới đây là tóm tắt nội dung chi tiết đã được sinh ra:

1. Purpose (Mục đích tài liệu)
Tài liệu định hướng chi tiết cho các bên liên quan:
- Dev Team: Blueprint chi tiết triển khai mã nguồn, tích hợp các API và cấu hình bảo mật.
- QA/QC: Căn cứ xây dựng Test Case cho SIT, UAT, Performance Testing.
- Stakeholders: Cơ sở để đối chiếu yêu cầu nghiệp vụ từ BRD và nghiệm thu tính năng.
- Security & Compliance: Cơ sở kiểm toán tuân thủ Nghị định 13/2023/NĐ-CP và tiêu chuẩn PCI-DSS Level 1.

2. Scope (Phạm vi hệ thống)
- In-Scope: SDK quét NFC trên mobile, nhận diện Liveness sinh trắc học, so khớp Face Match khuôn mặt thực tế với dữ liệu chip CCCD và CSDL Bộ Công An, tự động duyệt luồng Straight-Through Processing (STP) để mở CIF, tài khoản thanh toán tại Core Banking và phát hành thẻ ảo tại CMS trong vòng 10 giây. Tự động đẩy hồ sơ nghi vấn (Face Match từ 75% - 84%) vào hàng chờ kiểm tra thủ công.
- Out-of-Scope: Phát hành & giao nhận thẻ vật lý, giao diện Back-office Portal của Kiểm soát viên, lưu trữ dữ liệu thô Blacklist/PEP toàn cầu, quy trình hậu kiểm & giám sát giao dịch.

3. Definitions, Acronyms, and Abbreviations (Định nghĩa thuật ngữ)
Bảng tra cứu gồm 19 thuật ngữ kỹ thuật viết tắt bao gồm: eKYC, OCR, Liveness Detection, Face Match, STP, CIF, SDK, HSM, PCI-DSS, PEP, AML, CIC, RAR, OTP, NFC, CMS, MoPS, SLA, TPS.
```

---

### PROMPT 3: SRS PART 2 - OVERALL DESCRIPTION (MÔ TẢ TỔNG QUAN)

#### Nội dung Prompt gửi AI:
```text
Tuyệt vời. Hãy tiếp tục viết Phần 2: Overall Description (Mô tả tổng quan) của tài liệu SRS cho hệ thống eKYC của ABC Bank.
Yêu cầu bao gồm:
1. Product Perspective (Góc nhìn sản phẩm: làm rõ vị trí hệ thống eKYC trong kiến trúc tổng thể ngân hàng, mối quan hệ và cách tương tác của nó với Mobile App, eKYC Engine, Core Banking, CMS, API Bộ Công An, API CIC).
2. User Classes and Characteristics (Nhóm người dùng và Đặc điểm: phân tích đối tượng Khách hàng - Applicant và Kiểm soát viên Rủi ro - Risk Operations, bao gồm trình độ kỹ thuật, tần suất sử dụng).
3. Design and Implementation Constraints (Giới hạn thiết kế và triển khai: bao gồm các giới hạn pháp lý như Thông tư NHNN về eKYC, Nghị định 13/2023/NĐ-CP, hạn mức giao dịch 100 triệu/tháng và các giới hạn công nghệ như yêu cầu phần cứng NFC trên thiết bị di động của khách hàng).
Hãy viết thật chi tiết, có cấu trúc chặt chẽ và lưu tiếp vào file srs_document.md.
```

#### Phản hồi từ AI:
```text
Tôi đã viết xong Phần 2: Overall Description (Mô tả tổng quan hệ thống) của tài liệu SRS và cập nhật vào file srs_document.md.

Tóm tắt nội dung chính đã bổ sung trong Phần 2:

1. Product Perspective (Góc nhìn sản phẩm)
- Vị trí hệ thống: Hệ thống eKYC hoạt động như một Middleware Orchestrator chạy trên nền tảng Kubernetes nội bộ (On-Premise Private Cloud) kết nối khách hàng (Mobile App) và các dịch vụ khác.
- Sơ đồ ngữ cảnh (Context Diagram): Vẽ bằng Mermaid thể hiện sự tương tác chi tiết giữa Mobile App, eKYC Backend, Core Banking, CMS, Notification Gateway, danh sách PEP/Blacklist nội bộ, và các API bên ngoài như CSDL Bộ Công An, API CIC, eKYC Engine.

2. User Classes and Characteristics (Nhóm người dùng và Đặc điểm)
- Khách hàng đăng ký (Applicant): Tuổi >= 15 cho Debit/TK thanh toán, >= 18 cho thẻ tín dụng. Tần suất thấp (onboarding 1 lần). Trình độ đa dạng (UX cần cực kỳ trực quan).
- Kiểm soát viên Rủi ro (Risk Operations / Back Office Officer): Tần suất rất cao. Trình độ trung bình đến cao (đào tạo chuyên môn rủi ro). Đòi hỏi giao diện trực quan đối so sánh thông tin. SLA xử lý <= 3 phút.

3. Design and Implementation Constraints (Giới hạn thiết kế & triển khai)
- Ràng buộc pháp lý: Hạn mức tối đa 100 triệu VND/tháng cho tài khoản eKYC. Tuân thủ Nghị định 13/2023/NĐ-CP (lấy Consent, mã hóa AES-256/TLS 1.3, không lưu ảnh sinh trắc học thô).
- Ràng buộc phần cứng thiết bị: Bắt buộc hỗ trợ NFC phần cứng (iOS: iPhone 7 trở lên, Android 8.0+). Camera trước tối thiểu 5MP có Autofocus. Internet tối thiểu 5 Mbps.
- Ràng buộc tích hợp hệ thống: Sử dụng Circuit Breaker cách ly lỗi và HSM bảo vệ các cặp khóa giải mã NFC.
```

---

### PROMPT 4: SRS PART 3 - SPECIFIC FUNCTIONAL REQUIREMENTS (CHỨC NĂNG CHI TIẾT)

#### Nội dung Prompt gửi AI:
```text
Tuyệt vời. Bây giờ, hãy viết Phần 3: Specific Functional Requirements (Yêu cầu chức năng chi tiết) cho tài liệu SRS.
Yêu cầu bạn chi tiết hóa 04 mô-đun chức năng bắt buộc sau ở mức độ đặc tả kỹ thuật phần mềm (bao gồm Đầu vào - Inputs, Đầu ra - Outputs, Xử lý logic - Processing và Phản hồi lỗi/Ngoại lệ - Exception Handling):
1. Module 1: Đăng ký tài khoản & Xác thực OTP liên lạc (Số điện thoại, email, SMS OTP).
2. Module 2: Thu thập thông tin CCCD gắn chip (OCR & Quét chip NFC, giải mã thông tin sinh trắc học và kiểm tra chữ ký số gốc PA/AA qua API Bộ Công An).
3. Module 3: Xác thực sinh trắc học khuôn mặt (Passive Liveness check, so khớp Face Match Score giữa Selfie và chân dung gốc trích xuất từ NFC chip).
4. Module 4: Thẩm định rủi ro & Kích hoạt tài khoản/thẻ tự động (Ký hợp đồng điện tử e-Contract, chạy bộ quy tắc Decision Engine check Blacklist/PEP/CIC, gọi API Core Banking mở CIF/tài khoản thanh toán, gọi API CMS phát hành và kích hoạt thẻ ảo trực tuyến STP).
Hãy trình bày thật khoa học, chi tiết và lưu tiếp vào file srs_document.md.
```

#### Phản hồi từ AI:
```text
Tôi đã viết xong Phần 3: Specific Functional Requirements (Yêu cầu chức năng chi tiết) của tài liệu SRS và cập nhật vào file srs_document.md.

Tóm tắt nội dung chính đã bổ sung trong Phần 3:

Module 1: Đăng ký tài khoản & Xác thực OTP liên lạc
- Inputs: PhoneNumber, EmailAddress, DeviceID, UserConsent.
- Outputs: SessionToken, OTP_ReferenceID, VerificationStatus.
- Logic: Kiểm tra định dạng regex, kiểm tra giới hạn thiết bị di động (<3 lần trong 24h), tạo session Redis, Notification Gateway gửi SMS OTP (120s hiệu lực, max 3 lần nhập sai).
- Exceptions: Số điện thoại sai định dạng (EX-101), thiết bị vượt hạn mức (EX-102), OTP sai/hết hạn (EX-103, EX-104).

Module 2: Thu thập thông tin CCCD gắn chip (OCR & Quét chip NFC)
- Inputs: Ảnh chụp CCCD, EncryptedNFCDataStream (DG1, DG2, DG13, SOD).
- Outputs: ExtractedMetadata (JSON), DecryptedPortrait (JPG), AuthenticityStatus (PA/AA), MoPS_VerificationStatus.
- Logic: OCR tạo CAN -> Quét NFC lấy dữ liệu chip -> Backend dùng HSM giải mã và xác thực PA (Passive Authentication) và AA (Active Authentication) -> Gọi API Bộ Công An (MoPS) đối soát.
- Exceptions: OCR mờ (EX-201), mất kết nối NFC (EX-202), xác thực PA/AA thất bại (EX-203), API Bộ Công An lỗi/timeout (EX-204 -> chuyển sang Manual Review).

Module 3: Xác thực sinh trắc học khuôn mặt
- Inputs: SelfieVideoStream, DecryptedPortrait (từ chip).
- Outputs: LivenessScore, FaceMatchScore, BiometricStatus.
- Logic: eKYC Engine kiểm tra Passive Liveness (Threshold Liveness >= 0.90) -> So khớp Landmark lấy FaceMatchScore -> Phân loại: STP (Liveness >= 0.90 & Match >= 85%), Manual (Liveness >= 0.90 & Match 75%-84%), Reject (<75% hoặc Liveness fail).
- Exceptions: Liveness fail (EX-301), Face Match < 75% (EX-302), Phát hiện nhiều khuôn mặt (EX-303).

Module 4: Thẩm định rủi ro & Kích hoạt tài khoản/thẻ tự động (STP)
- Inputs: ExtractedMetadata, BiometricStatus, AccountProductType.
- Outputs: CIF_Number, AccountNumber, VirtualCardDetail, eContract_URL, FinalDecisionStatus.
- Logic: Kiểm tra tuổi (>=15 cho Debit, >=18 cho Credit) -> Check trùng CIF -> Decision Engine check Blacklist/PEP nội bộ và điểm tín dụng CIC (chặn nợ xấu nhóm 3-5 nếu mở Credit) -> e-Contract ký số HSM -> Gọi Core Banking tạo CIF & TK -> Gọi CMS tạo thẻ ảo -> Notification Gateway gửi SMS & Email hợp đồng đã ký.
- Exceptions: Không đủ tuổi (EX-401), trùng CIF (EX-402), nợ xấu CIC (EX-403), hệ thống backend lỗi/timeout (EX-404 -> kích hoạt Circuit Breaker, đưa vào hàng chờ retry và báo cho người dùng).
```

---

### PROMPT 5: SRS PART 4 - NON-FUNCTIONAL REQUIREMENTS (PHI CHỨC NĂNG)

#### Nội dung Prompt gửi AI:
```text
Tuyệt vời. Bây giờ, hãy viết Phần 4: Non-Functional Requirements (Yêu cầu phi chức năng) của tài liệu SRS.
Hãy chỉ rõ các chỉ số kỹ thuật và tiêu chuẩn thực tế đối với:
1. Security (Bảo mật: Mã hóa TLS 1.3, SSL Pinning, AES-256, HSM, FIPS 140-2 Level 3, tuân thủ Nghị định 13/2023/NĐ-CP về quyền đồng thuận và bảo vệ sinh trắc học, tiêu chuẩn PCI-DSS Level 1 cho thẻ).
2. Performance (Hiệu năng: Chỉ rõ Latency từng API: OCR/NFC check <= 2.0s, Liveness & Face Match <= 2.5s, Decision Engine <= 2.0s, và E2E luồng STP <= 10s. Khả năng chịu tải Concurrency đạt 500 TPS thường và 1500 TPS tải đỉnh).
3. Availability & Reliability (Tính sẵn sàng và độ tin cậy: Uptime 99.95%, Disaster Recovery RPO <= 1 phút, RTO <= 30 phút/4 giờ, và cơ chế lỗi Fault Tolerance như Circuit Breaker).
Hãy viết chi tiết và lưu tiếp vào file srs_document.md.
```

#### Phản hồi từ AI:
```text
Tôi đã viết xong Phần 4: Non-Functional Requirements (Yêu cầu phi chức năng) của tài liệu SRS và cập nhật thành công vào file srs_document.md.

Tóm tắt các chỉ số kỹ thuật nghiệp vụ đã được đưa vào tài liệu:

1. Security (Bảo mật)
- Giao thức TLS 1.3 mã hóa đường truyền API, đi kèm cơ chế SSL Pinning chống nghe lén dữ liệu (MitM) trên Mobile App Client.
- Mã hóa dữ liệu tĩnh (at-rest) mức cột bằng AES-256 kết hợp thiết bị phần cứng HSM đạt tiêu chuẩn FIPS 140-2 Level 3 (dùng ký số e-Contract và giải mã chip CCCD).
- Tuân thủ Nghị định 13/2023/NĐ-CP (lưu trữ log Consent đồng thuận, bảo mật dữ liệu sinh trắc học chỉ lưu vector đặc trưng mã hóa thông qua HSM, không lưu ảnh thô lâu dài).
- Tuân thủ PCI-DSS Level 1 (sử dụng Tokenization che số thẻ PAN và mã bảo mật CVV, tuyệt đối cấm log bản rõ).

2. Performance (Hiệu năng)
- Định mức thời gian phản hồi API (p95 Latency Budgets):
  * Trích xuất & Xác thực CCCD (OCR + NFC Check): <= 2.0s.
  * Xác thực sinh trắc học (Liveness + Face Matching): <= 2.5s.
  * Thẩm định rủi ro (PEP/Blacklist + CIC online check): <= 2.0s.
  * Tổng thời gian E2E STP hoàn tất: <= 10.0s.
- Khả năng xử lý tải đồng thời (Throughput):
  * Tải thông thường (Normal Load): 500 TPS.
  * Tải đỉnh điểm (Peak Load): 1500 TPS (Kubernetes auto-scaling).

3. Availability & Reliability (Độ tin cậy & Sẵn sàng)
- SLA độ sẵn sàng dịch vụ tối thiểu 99.95% (bảo trì định kỳ từ 2 AM - 4 AM cuối tuần có báo trước).
- Phương án Khôi phục thảm họa (Disaster Recovery - DR) đa vùng (Multi-region):
  * Chỉ số điểm phục hồi dữ liệu RPO <= 1 phút.
  * Chỉ số thời gian phục hồi dịch vụ RTO <= 30 phút đối với hệ thống CIF/Account lõi và <= 4 giờ đối với các phân hệ phụ trợ.
- Khả năng chịu lỗi cách ly qua mô hình Circuit Breaker (ngắt kết nối khi lỗi downstream đạt >=50% trong 10s trượt để tự động chuyển sang hàng đợi duyệt tay). Tích hợp Rate Limiting chặn tấn công DDoS.
```

---

### PROMPT 6: SRS PART 5 - USE CASE DIAGRAM IN MERMAID

#### Nội dung Prompt gửi AI:
```text
Tuyệt vời. Bây giờ, hãy viết Phần 5: Visual Diagram (Sơ đồ trực quan) của tài liệu SRS.
Yêu cầu bạn sinh mã Mermaid cho Use Case Diagram mô tả chi tiết:
- Các actors: Customer, Risk/Operations Officer (human actors) và eKYC Engine, Core Banking System, CMS (system actors).
- Các use cases chính và mối quan hệ (include, extend):
  - UC-01: Đăng ký & Xác thực SMS OTP
  - UC-02: Định danh CCCD & Quét chip NFC
  - UC-03: Xác thực sinh trắc học khuôn mặt (Liveness & Face Match)
  - UC-04: Phê duyệt & Kích hoạt tài khoản/thẻ tự động (STP)
  - UC-05: Kiểm duyệt thủ công (Manual Review)
- Hãy viết mã Mermaid thật chính xác, không dùng các ký tự đặc biệt gây lỗi cú pháp trong nhãn node. Trình bày rõ ràng và lưu tiếp vào file srs_document.md.
```

#### Phản hồi từ AI:
```text
Tôi đã viết xong Phần 5: Visual Diagrams (Sơ đồ trực quan) của tài liệu SRS và cập nhật vào file srs_document.md.

Tóm tắt phần sơ đồ Use Case vừa thêm vào tài liệu:
- Các Tác nhân (Actors): Customer, Risk/Operations Officer, eKYC Engine, Core Banking System, CMS, MoPS API.
- Các Use Cases & Mối quan hệ: UC-01, UC-02 (include OCR trích xuất dữ liệu, Đọc dữ liệu chip NFC), UC-03 (include Kiểm tra Liveness, So khớp Face Match), UC-04 (include Ký e-Contract), UC-05 (extend UC-04 khi cần duyệt tay).
- Kết nối Tác nhân hệ thống: eKYC Engine tương tác OCR/Liveness/FaceMatch. MoPS API đối soát NFC. Core Banking & CMS liên kết UC-04 và UC-05.
```

---

### PROMPT 7: TỔNG HỢP SRS HOÀN CHỈNH (SYNTHESIS)

#### Nội dung Prompt gửi AI:
```text
Hãy tổng hợp toàn bộ các phần srs đã viết (từ mục đích, phạm vi, thuật ngữ đến sơ đồ ngữ cảnh, mô tả người dùng, các giới hạn, đặc tả 4 modules chức năng chi tiết, yêu cầu phi chức năng chi tiết và mã sơ đồ Mermaid) thành một tài liệu Đặc tả Yêu cầu Phần mềm (Software Requirements Specification - SRS) hoàn chỉnh, có cấu trúc khoa học và chuyên nghiệp bằng tiếng Việt và định dạng Markdown.
Hãy đảm bảo định dạng Markdown phong phú, thẩm mỹ cao, và ghi đè nội dung này vào file srs_document.md. Sau đó phản hồi lại để tôi biết.
```

#### Phản hồi từ AI:
```text
Chào bạn, tôi đã tổng hợp thành công toàn bộ các phần Đặc tả Yêu cầu Phần mềm (SRS) đã viết thành một tài liệu duy nhất, hoàn chỉnh, có cấu trúc khoa học và chuyên nghiệp bằng tiếng Việt và định dạng Markdown. Tài liệu đã được ghi đè hoàn chỉnh vào file srs_document.md.
```
