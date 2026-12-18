# ĐÁP ÁN PHẦN I. LÝ THUYẾT — CÔNG NGHỆ PHẦN MỀM

> **Phong cách trình bày:** Kèm nguyên văn đề bài ở trên mỗi câu, đáp án ngắn gọn, trọng tâm, đủ ý.

---

## Câu 1
> **Đề bài:** Trình bày mẫu kiến trúc Pipe and Filter: ý tưởng, khi nào nên sử dụng, 2 ưu điểm và 1 nhược điểm. Áp dụng mẫu này cho chức năng gửi nhắc nợ hằng tháng: hệ thống đọc danh sách hóa đơn, đối chiếu với các khoản đã thanh toán, sau đó in biên nhận cho hóa đơn đã trả và gửi thư nhắc cho hóa đơn quá hạn.

**Trả lời:**
- **Ý tưởng:** Hệ thống gồm chuỗi các bộ xử lý độc lập (**Filter**) nối với nhau qua các đường ống (**Pipe**). Dữ liệu đi qua từng filter để biến đổi; đầu ra của filter trước là đầu vào của filter sau.
- **Khi nào nên sử dụng:** Hệ thống xử lý dữ liệu theo luồng hoặc theo lô (*batch processing*), các bước biến đổi dữ liệu tuần tự và độc lập nhau.
- **2 ưu điểm:**
  1. Dễ hiểu, dễ bảo trì, dễ tái sử dụng hoặc thay thế từng filter.
  2. Dễ mở rộng thêm bước xử lý mới và hỗ trợ thực thi song song giữa các filter.
- **1 nhược điểm:** Không phù hợp với hệ thống tương tác (*interactive*) hoặc cần chia sẻ trạng thái chung; tốn chi phí chuyển đổi định dạng dữ liệu giữa các filter.
- **Áp dụng cho chức năng gửi nhắc nợ hằng tháng:**
  - `Filter 1: Đọc danh sách hóa đơn` → *(Pipe: DS hóa đơn)* → `Filter 2: Đối chiếu với các khoản đã thanh toán`
  - Từ `Filter 2` tách thành 2 nhánh:
    - *(Pipe: Hóa đơn đã trả)* → `Filter 3: In biên nhận`
    - *(Pipe: Hóa đơn quá hạn)* → `Filter 4: Gửi thư nhắc nợ`

---

## Câu 2
> **Đề bài:** Kiến trúc phần mềm (*software architecture*) là gì? Nêu 3 lợi ích của việc thiết kế kiến trúc tường minh (*explicit architecture*).

**Trả lời:**
- **Kiến trúc phần mềm (*Software Architecture*):** Cấu trúc tổng thể của hệ thống, mô tả các thành phần chính, mối quan hệ giữa chúng và cách chúng phối hợp để đáp ứng yêu cầu chức năng và phi chức năng.
- **3 lợi ích của thiết kế kiến trúc tường minh (*Explicit Architecture*):**
  1. **Giao tiếp giữa các stakeholder:** Làm cơ sở thảo luận, thống nhất chung giữa khách hàng, quản lý và đội phát triển.
  2. **Phân tích hệ thống sớm:** Giúp đánh giá khả năng đáp ứng các yêu cầu phi chức năng (hiệu năng, bảo mật, bảo trì...) trước khi lập trình.
  3. **Tái sử dụng quy mô lớn:** Có thể dùng lại cùng một kiến trúc cho nhiều hệ thống có yêu cầu tương tự (*product lines*).

---

## Câu 3
> **Đề bài:** Mẫu kiến trúc phân lớp (*Layered architecture*):
> - **a.** Trình bày ý tưởng chính, khi nào nên sử dụng, 2 ưu điểm và 2 nhược điểm.
> - **b.** Hệ thống đặt lịch khám có các thành phần: màn hình đặt lịch, module xác thực và phân quyền, module kiểm tra trùng lịch, module lập báo cáo lượt khám, hệ quản trị cơ sở dữ liệu. Hãy xếp các thành phần này vào kiến trúc 4 lớp.

**Trả lời:**
### a. Lý thuyết
- **Ý tưởng chính:** Tổ chức hệ thống thành các lớp xếp chồng; mỗi lớp cung cấp dịch vụ cho lớp ngay trên nó và chỉ sử dụng dịch vụ của lớp ngay dưới nó.
- **Khi nào nên sử dụng:** Xây dựng ứng dụng mới trên hạ tầng có sẵn, phân chia công việc cho nhiều nhóm độc lập, hoặc hệ thống yêu cầu bảo mật nhiều mức.
- **2 ưu điểm:**
  1. Dễ thay thế toàn bộ một lớp mà không ảnh hưởng lớp khác (miễn giữ nguyên giao diện lớp).
  2. Dễ quản lý, bảo trì và tái sử dụng từng lớp.
- **2 nhược điểm:**
  1. Khó phân chia ranh giới giữa các lớp một cách rạch ròi.
  2. Hiệu năng có thể giảm do dữ liệu phải đi qua nhiều lớp trung gian.

### b. Xếp thành phần hệ thống đặt lịch khám vào kiến trúc 4 lớp
| Lớp | Tên lớp | Thành phần tương ứng |
| :---: | :--- | :--- |
| **Lớp 1** | Giao diện người dùng (*Presentation / UI*) | Màn hình đặt lịch |
| **Lớp 2** | Quản lý giao diện & Bảo mật (*UI Management / Security*) | Module xác thực và phân quyền |
| **Lớp 3** | Nghiệp vụ ứng dụng (*Application / Business Logic*) | Module kiểm tra trùng lịch; Module lập báo cáo lượt khám |
| **Lớp 4** | Cơ sở dữ liệu (*Database / Infrastructure*) | Hệ quản trị cơ sở dữ liệu |

---

## Câu 4
> **Đề bài:** Trình bày mô hình thác nước (*Waterfall model*): các giai đoạn chính và nhược điểm lớn nhất của mô hình.

**Trả lời:**
- **5 giai đoạn chính** (thực hiện tuần tự, kết thúc giai đoạn trước mới chuyển sang giai đoạn sau):
  1. Phân tích và định nghĩa yêu cầu (*Requirements analysis & definition*).
  2. Thiết kế hệ thống và phần mềm (*System & software design*).
  3. Cài đặt và kiểm thử đơn vị (*Implementation & unit testing*).
  4. Tích hợp và kiểm thử hệ thống (*Integration & system testing*).
  5. Vận hành và bảo trì (*Operation & maintenance*).
- **Nhược điểm lớn nhất:** **Cứng nhắc, rất khó thích ứng khi yêu cầu thay đổi** sau khi quy trình đã bắt đầu (phải đóng băng yêu cầu từ sớm; phát hiện lỗi ở giai đoạn muộn gây tốn kém rất lớn).

---

## Câu 5
> **Đề bài:** Trình bày 2 kỹ thuật khám phá yêu cầu: Interviewing và Ethnography. Khi nào nên dùng Ethnography?

**Trả lời:**
- **Interviewing (Phỏng vấn):** Nhóm phân tích đặt câu hỏi trực tiếp cho stakeholder (phỏng vấn đóng theo câu hỏi chuẩn bị sẵn hoặc phỏng vấn mở để khám phá). Giúp nắm nhanh mục tiêu và yêu cầu tổng quan.
- **Ethnography (Quan sát thực địa):** Nhà phân tích hòa nhập vào môi trường làm việc thực tế, trực tiếp quan sát cách người dùng thực hiện công việc hằng ngày.
- **Khi nào nên dùng Ethnography:**
  - Khi cần phát hiện các **yêu cầu ẩn/ngầm** từ thói quen làm việc thực tế mà người dùng khó diễn đạt bằng lời khi phỏng vấn.
  - Khi hệ thống gắn với quy trình làm việc phức tạp, có nhiều sự phối hợp giữa con người với nhau.

---

## Câu 6
> **Đề bài:** Mẫu kiến trúc MVC (Model–View–Controller):
> - **a.** Trình bày vai trò từng thành phần, khi nào nên sử dụng, ưu điểm và nhược điểm.
> - **b.** Áp dụng MVC cho chức năng mượn sách của hệ thống quản lý thư viện (độc giả tìm sách, xem thông tin sách và gửi yêu cầu mượn): với mỗi thành phần Model, View, Controller, nêu tên ít nhất 2 lớp (*class*) thuộc thành phần đó (ví dụ: lớp `Sach` thuộc Model) và giải thích vai trò của từng lớp; mô tả luồng tương tác giữa ba thành phần khi độc giả gửi một yêu cầu mượn sách.

**Trả lời:**
### a. Lý thuyết
- **Vai trò từng thành phần:**
  - **Model:** Quản lý dữ liệu, trạng thái và logic nghiệp vụ; thông báo cho View khi dữ liệu thay đổi.
  - **View:** Hiển thị dữ liệu từ Model lên giao diện người dùng (một Model có thể có nhiều View).
  - **Controller:** Tiếp nhận thao tác từ người dùng, điều phối cập nhật Model và chọn View phản hồi.
- **Khi nào nên sử dụng:** Hệ thống tương tác có giao diện người dùng (web/desktop), cần nhiều cách hiển thị cho cùng một dữ liệu hoặc giao diện thường xuyên thay đổi.
- **Ưu điểm:** Tách biệt dữ liệu và giao diện → dễ bảo trì, dễ thay đổi UI mà không ảnh hưởng nghiệp vụ; hỗ trợ nhiều View cho cùng Model.
- **Nhược điểm:** Tăng độ phức tạp và lượng mã nguồn không cần thiết đối với các ứng dụng đơn giản.

### b. Áp dụng MVC cho chức năng mượn sách
- **Model:**
  - `Sach`: Lưu thông tin sách (mã, tên, tác giả, số lượng tồn) và cập nhật tình trạng tồn kho.
  - `PhieuMuon`: Lưu thông tin phiếu mượn (độc giả, sách, ngày mượn, hạn trả, trạng thái) và kiểm tra điều kiện mượn.
- **View:**
  - `TimKiemSachView`: Hiển thị thanh tìm kiếm và danh sách sách tìm được.
  - `ChiTietSachView`: Hiển thị thông tin chi tiết sách, nút "Gửi yêu cầu mượn" và thông báo kết quả mượn.
- **Controller:**
  - `TimKiemController`: Nhận từ khóa từ `TimKiemSachView`, gọi `Sach` truy vấn và trả danh sách về View.
  - `MuonSachController`: Nhận yêu cầu mượn từ `ChiTietSachView`, điều phối kiểm tra tồn kho (`Sach`) và tạo phiếu mượn (`PhieuMuon`), sau đó trả kết quả cho View.
- **Luồng tương tác khi độc giả gửi yêu cầu mượn sách:**
  1. Độc giả nhấn nút *"Mượn sách"* trên `ChiTietSachView` (View).
  2. View gửi yêu cầu (mã độc giả, mã sách) tới `MuonSachController` (Controller).
  3. `MuonSachController` gọi `Sach` (Model) kiểm tra số lượng còn, rồi gọi `PhieuMuon` (Model) tạo yêu cầu mượn và cập nhật số lượng tồn.
  4. Model trả kết quả xử lý (thành công/thất bại) về Controller (hoặc thông báo cập nhật cho View).
  5. `ChiTietSachView` cập nhật lại giao diện và hiển thị thông báo kết quả cho độc giả.

---

## Câu 7
> **Đề bài:** Stakeholder của hệ thống là gì? Nêu 4 loại stakeholder và 4 vấn đề thường gặp khi thu thập yêu cầu (*requirements elicitation*).

**Trả lời:**
- **Stakeholder:** Bất kỳ cá nhân, nhóm hoặc tổ chức nào có ảnh hưởng đến hoặc chịu ảnh hưởng trực tiếp/gián tiếp bởi hệ thống.
- **4 loại stakeholder:**
  1. Người dùng cuối (*End-users*).
  2. Khách hàng / Chủ đầu tư (*Customers / Sponsors*).
  3. Đội ngũ phát triển, quản lý dự án (*Developers / Managers*).
  4. Cơ quan quản lý, chuyên gia nghiệp vụ/pháp lý (*Regulators / Domain experts*).
- **4 vấn đề thường gặp khi thu thập yêu cầu (*Requirements Elicitation*):**
  1. Stakeholder không biết rõ mình thực sự muốn gì.
  2. Stakeholder diễn đạt bằng thuật ngữ chuyên ngành gây khó hiểu cho nhóm kỹ thuật.
  3. Các stakeholder khác nhau có yêu cầu mâu thuẫn nhau.
  4. Yếu tố chính trị/nội bộ tổ chức chi phối hoặc yêu cầu thay đổi liên tục trong quá trình phân tích.

---

## Câu 8
> **Đề bài:** Một nhóm áp dụng XP nhưng đang làm việc như sau: (1) mỗi người giữ riêng một module, không ai được sửa code của người khác; (2) chiều thứ Sáu mới ghép code của cả nhóm và thường mất cả buổi để sửa lỗi; (3) hai tuần gần đây cả nhóm làm thêm giờ mỗi ngày để kịp tiến độ. Với mỗi điểm, cho biết nhóm đã làm sai thực hành nào của XP, hậu quả có thể xảy ra và cách khắc phục.

**Trả lời:**

| Tình huống | Thực hành XP làm sai | Hậu quả | Cách khắc phục |
| :--- | :--- | :--- | :--- |
| **(1) Giữ riêng module, không ai được sửa code người khác** | **Collective Code Ownership** (Sở hữu mã nguồn chung) | Tạo nút cổ chai chờ đúng người sửa; rủi ro cao nếu thành viên nghỉ (*bus factor*); ít chia sẻ kiến thức. | Cho phép mọi thành viên sửa bất kỳ phần code nào; áp dụng Coding Standards và Pair Programming. |
| **(2) Chiều thứ Sáu mới ghép code, mất cả buổi sửa lỗi** | **Continuous Integration** (Tích hợp liên tục) | Xung đột code lớn (*integration hell*), mất nhiều thời gian debug, dễ sót lỗi. | Tích hợp code nhiều lần mỗi ngày và chạy bộ test tự động ngay sau mỗi lần tích hợp. |
| **(3) Làm thêm giờ mỗi ngày suốt 2 tuần** | **Sustainable Pace** (Nhịp độ bền vững / tuần 40h) | Mệt mỏi, giảm chất lượng code, phát sinh nhiều bug hơn, kiệt sức (*burnout*). | Giữ giờ làm việc chuẩn; đàm phán giảm phạm vi (*scope*) theo velocity thực tế thay vì tăng ca. |

---

## Câu 9
> **Đề bài:** Trình bày mô hình 4+1 view của kiến trúc phần mềm và loại sơ đồ UML tương ứng với mỗi view.

**Trả lời:**
Mô tả kiến trúc phần mềm từ 4 góc nhìn chính xoay quanh các kịch bản (+1):
1. **Logical View (Logic):** Cấu trúc chức năng của hệ thống dưới dạng lớp/đối tượng. → UML: *Class Diagram, State Diagram*.
2. **Process View (Tiến trình):** Luồng xử lý động, tương tác, tính đồng thời (*concurrency*). → UML: *Sequence Diagram, Activity Diagram*.
3. **Development View (Phát triển):** Cách tổ chức mã nguồn thành module, gói cho lập trình viên. → UML: *Component Diagram, Package Diagram*.
4. **Physical View (Vật lý):** Cách ánh xạ phần mềm lên phần cứng và mạng triển khai. → UML: *Deployment Diagram*.
5. **+1 Scenarios View (Kịch bản):** Liên kết và kiểm chứng 4 view trên qua các ca sử dụng thực tế. → UML: *Use Case Diagram*.

---

## Câu 10
> **Đề bài:** Nêu 3 lợi ích và 2 vấn đề của phương pháp phát triển tăng dần (*Incremental Development*).

**Trả lời:**
- **3 lợi ích:**
  1. Giảm chi phí thích ứng khi yêu cầu thay đổi (ít phải làm lại tài liệu và code).
  2. Dễ nhận phản hồi sớm từ khách hàng qua từng bản tăng dần chạy được.
  3. Bàn giao và đưa phần mềm hữu ích vào sử dụng sớm hơn.
- **2 vấn đề:**
  1. Quy trình khó quan sát/theo dõi tiến độ (do không sinh đủ tài liệu cho mọi bản tăng dần).
  2. Cấu trúc hệ thống dễ bị xuống cấp (*degrade*) khi liên tục thêm tính năng mới nếu không refactor thường xuyên.

---

## Câu 11
> **Đề bài:** Phân biệt yêu cầu người dùng (*user requirements*) và yêu cầu hệ thống (*system requirements*) về người đọc và mức độ chi tiết. Cho yêu cầu người dùng: *"Độc giả có thể gia hạn sách đang mượn"*, hãy viết 3 yêu cầu hệ thống tương ứng.

**Trả lời:**
- **Phân biệt:**
  - **Yêu cầu người dùng (*User requirements*):** Viết bằng ngôn ngữ tự nhiên, mức độ khái quát cao; **người đọc:** khách hàng, người dùng cuối, quản lý.
  - **Yêu cầu hệ thống (*System requirements*):** Mô tả chi tiết, chặt chẽ chức năng, dịch vụ và ràng buộc (cơ sở hợp đồng/cài đặt); **người đọc:** kỹ sư hệ thống, kiến trúc sư, lập trình viên, kiểm thử viên.
- **3 yêu cầu hệ thống tương ứng:**
  1. Hệ thống phải cho phép độc giả gửi yêu cầu gia hạn đối với sách đang ở trạng thái "Đang mượn" và chưa quá hạn trả.
  2. Hệ thống chỉ chấp nhận gia hạn khi sách không có người đặt trước và số lần gia hạn trước đó nhỏ hơn 2 lần.
  3. Khi gia hạn thành công, hệ thống phải tự động cộng thêm 7 ngày vào hạn trả cũ, lưu lịch sử gia hạn và gửi thông báo xác nhận hạn trả mới cho độc giả.

---

## Câu 12
> **Đề bài:** Trình bày thực hành Pair Programming trong XP: cách thực hiện, 2 lợi ích và 1 hạn chế.

**Trả lời:**
- **Cách thực hiện:** Hai lập trình viên làm việc chung trên 1 máy: **Driver** trực tiếp viết code; **Navigator** quan sát, rà soát lỗi, định hướng thiết kế và test case; hai người đổi vai luân phiên.
- **2 lợi ích:**
  1. Nâng cao chất lượng code nhờ review liên tục, phát hiện lỗi và sai sót thiết kế ngay khi viết.
  2. Lan tỏa kiến thức trong nhóm, hỗ trợ quyền sở hữu code chung và giảm phụ thuộc cá nhân.
- **1 hạn chế:** Tốn nguồn lực nhân sự ngắn hạn (2 người cùng làm 1 tác vụ, dễ giảm hiệu quả với tác vụ quá đơn giản) hoặc khó hợp tác nếu tính cách/trình độ chênh lệch lớn.

---

## Câu 13
> **Đề bài:** Phân biệt yêu cầu chức năng (*functional*) và yêu cầu phi chức năng (*non-functional*). Trình bày 3 nhóm yêu cầu phi chức năng: Product, Organisational, External; mỗi nhóm cho 1 ví dụ của hệ thống ngân hàng trực tuyến.

**Trả lời:**
- **Phân biệt:**
  - **Yêu cầu chức năng (*Functional*):** Mô tả hệ thống **làm gì** (dịch vụ, tính năng, phản ứng với đầu vào).
  - **Yêu cầu phi chức năng (*Non-functional*):** Mô tả hệ thống **hoạt động tốt như thế nào** (ràng buộc chất lượng, quy trình phát triển, quy định bên ngoài).
- **3 nhóm yêu cầu phi chức năng** *(ví dụ hệ thống ngân hàng trực tuyến)*:
  1. **Product:** Ràng buộc về đặc tính/hành vi sản phẩm (tốc độ, độ tin cậy, bảo mật, tính dễ dùng).
     - *Ví dụ:* Giao dịch chuyển khoản nội bộ phải hoàn tất trong vòng 2 giây.
  2. **Organisational:** Xuất phát từ chính sách, quy trình, tiêu chuẩn của tổ chức.
     - *Ví dụ:* Mã nguồn phải viết bằng Java và tuân theo quy trình kiểm duyệt bảo mật nội bộ của ngân hàng.
  3. **External:** Xuất phát từ yếu tố bên ngoài (pháp luật, quy định ngành, tương thích hệ thống ngoài).
     - *Ví dụ:* Hệ thống phải tuân thủ quy định của Ngân hàng Nhà nước về xác thực sinh trắc học cho giao dịch trên 10 triệu đồng.

---

## Câu 14
> **Đề bài:** Trình bày 5 giá trị cốt lõi của Extreme Programming (XP). Với mỗi giá trị, nêu một thực hành (*practice*) của XP thể hiện giá trị đó và giải thích ngắn gọn.

**Trả lời:**
1. **Communication (Giao tiếp):** Thể hiện qua **Pair Programming** (hoặc *On-site Customer*) — giúp thành viên trao đổi trực tiếp, liên tục về yêu cầu và thiết kế.
2. **Simplicity (Đơn giản):** Thể hiện qua **Simple Design** — chỉ thiết kế giải pháp đơn giản nhất đáp ứng yêu cầu hiện tại, tránh phức tạp thừa.
3. **Feedback (Phản hồi):** Thể hiện qua **Test-Driven Development (TDD)** (hoặc *Continuous Integration*) — chạy test tự động liên tục để nhận phản hồi tức thì về lỗi.
4. **Courage (Dũng cảm):** Thể hiện qua **Refactoring** — mạnh dạn cải tiến, sửa đổi cấu trúc code xấu nhờ có bộ test tự động bảo vệ.
5. **Respect (Tôn trọng):** Thể hiện qua **Sustainable Pace** (hoặc *Collective Ownership*) — tôn trọng sức khỏe, thời gian và đóng góp của mọi thành viên.

---

## Câu 15
> **Đề bài:** So sánh mẫu kiến trúc Repository và Client–Server (cách tổ chức, ưu điểm, nhược điểm). Chọn mẫu phù hợp cho mỗi hệ thống sau và giải thích:
> - **a.** Môi trường phát triển tích hợp (IDE), trong đó trình soạn thảo, trình biên dịch và bộ sinh mã cùng dùng chung dữ liệu của dự án.
> - **b.** Hệ thống xem phim trực tuyến phục vụ người dùng ở nhiều nơi.

**Trả lời:**
### So sánh
| Tiêu chí | Repository | Client–Server |
| :--- | :--- | :--- |
| **Cách tổ chức** | Các thành phần dùng chung 1 kho dữ liệu trung tâm, không giao tiếp trực tiếp với nhau. | Tách thành các **Server** cung cấp dịch vụ độc lập và các **Client** gọi dịch vụ qua mạng. |
| **Ưu điểm** | Quản lý, sao lưu, bảo mật, đồng bộ dữ liệu tập trung dễ dàng; các thành phần độc lập nhau. | Phân tán tốt, hỗ trợ nhiều người dùng từ xa; dễ thêm/nâng cấp Server mà không ảnh hưởng Client. |
| **Nhược điểm** | Kho dữ liệu là điểm lỗi đơn (*single point of failure*) và dễ tắc nghẽn; khó đổi cấu trúc dữ liệu chung. | Phụ thuộc kết nối mạng; khó quản lý dữ liệu tập trung nếu có nhiều Server độc lập. |

### Chọn mẫu & giải thích
- **a. IDE:** Chọn **Repository**. Vì trình soạn thảo, trình biên dịch, bộ sinh mã đều đọc/ghi trên cùng dữ liệu dự án; kho chung giúp đồng bộ tức thì và dễ tích hợp thêm công cụ.
- **b. Hệ thống xem phim trực tuyến:** Chọn **Client–Server**. Vì người dùng phân tán nhiều nơi truy cập đồng thời qua mạng tới các dịch vụ tập trung (streaming, quản lý phim, tài khoản) trên Server.

---

## Câu 16
> **Đề bài:** Mọi quy trình phần mềm đều gồm 4 hoạt động cơ bản. Hãy nêu tên và mục tiêu của từng hoạt động; phân biệt Verification và Validation.

**Trả lời:**
- **4 hoạt động cơ bản của quy trình phần mềm:**
  1. **Đặc tả phần mềm (*Specification*):** Xác định phần mềm cần làm gì và các ràng buộc vận hành.
  2. **Thiết kế & Cài đặt (*Design & Implementation*):** Xây dựng phần mềm đáp ứng đặc tả.
  3. **Thẩm định phần mềm (*Validation*):** Kiểm tra đảm bảo phần mềm đáp ứng đúng nhu cầu khách hàng.
  4. **Tiến hóa phần mềm (*Evolution*):** Sửa đổi, nâng cấp phần mềm đáp ứng thay đổi thực tế.
- **Phân biệt Verification và Validation:**
  - **Verification** (*"Xây dựng sản phẩm đúng cách chưa?"*): Kiểm tra phần mềm có khớp với **đặc tả/thiết kế** đã đặt ra không.
  - **Validation** (*"Có đang xây dựng đúng sản phẩm cần thiết không?"*): Kiểm tra phần mềm có đáp ứng đúng **nhu cầu thực tế** của khách hàng không.

---

## Câu 17
> **Đề bài:** So sánh phương pháp hướng kế hoạch (*plan-driven*) và phương pháp linh hoạt (*agile*) theo các tiêu chí: cách lập kế hoạch, tài liệu, khả năng đáp ứng thay đổi. Chọn phương pháp phù hợp cho mỗi dự án sau và giải thích:
> - **a.** Phần mềm điều khiển máy bơm insulin, phải được cơ quan quản lý y tế kiểm định trước khi sử dụng.
> - **b.** Ứng dụng di động của một công ty khởi nghiệp, yêu cầu chưa rõ và cần ra mắt sớm để thăm dò thị trường.

**Trả lời:**
### So sánh
| Tiêu chí | Plan-driven (Hướng kế hoạch) | Agile (Linh hoạt) |
| :--- | :--- | :--- |
| **Cách lập kế hoạch** | Lập kế hoạch chi tiết toàn bộ dự án từ đầu. | Lập kế hoạch tăng dần theo từng vòng lặp ngắn, điều chỉnh liên tục. |
| **Tài liệu** | Đầy đủ, chi tiết, chính thức ở từng giai đoạn. | Vừa đủ; ưu tiên phần mềm chạy được hơn tài liệu rườm rà. |
| **Đáp ứng thay đổi** | Kém linh hoạt, phải qua quy trình duyệt thay đổi chặt chẽ. | Linh hoạt, đón nhận và thích ứng nhanh với thay đổi. |

### Chọn phương pháp & giải thích
- **a. Phần mềm điều khiển máy bơm insulin:** Chọn **Plan-driven**. Hệ thống an toàn trọng yếu (*safety-critical*), cần phân tích kỹ từ đầu và bắt buộc có tài liệu đầy đủ để cơ quan y tế kiểm định.
- **b. Ứng dụng di động của startup:** Chọn **Agile**. Yêu cầu chưa rõ, biến động nhanh theo thị trường và cần ra mắt sớm (MVP) để thăm dò người dùng.

---

## Câu 18
> **Đề bài:** Thẩm định yêu cầu (*requirements validation*) nhằm mục đích gì? Nêu 5 loại kiểm tra cần thực hiện trên tài liệu yêu cầu và 3 kỹ thuật thẩm định yêu cầu.

**Trả lời:**
- **Mục đích:** Đảm bảo tài liệu yêu cầu phản ánh đúng hệ thống khách hàng cần, phát hiện và sửa sớm sai sót trước khi thiết kế/code để tránh chi phí sửa lỗi lớn về sau.
- **5 loại kiểm tra:**
  1. **Validity (Hợp lệ):** Chức năng có đáp ứng đúng nhu cầu thực tế không?
  2. **Consistency (Nhất quán):** Có yêu cầu nào mâu thuẫn nhau không?
  3. **Completeness (Đầy đủ):** Đã đủ mọi chức năng và ràng buộc cần thiết chưa?
  4. **Realism (Khả thi):** Có làm được với công nghệ, ngân sách, thời gian hiện có không?
  5. **Verifiability (Kiểm chứng được):** Có thể kiểm thử/đo lường để chứng minh đạt yêu cầu không?
- **3 kỹ thuật thẩm định:**
  1. **Requirements Reviews (Rà soát yêu cầu):** Nhóm reviewer đọc và kiểm tra thủ công tài liệu yêu cầu.
  2. **Prototyping (Tạo mẫu thử):** Xây dựng mẫu chạy thử cho người dùng trải nghiệm để xác nhận yêu cầu.
  3. **Test-case Generation (Sinh ca kiểm thử):** Viết test case từ yêu cầu; nếu không viết được chứng tỏ yêu cầu mơ hồ hoặc không kiểm chứng được.

---

## Câu 19
> **Đề bài:** Yêu cầu phi chức năng ảnh hưởng thế nào đến lựa chọn kiến trúc? Nêu quyết định kiến trúc phù hợp khi hệ thống ưu tiên từng đặc tính sau: hiệu năng (*performance*), bảo mật (*security*), độ sẵn sàng (*availability*), khả năng bảo trì (*maintainability*). Cho một ví dụ về xung đột giữa hai đặc tính.

**Trả lời:**
- **Ảnh hưởng:** Yêu cầu phi chức năng chi phối trực tiếp cấu trúc tổng thể của kiến trúc (cách phân rã thành phần, giao tiếp, phân tán và triển khai).
- **Quyết định kiến trúc theo đặc tính ưu tiên:**
  - **Hiệu năng (*Performance*):** Gom tác vụ quan trọng vào ít thành phần lớn (*coarse-grained*) để giảm chi phí giao tiếp giữa các thành phần/qua mạng.
  - **Bảo mật (*Security*):** Dùng kiến trúc phân lớp (*layered*), đặt dữ liệu quan trọng nhất ở lớp trong cùng được bảo vệ chặt chẽ.
  - **Độ sẵn sàng (*Availability*):** Thiết kế thành phần dự phòng (*redundancy*) và chuyển đổi dự phòng (*failover*) để thay thế/cập nhật không làm gián đoạn hệ thống.
  - **Khả năng bảo trì (*Maintainability*):** Phân rã thành các thành phần nhỏ, độc lập (*fine-grained*), dễ thay thế, tách biệt bên tạo và bên dùng dữ liệu.
- **Ví dụ xung đột:** **Hiệu năng vs Khả năng bảo trì** — chia nhỏ thành nhiều lớp/thành phần độc lập giúp dễ bảo trì nhưng tăng chi phí truyền dữ liệu qua nhiều lớp nên làm giảm hiệu năng.

---

## Câu 20
> **Đề bài:** Nhóm 6 sinh viên làm đồ án đang dùng Scrum nhưng code nhiều lỗi khi tích hợp. Hãy so sánh XP và Scrum (trọng tâm, độ dài vòng lặp, khả năng thay đổi trong vòng lặp) và đề xuất cách kết hợp để khắc phục vấn đề.

**Trả lời:**
### So sánh
| Tiêu chí | XP | Scrum |
| :--- | :--- | :--- |
| **Trọng tâm** | Thực hành kỹ thuật lập trình (TDD, CI, Pair Programming, Refactoring). | Quản lý dự án (vai trò, sự kiện, quản lý Backlog). |
| **Độ dài vòng lặp** | Ngắn hơn, thường **1–2 tuần** (Iteration). | Thường **2–4 tuần** (Sprint). |
| **Thay đổi trong vòng lặp** | Linh hoạt: cho phép đổi story chưa bắt đầu bằng story khác cùng độ lớn. | Không cho phép thay đổi Sprint Backlog khi Sprint đang chạy. |

### Đề xuất kết hợp để khắc phục lỗi tích hợp
Giữ khung quản lý của **Scrum** (Sprint, Daily Standup, Backlog) và bổ sung các thực hành kỹ thuật của **XP**:
- **Continuous Integration (CI) + Test tự động:** Tích hợp code hằng ngày thay vì dồn cuối Sprint.
- **TDD / Unit Test:** Kiểm thử tự động ngay khi viết code để phát hiện lỗi sớm.
- **Pair Programming / Code Review & Coding Standards:** Giảm lỗi logic và xung đột khi ghép code.

---

## Câu 21
> **Đề bài:** Vì sao yêu cầu phần mềm luôn thay đổi (nêu 3 lý do)? Trình bày 3 bước của quy trình quản lý thay đổi yêu cầu. Cách XP xử lý thay đổi yêu cầu khác gì so với quy trình này?

**Trả lời:**
- **3 lý do yêu cầu luôn thay đổi:**
  1. Môi trường kinh doanh, thị trường hoặc quy định pháp luật thay đổi.
  2. Khách hàng hiểu rõ hơn nhu cầu thực tế khi nhìn thấy bản mẫu/sản phẩm tăng dần.
  3. Công nghệ mới xuất hiện hoặc cơ cấu tổ chức của khách hàng thay đổi.
- **3 bước của quy trình quản lý thay đổi yêu cầu:**
  1. **Phân tích vấn đề & đặc tả thay đổi:** Xác minh tính hợp lệ của yêu cầu thay đổi và làm rõ nội dung cần sửa.
  2. **Phân tích tác động & chi phí:** Đánh giá ảnh hưởng đến yêu cầu khác, thiết kế, code, chi phí, tiến độ để quyết định duyệt hay từ chối.
  3. **Triển khai thay đổi:** Cập nhật tài liệu yêu cầu, thiết kế và mã nguồn tương ứng.
- **Khác biệt của XP:** XP không dùng quy trình phê duyệt thay đổi hình thức, nặng nề; thay vào đó khách hàng trực tiếp (*On-site Customer*) thêm/sửa/sắp xếp lại ưu tiên các **User Story** cho vòng lặp kế tiếp (hoặc hoán đổi story chưa làm trong vòng lặp hiện tại).

---

## Câu 22
> **Đề bài:** Độ kết dính và độ phụ thuộc trong thiết kế:
> - **a.** Cohesion và Coupling là gì? Một thiết kế tốt cần đạt mức nào ở mỗi tiêu chí, vì sao?
> - **b.** Lớp `OrderManager` có các phương thức `calculateTotal()`, `saveToDatabase()`, `sendEmail()`, `printInvoice()` và tự khởi tạo trực tiếp đối tượng `MySQLConnection`, `SmtpClient` bên trong. Nhận xét thiết kế này về cohesion và coupling, sau đó đề xuất cách thiết kế lại.

**Trả lời:**
### a. Lý thuyết
- **Cohesion (Độ kết dính):** Mức độ gắn kết của các thành phần bên trong một module/lớp cùng phục vụ một nhiệm vụ duy nhất.
- **Coupling (Độ phụ thuộc):** Mức độ phụ thuộc lẫn nhau giữa các module/lớp khác nhau.
- **Thiết kế tốt cần đạt:** **High Cohesion (Kết dính cao)** và **Low Coupling (Phụ thuộc thấp)**.
  - *Vì:* Mỗi lớp tập trung 1 trách nhiệm rõ ràng nên dễ hiểu, dễ tái sử dụng; thay đổi ở một lớp ít ảnh hưởng dây chuyền sang lớp khác, dễ bảo trì và kiểm thử.

### b. Nhận xét `OrderManager` & Thiết kế lại
- **Nhận xét:**
  - *Low Cohesion:* Ôm đồm quá nhiều trách nhiệm khác nhau (tính tiền, lưu DB, gửi email, in hóa đơn) → vi phạm nguyên lý Single Responsibility (SRP).
  - *High Coupling:* Tự khởi tạo trực tiếp `MySQLConnection` và `SmtpClient` bên trong → phụ thuộc cứng vào cài đặt cụ thể, khó thay thế công nghệ hoặc viết unit test (mock).
- **Đề xuất thiết kế lại:**
  - Tách thành các lớp riêng theo trách nhiệm (tăng Cohesion): `OrderCalculator` (tính tổng), `OrderRepository` (lưu DB), `EmailService` (gửi email), `InvoicePrinter` (in hóa đơn); `OrderService` chỉ điều phối.
  - Dùng **Interface + Dependency Injection** (giảm Coupling): Định nghĩa interface (`IDatabaseConnection`/`IOrderRepository`, `IEmailSender`) và truyền (*inject*) qua constructor thay vì `new` trực tiếp bên trong.

---

## Câu 23
> **Đề bài:** Đặc tả use case (*use case description*) thường gồm những mục nào? Viết đặc tả cho use case *"Hủy lịch hẹn"* của ứng dụng đặt lịch cắt tóc, biết rằng khách chỉ được hủy trước giờ hẹn ít nhất 2 giờ.

**Trả lời:**
- **Các mục thường có:** Tên Use Case, Actor (chính/phụ), Mô tả ngắn, Tiền điều kiện (*Pre-conditions*), Hậu điều kiện (*Post-conditions*), Luồng chính (*Main flow*), Luồng thay thế/ngoại lệ (*Alternative/Exception flows*).
- **Đặc tả Use Case *"Hủy lịch hẹn"*** (ứng dụng đặt lịch cắt tóc):
  - **Tên Use Case:** Hủy lịch hẹn
  - **Actor chính:** Khách hàng
  - **Mô tả:** Khách hàng hủy lịch hẹn cắt tóc đã đặt trước giờ hẹn ít nhất 2 giờ.
  - **Tiền điều kiện:** Khách hàng đã đăng nhập và có lịch hẹn ở trạng thái *"Đã xác nhận"*.
  - **Hậu điều kiện:** Lịch hẹn chuyển sang *"Đã hủy"*, khung giờ của thợ được giải phóng và gửi thông báo xác nhận.
  - **Luồng chính:**
    1. Khách hàng mở danh sách lịch hẹn và chọn lịch muốn hủy.
    2. Khách hàng nhấn *"Hủy lịch hẹn"*.
    3. Hệ thống kiểm tra thời gian hiện tại còn cách giờ hẹn ≥ 2 giờ.
    4. Hệ thống hiển thị hộp thoại xác nhận hủy.
    5. Khách hàng xác nhận hủy.
    6. Hệ thống cập nhật trạng thái thành *"Đã hủy"*, giải phóng khung giờ và thông báo hủy thành công.
  - **Luồng ngoại lệ:**
    - *3a. Còn dưới 2 giờ trước giờ hẹn:* Hệ thống từ chối hủy và thông báo *"Chỉ được hủy trước giờ hẹn ít nhất 2 giờ"*, kết thúc use case.
    - *5a. Khách hàng hủy thao tác:* Hệ thống đóng hộp thoại, giữ nguyên lịch hẹn.

---

## Câu 24
> **Đề bài:** Một nhóm XP xây dựng phần mềm thư viện với vòng lặp (*iteration*) 2 tuần. Ở vòng lặp trước, nhóm hoàn thành được 20 điểm (`velocity = 20`). Các user story còn lại:
>
> | Mã | User story | Ưu tiên | Điểm |
> | :--- | :--- | :---: | :---: |
> | S1 | Đăng nhập | Cao | 3 |
> | S2 | Tìm kiếm sách | Cao | 5 |
> | S3 | Gửi yêu cầu mượn sách | Cao | 8 |
> | S4 | Gia hạn sách | Trung bình | 5 |
> | S5 | Đánh giá sách | Thấp | 3 |
> | S6 | Thống kê lượt mượn | Trung bình | 8 |
>
> - **a.** Trong XP, ai quyết định độ ưu tiên và ai ước lượng độ lớn của user story? Viết lại S2 theo mẫu user story chuẩn, kèm 2 tiêu chí chấp nhận (*acceptance criteria*).
> - **b.** Chọn các story cho vòng lặp sắp tới và giải thích.
> - **c.** Giữa vòng lặp, S1 đã xong, S3 đang làm, các story còn lại chưa bắt đầu. Khách hàng muốn thêm ngay story S7 *"Đặt trước sách"* (ưu tiên cao, 5 điểm). Nhóm nên xử lý thế nào theo XP?

**Trả lời:**
### a. Vai trò & Viết lại User Story S2
- **Quyết định độ ưu tiên:** Khách hàng (*Customer*).
- **Ước lượng độ lớn (điểm):** Đội phát triển (*Developers*).
- **User Story S2 chuẩn:**
  > *Là một* độc giả, *tôi muốn* tìm kiếm sách theo tên sách hoặc tác giả *để* nhanh chóng biết sách cần tìm có sẵn trong thư viện hay không.
- **2 tiêu chí chấp nhận (*Acceptance Criteria*):**
  1. Khi nhập từ khóa hợp lệ, hệ thống trả về danh sách sách khớp từ khóa kèm tình trạng (còn/hết) trong vòng 2 giây.
  2. Khi không có sách khớp từ khóa, hệ thống hiển thị thông báo *"Không tìm thấy sách phù hợp"* và không phát sinh lỗi.

### b. Chọn story cho vòng lặp sắp tới (`velocity = 20`)
- Chọn toàn bộ story ưu tiên **Cao**: `S1 (3) + S2 (5) + S3 (8) = 16 điểm`.
- Còn dư `20 - 16 = 4 điểm`. Hai story mức **Trung bình** là `S4 (5)` và `S6 (8)` đều vượt 4 điểm nên không vừa; chọn thêm `S5 (Thấp, 3 điểm)`.
- **Kết quả chọn:** **S1, S2, S3, S5** (tổng **19 điểm** ≤ 20).

### c. Xử lý khi khách hàng muốn thêm S7 (*Cao, 5 điểm*) giữa vòng lặp
- **Nguyên tắc XP:** Cho phép thay đổi trong vòng lặp bằng cách hoán đổi story **chưa bắt đầu** có độ lớn tương đương để tổng điểm không vượt quá `velocity = 20` (không bỏ dở story đang làm, không tăng ca).
- **Cách xử lý:** `S1 (3)` đã xong, `S3 (8)` đang làm; còn `S2 (5)` và `S5 (3)` chưa bắt đầu. Nhóm đề xuất khách hàng **hoán đổi S2 (5 điểm) lấy S7 (5 điểm)** (đẩy S2 sang vòng lặp sau) để tổng điểm giữ nguyên 19 ≤ 20; nếu khách hàng không muốn bỏ S2 thì xếp S7 vào đầu vòng lặp tiếp theo.
