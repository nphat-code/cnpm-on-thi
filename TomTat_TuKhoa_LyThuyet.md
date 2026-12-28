# TÓM TẮT TỪ KHÓA LÝ THUYẾT TRỌNG TÂM (HỌC CẤP TỐC)

> **Ưu tiên:** Học thuộc **100% Nhóm 1 (10 chủ đề cốt lõi)** — bao phủ ~85–90% khả năng ra thi. Nhóm 2 chỉ cần đọc lướt nhớ từ khóa.

---

## NHÓM 1 — XÁC SUẤT RA CAO NHẤT (HỌC KỸ)

### 1. 4 hoạt động cơ bản & Verification vs Validation *(Câu 16)*
- **4 hoạt động:** Đặc tả (*Specification*) → Thiết kế & Cài đặt (*Design & Implementation*) → Thẩm định (*Validation*) → Tiến hóa (*Evolution*).
- **Verification:** Làm **đúng cách** chưa? (khớp đặc tả/thiết kế).
- **Validation:** Làm **đúng sản phẩm** chưa? (khớp nhu cầu khách hàng).

### 2. Incremental Development (Phát triển tăng dần) *(Câu 10 + Đề 25–26)*
- **Định nghĩa:** Đặc tả, code, test đan xen; bàn giao từng phiên bản tăng dần chạy được.
- **3 lợi ích:** Giảm chi phí khi đổi yêu cầu; nhận phản hồi sớm; bàn giao giá trị sớm.
- **2 vấn đề:** Khó theo dõi tiến độ (thiếu tài liệu); cấu trúc hệ thống dễ xuống cấp nếu không refactor.
- **Khách hàng trong Agile:** Ưu tiên tính năng & phản hồi sớm. Nếu thiếu hợp tác → làm sai nhu cầu, tắc tiến độ, tốn công sửa lại.

### 3. Plan-driven (Waterfall) vs Agile *(Câu 4, 17 + Đề 25–26)*
- **Waterfall (5 bước tuần tự):** Yêu cầu → Thiết kế → Cài đặt & Unit test → Tích hợp & System test → Vận hành & Bảo trì. **Nhược điểm lớn nhất:** Cứng nhắc, rất khó đổi yêu cầu.
- **So sánh:**
  - *Lập kế hoạch:* Plan-driven chi tiết từ đầu | Agile theo vòng lặp ngắn.
  - *Tài liệu:* Plan-driven đầy đủ, chính thức | Agile vừa đủ, ưu tiên phần mềm chạy được.
  - *Đổi yêu cầu:* Plan-driven kém | Agile linh hoạt.
- **Chọn mô hình:**
  - An toàn trọng yếu, cần kiểm định (máy bơm insulin) → **Plan-driven**.
  - Startup, yêu cầu đổi liên tục, cần ra mắt sớm → **Agile/Scrum**.

### 4. Scrum & XP *(Câu 8, 12, 14, 20, 24 + Đề 25–26)*
- **3 vai trò Scrum:**
  - **Product Owner (PO):** Đại diện khách hàng, quản lý & ưu tiên Product Backlog.
  - **Scrum Master (SM):** Hỗ trợ quy trình, gỡ trở ngại (*impediments*).
  - **Developers:** Tự tổ chức, trực tiếp làm & **ước lượng công việc** (vì hiểu rõ kỹ thuật nhất).
- **So sánh XP vs Scrum:**
  - *Trọng tâm:* XP = kỹ thuật code (TDD, CI, Pair) | Scrum = quản lý dự án.
  - *Vòng lặp:* XP = 1–2 tuần | Scrum = 2–4 tuần.
  - *Đổi giữa vòng:* XP = cho phép đổi story **chưa bắt đầu** cùng điểm | Scrum = khóa Sprint Backlog.
- **5 giá trị XP:** **Communication** (*Pair Programming*) — **Simplicity** (*Simple Design*) — **Feedback** (*TDD / CI*) — **Courage** (*Refactoring*) — **Respect** (*Sustainable Pace*).
- **Các thực hành XP hay hỏi lỗi:**
  - *Pair Programming:* Driver (viết code) + Navigator (soi lỗi/thiết kế), đổi vai. Lợi: code ít lỗi, chia sẻ kiến thức. Hạn chế: tốn nhân lực ngắn hạn.
  - *Collective Ownership:* Ai cũng sửa được mọi code (sai → nút cổ chai, bus factor).
  - *Continuous Integration (CI):* Ghép code + test tự động hằng ngày (sai → xung đột lớn).
  - *Sustainable Pace:* Không tăng ca kéo dài (sai → mệt mỏi, nhiều bug).
- **Lập kế hoạch XP (Velocity):** Khách hàng chọn **ưu tiên**, Dev ước lượng **điểm**. Chọn ưu tiên Cao trước sao cho tổng điểm ≤ velocity; đổi giữa vòng chỉ được hoán đổi story **chưa bắt đầu** có điểm tương đương.

### 5. Yêu cầu chức năng (FR) vs Phi chức năng (NFR) *(Câu 13, 25–27)*
- **FR:** Hệ thống **làm gì** (tính năng, nghiệp vụ).
- **NFR:** Hệ thống **tốt thế nào** (ràng buộc chất lượng, quy trình, pháp luật).
- **3 nhóm NFR:**
  - **Product:** Hiệu năng (giây), bảo mật (mã hóa), độ sẵn sàng (uptime), tin cậy, dễ dùng (usability).
  - **Organisational:** Chuẩn code nội bộ, ngôn ngữ/công nghệ, quy trình bàn giao của công ty.
  - **External:** Pháp luật, quy định nhà nước, chuẩn ngành bên ngoài.
- **Viết lại NFR đo lường được:** Thay từ mơ hồ (*"nhanh, đẹp, hiếm lỗi"*) bằng **con số cụ thể** (giây, %, số người đồng thời, số bước thao tác).

### 6. User Requirements vs System Requirements *(Câu 11)*
- **User:** Ngôn ngữ tự nhiên, khái quát; người đọc: khách hàng, quản lý, người dùng cuối.
- **System:** Chi tiết, chặt chẽ, cơ sở hợp đồng/code; người đọc: kỹ sư, dev, tester.

### 7. Requirements Validation (Thẩm định yêu cầu) *(Câu 18)*
- **Mục đích:** Đảm bảo yêu cầu đúng nhu cầu khách hàng, sửa lỗi sớm để giảm chi phí.
- **5 kiểm tra:** **Validity** (hợp lệ) — **Consistency** (nhất quán) — **Completeness** (đầy đủ) — **Realism** (khả thi) — **Verifiability** (kiểm chứng được).
- **3 kỹ thuật:** **Reviews** (rà soát) — **Prototyping** (mẫu thử) — **Test-case generation** (sinh test case).

### 8. Kiến trúc MVC *(Câu 6)*
- **Model:** Dữ liệu + logic nghiệp vụ.
- **View:** Hiển thị giao diện.
- **Controller:** Nhận thao tác người dùng, điều phối Model và chọn View.
- **Ưu:** Tách dữ liệu & UI, dễ bảo trì, 1 Model nhiều View. **Nhược:** Phức tạp thừa với app nhỏ.

### 9. Kiến trúc Layered (Phân lớp) & Repository vs Client–Server *(Câu 3, 15)*
- **Layered:** Xếp lớp, mỗi lớp chỉ gọi lớp ngay dưới. *Ưu:* dễ thay lớp, dễ bảo trì. *Nhược:* khó chia ranh giới, giảm hiệu năng qua nhiều lớp.
  - *4 lớp chuẩn:* 1. UI/Màn hình → 2. Xác thực & phân quyền → 3. Nghiệp vụ ứng dụng → 4. CSDL.
- **Repository:** Dùng chung 1 kho dữ liệu trung tâm (*chọn cho IDE*). *Ưu:* đồng bộ, quản lý tập trung. *Nhược:* điểm lỗi đơn, tắc nghẽn.
- **Client–Server:** Server cung cấp dịch vụ, Client gọi qua mạng (*chọn cho web/app xem phim*). *Ưu:* phân tán, nhiều người dùng. *Nhược:* phụ thuộc mạng.

### 10. Cohesion & Coupling *(Câu 22)*
- **Thiết kế tốt:** **High Cohesion** (1 lớp làm 1 nhiệm vụ rõ ràng) + **Low Coupling** (ít phụ thuộc cứng giữa các lớp).
- **Cách sửa lớp ôm đồm (`OrderManager`):** Tách thành nhiều lớp nhỏ theo trách nhiệm (tăng Cohesion) + dùng **Interface & Dependency Injection** thay vì `new` trực tiếp bên trong (giảm Coupling).

---

## NHÓM 2 — ĐỌC LƯỚT NHỚ TỪ KHÓA (30 GIÂY / CÂU)

- **Pipe & Filter *(Câu 1)*:** Chuỗi Filter nối qua Pipe (batch processing). *Ưu:* dễ tái sử dụng, chạy song song. *Nhược:* không hợp hệ thống tương tác.
- **Kiến trúc tường minh — 3 lợi ích *(Câu 2)*:** Giao tiếp stakeholder; Phân tích NFR sớm; Tái sử dụng quy mô lớn.
- **4+1 View *(Câu 9)*:** Logical (*Class, State*) — Process (*Sequence, Activity*) — Development (*Component, Package*) — Physical (*Deployment*) — +1 Scenarios (*Use Case*).
- **NFR → Kiến trúc *(Câu 19)*:** Performance (gom thành phần lớn) — Security (phân lớp, dữ liệu quý ở trong cùng) — Availability (dự phòng/failover) — Maintainability (chia nhỏ độc lập). *Xung đột:* Performance vs Maintainability.
- **Interviewing vs Ethnography *(Câu 5)*:** Phỏng vấn (hỏi trực tiếp) vs Quan sát thực địa (dùng khi cần phát hiện **yêu cầu ngầm** từ thói quen làm việc).
- **Stakeholder *(Câu 7)*:** 4 loại (End-user, Customer, Dev/Manager, Regulator). 4 vấn đề thu thập: không biết mình muốn gì, thuật ngữ chuyên ngành, mâu thuẫn giữa stakeholder, chính trị nội bộ/thay đổi liên tục.
- **Quản lý thay đổi yêu cầu *(Câu 21)*:** 3 bước (Phân tích vấn đề → Phân tích tác động & chi phí → Triển khai). XP không dùng quy trình nặng nề mà đổi trực tiếp qua User Story.
- **Đặc tả Use Case *(Câu 23)*:** Tên, Actor, Mô tả, Tiền điều kiện, Hậu điều kiện, Luồng chính, Luồng ngoại lệ.

