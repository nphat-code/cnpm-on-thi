# CÂU HỎI ÔN TẬP SỐ 2 — MÔN CÔNG NGHỆ PHẦN MỀM

---

## PHẦN I. LÝ THUYẾT

### Câu 1
Trình bày mẫu kiến trúc **Pipe and Filter**: ý tưởng, khi nào nên sử dụng, 2 ưu điểm và 1 nhược điểm. Áp dụng mẫu này cho chức năng gửi nhắc nợ hằng tháng: hệ thống đọc danh sách hóa đơn, đối chiếu với các khoản đã thanh toán, sau đó in biên nhận cho hóa đơn đã trả và gửi thư nhắc cho hóa đơn quá hạn.

### Câu 2
Kiến trúc phần mềm (*software architecture*) là gì? Nêu 3 lợi ích của việc thiết kế kiến trúc tường minh (*explicit architecture*).

### Câu 3
Mẫu kiến trúc phân lớp (*Layered architecture*):
- **a.** Trình bày ý tưởng chính, khi nào nên sử dụng, 2 ưu điểm và 2 nhược điểm.
- **b.** Hệ thống đặt lịch khám có các thành phần: màn hình đặt lịch, module xác thực và phân quyền, module kiểm tra trùng lịch, module lập báo cáo lượt khám, hệ quản trị cơ sở dữ liệu. Hãy xếp các thành phần này vào kiến trúc 4 lớp.

### Câu 4
Trình bày mô hình thác nước (*Waterfall model*): các giai đoạn chính và nhược điểm lớn nhất của mô hình.

### Câu 5
Trình bày 2 kỹ thuật khám phá yêu cầu: **Interviewing** và **Ethnography**. Khi nào nên dùng Ethnography?

### Câu 6
Mẫu kiến trúc **MVC (Model–View–Controller)**:
- **a.** Trình bày vai trò từng thành phần, khi nào nên sử dụng, ưu điểm và nhược điểm.
- **b.** Áp dụng MVC cho chức năng mượn sách của hệ thống quản lý thư viện (độc giả tìm sách, xem thông tin sách và gửi yêu cầu mượn): với mỗi thành phần Model, View, Controller, nêu tên ít nhất 2 lớp (*class*) thuộc thành phần đó (ví dụ: lớp `Sach` thuộc Model) và giải thích vai trò của từng lớp; mô tả luồng tương tác giữa ba thành phần khi độc giả gửi một yêu cầu mượn sách.

### Câu 7
**Stakeholder** của hệ thống là gì? Nêu 4 loại stakeholder và 4 vấn đề thường gặp khi thu thập yêu cầu (*requirements elicitation*).

### Câu 8
Một nhóm áp dụng **XP** nhưng đang làm việc như sau:
1. Mỗi người giữ riêng một module, không ai được sửa code của người khác;
2. Chiều thứ Sáu mới ghép code của cả nhóm và thường mất cả buổi để sửa lỗi;
3. Hai tuần gần đây cả nhóm làm thêm giờ mỗi ngày để kịp tiến độ.

Với mỗi điểm, cho biết nhóm đã làm sai thực hành nào của XP, hậu quả có thể xảy ra và cách khắc phục.

### Câu 9
Trình bày mô hình **4+1 view** của kiến trúc phần mềm và loại sơ đồ UML tương ứng với mỗi view.

### Câu 10
Nêu 3 lợi ích và 2 vấn đề của phương pháp phát triển tăng dần (*Incremental Development*).

### Câu 11
Phân biệt yêu cầu người dùng (*user requirements*) và yêu cầu hệ thống (*system requirements*) về người đọc và mức độ chi tiết. Cho yêu cầu người dùng: *"Độc giả có thể gia hạn sách đang mượn"*, hãy viết 3 yêu cầu hệ thống tương ứng.

### Câu 12
Trình bày thực hành **Pair Programming** trong XP: cách thực hiện, 2 lợi ích và 1 hạn chế.

### Câu 13
Phân biệt yêu cầu chức năng (*functional*) và yêu cầu phi chức năng (*non-functional*). Trình bày 3 nhóm yêu cầu phi chức năng: **Product**, **Organisational**, **External**; mỗi nhóm cho 1 ví dụ của hệ thống ngân hàng trực tuyến.

### Câu 14
Trình bày 5 giá trị cốt lõi của **Extreme Programming (XP)**. Với mỗi giá trị, nêu một thực hành (*practice*) của XP thể hiện giá trị đó và giải thích ngắn gọn.

### Câu 15
So sánh mẫu kiến trúc **Repository** và **Client–Server** (cách tổ chức, ưu điểm, nhược điểm). Chọn mẫu phù hợp cho mỗi hệ thống sau và giải thích:
- **a.** Môi trường phát triển tích hợp (IDE), trong đó trình soạn thảo, trình biên dịch và bộ sinh mã cùng dùng chung dữ liệu của dự án.
- **b.** Hệ thống xem phim trực tuyến phục vụ người dùng ở nhiều nơi.

### Câu 16
Mọi quy trình phần mềm đều gồm 4 hoạt động cơ bản. Hãy nêu tên và mục tiêu của từng hoạt động; phân biệt **Verification** và **Validation**.

### Câu 17
So sánh phương pháp hướng kế hoạch (*plan-driven*) và phương pháp linh hoạt (*agile*) theo các tiêu chí: cách lập kế hoạch, tài liệu, khả năng đáp ứng thay đổi. Chọn phương pháp phù hợp cho mỗi dự án sau và giải thích:
- **a.** Phần mềm điều khiển máy bơm insulin, phải được cơ quan quản lý y tế kiểm định trước khi sử dụng.
- **b.** Ứng dụng di động của một công ty khởi nghiệp, yêu cầu chưa rõ và cần ra mắt sớm để thăm dò thị trường.

### Câu 18
Thẩm định yêu cầu (*requirements validation*) nhằm mục đích gì? Nêu 5 loại kiểm tra cần thực hiện trên tài liệu yêu cầu và 3 kỹ thuật thẩm định yêu cầu.

### Câu 19
Yêu cầu phi chức năng ảnh hưởng thế nào đến lựa chọn kiến trúc? Nêu quyết định kiến trúc phù hợp khi hệ thống ưu tiên từng đặc tính sau: hiệu năng (*performance*), bảo mật (*security*), độ sẵn sàng (*availability*), khả năng bảo trì (*maintainability*). Cho một ví dụ về xung đột giữa hai đặc tính.

### Câu 20
Nhóm 6 sinh viên làm đồ án đang dùng **Scrum** nhưng code nhiều lỗi khi tích hợp. Hãy so sánh **XP** và **Scrum** (trọng tâm, độ dài vòng lặp, khả năng thay đổi trong vòng lặp) và đề xuất cách kết hợp để khắc phục vấn đề.

### Câu 21
Vì sao yêu cầu phần mềm luôn thay đổi (nêu 3 lý do)? Trình bày 3 bước của quy trình quản lý thay đổi yêu cầu. Cách XP xử lý thay đổi yêu cầu khác gì so với quy trình này?

### Câu 22
Độ kết dính và độ phụ thuộc trong thiết kế:
- **a.** **Cohesion** và **Coupling** là gì? Một thiết kế tốt cần đạt mức nào ở mỗi tiêu chí, vì sao?
- **b.** Lớp `OrderManager` có các phương thức `calculateTotal()`, `saveToDatabase()`, `sendEmail()`, `printInvoice()` và tự khởi tạo trực tiếp đối tượng `MySQLConnection`, `SmtpClient` bên trong. Nhận xét thiết kế này về cohesion và coupling, sau đó đề xuất cách thiết kế lại.

### Câu 23
Đặc tả use case (*use case description*) thường gồm những mục nào? Viết đặc tả cho use case *"Hủy lịch hẹn"* của ứng dụng đặt lịch cắt tóc, biết rằng khách chỉ được hủy trước giờ hẹn ít nhất 2 giờ.

### Câu 24
Một nhóm XP xây dựng phần mềm thư viện với vòng lặp (*iteration*) 2 tuần. Ở vòng lặp trước, nhóm hoàn thành được 20 điểm (`velocity = 20`). Các user story còn lại:

| Mã | User story | Ưu tiên | Điểm |
| :--- | :--- | :---: | :---: |
| S1 | Đăng nhập | Cao | 3 |
| S2 | Tìm kiếm sách | Cao | 5 |
| S3 | Gửi yêu cầu mượn sách | Cao | 8 |
| S4 | Gia hạn sách | Trung bình | 5 |
| S5 | Đánh giá sách | Thấp | 3 |
| S6 | Thống kê lượt mượn | Trung bình | 8 |

- **a.** Trong XP, ai quyết định độ ưu tiên và ai ước lượng độ lớn của user story? Viết lại **S2** theo mẫu user story chuẩn, kèm 2 tiêu chí chấp nhận (*acceptance criteria*).
- **b.** Chọn các story cho vòng lặp sắp tới và giải thích.
- **c.** Giữa vòng lặp, S1 đã xong, S3 đang làm, các story còn lại chưa bắt đầu. Khách hàng muốn thêm ngay story **S7** *"Đặt trước sách"* (ưu tiên cao, 5 điểm). Nhóm nên xử lý thế nào theo XP?

---

## PHẦN II. BÀI TẬP

### A. Phân loại và đặc tả yêu cầu

#### Câu 25
Một trung tâm ngoại ngữ muốn xây dựng hệ thống đăng ký khóa học trực tuyến. Học viên gồm thiếu nhi (phụ huynh đăng ký thay), sinh viên và người đi làm. Nhóm phân tích đã thu thập được các yêu cầu sau:

- **R1.** Học viên có thể tìm khóa học theo tên hoặc theo trình độ.
- **R2.** Nhân viên giáo vụ có thể xếp và điều chỉnh lịch học.
- **R3.** Trang danh sách khóa học phải hiển thị trong vòng 2 giây.
- **R4.** Phụ huynh có thể xem điểm và tình hình chuyên cần của con.
- **R5.** Hệ thống phải tuân thủ quy định của pháp luật về bảo vệ dữ liệu cá nhân của trẻ em.
- **R6.** Hệ thống phải sẵn sàng từ 6h đến 23h hằng ngày; tổng thời gian ngừng hoạt động trong khung giờ này không quá 5 phút mỗi tháng.
- **R7.** Kế toán có thể xuất báo cáo học phí theo tháng và theo quý.
- **R8.** Giao diện phải đẹp và dễ sử dụng.

**Yêu cầu:**
- **a.** Phân loại các yêu cầu từ R1 đến R8 thành yêu cầu chức năng và phi chức năng. Với mỗi yêu cầu phi chức năng, cho biết thuộc nhóm *Product*, *Organisational* hay *External*.
- **b.** Chỉ ra yêu cầu chưa kiểm chứng được (*not testable*) và viết lại cho đo lường được. Dựa vào đặc điểm học viên và phụ huynh, đề xuất thêm 1 yêu cầu phi chức năng về tính dễ sử dụng (*usability*).

#### Câu 26
Một hãng xe khách liên tỉnh muốn xây dựng ứng dụng đặt vé trực tuyến. Hành khách thuộc nhiều độ tuổi, nhiều người ít dùng ứng dụng di động và thường đặt vé khi đang ở ngoài đường. Nhóm phân tích đã thu thập được các yêu cầu sau:

- **R1.** Hệ thống phải xác nhận đặt vé trong vòng 3 giây khi có 500 hành khách đặt vé đồng thời.
- **R2.** Hành khách có thể tìm chuyến xe theo điểm đi, điểm đến và ngày khởi hành.
- **R3.** Hành khách có thể hủy vé trước giờ khởi hành ít nhất 4 giờ.
- **R4.** Mã nguồn và tài liệu phải tuân theo chuẩn phát triển phần mềm nội bộ của hãng xe.
- **R5.** Tài xế có thể xem danh sách hành khách của chuyến xe.
- **R6.** Ứng dụng phải hoạt động tin cậy và hiếm khi gặp lỗi.
- **R7.** Hệ thống phải tuân thủ quy định của pháp luật về hóa đơn điện tử.
- **R8.** Nhân viên phòng vé có thể đặt vé thay cho hành khách gọi điện đến.

**Yêu cầu:**
- **a.** Phân loại các yêu cầu từ R1 đến R8 thành yêu cầu chức năng và phi chức năng. Với mỗi yêu cầu phi chức năng, cho biết thuộc nhóm *Product*, *Organisational* hay *External*.
- **b.** Chỉ ra yêu cầu chưa kiểm chứng được (*not testable*) và viết lại cho đo lường được. Dựa vào đặc điểm hành khách, đề xuất thêm 1 yêu cầu phi chức năng về tính dễ sử dụng (*usability*).

#### Câu 27
Một chuỗi phòng tập thể thao muốn xây dựng ứng dụng cho hội viên. Hội viên gồm người trẻ, người trung niên và người lớn tuổi; nhiều người dùng ứng dụng bằng một tay trong lúc tập. Nhóm phân tích đã thu thập được các yêu cầu sau:

- **R1.** Hội viên có thể đặt chỗ lớp tập theo khung giờ.
- **R2.** Mật khẩu và chỉ số sức khỏe của hội viên phải được mã hóa khi lưu trữ và khi truyền qua mạng.
- **R3.** Huấn luyện viên có thể cập nhật giáo án tập của hội viên.
- **R4.** Ứng dụng phải phản hồi nhanh ngay cả trong giờ cao điểm.
- **R5.** Phần mềm phải được bàn giao thành 3 đợt theo quy trình quản lý dự án của công ty chủ quản.
- **R6.** Quản lý có thể xem thống kê lượt hội viên đến tập theo ngày và theo tuần.
- **R7.** Hệ thống phải tuân thủ quy định của pháp luật về bảo vệ dữ liệu sức khỏe cá nhân.
- **R8.** Hệ thống gửi thông báo nhắc lịch cho hội viên trước giờ tập 2 giờ.

**Yêu cầu:**
- **a.** Phân loại các yêu cầu từ R1 đến R8 thành yêu cầu chức năng và phi chức năng. Với mỗi yêu cầu phi chức năng, cho biết thuộc nhóm *Product*, *Organisational* hay *External*.
- **b.** Chỉ ra yêu cầu chưa kiểm chứng được (*not testable*) và viết lại cho đo lường được. Dựa vào đặc điểm hội viên, đề xuất thêm 1 yêu cầu phi chức năng về tính dễ sử dụng (*usability*).

---

### B. Use Case Diagram

#### Câu 28
Sau khi chọn hàng, khách mua hàng sử dụng quầy tự thanh toán của siêu thị (*Checkout*). Mỗi lần thanh toán, hệ thống luôn phải tính khuyến mãi và tổng tiền của giỏ hàng.

Khách có thể chọn thanh toán bằng tiền mặt (nhân viên thu ngân nhận tiền và xác nhận trên hệ thống) hoặc bằng thẻ/ví điện tử (giao dịch được xử lý qua dịch vụ thanh toán của bên thứ ba). Ngoài ra, khách có thể tùy chọn yêu cầu xuất hóa đơn điện tử và tích điểm thành viên.

**Yêu cầu:**
- **a.** Xác định Actor chính và các Actor phụ của hệ thống.
- **b.** Xác định các Use Case và mối quan hệ giữa chúng.
- **c.** Vẽ Use Case Diagram hoàn chỉnh.

#### Câu 29
Sau khi sạc xe, tài xế sử dụng màn hình tại trạm sạc xe điện để thanh toán (*Checkout*). Mỗi lần thanh toán, hệ thống luôn phải tính lượng điện đã sạc và phí sạc.

Tài xế có thể chọn thanh toán bằng tiền mặt (nhân viên trạm sạc nhận tiền và xác nhận trên hệ thống) hoặc bằng thẻ/ví điện tử (giao dịch được xử lý qua dịch vụ thanh toán của bên thứ ba). Ngoài ra, tài xế có thể tùy chọn yêu cầu xuất hóa đơn điện tử và báo cáo sự cố của trụ sạc.

**Yêu cầu:**
- **a.** Xác định Actor chính và các Actor phụ của hệ thống.
- **b.** Xác định các Use Case và mối quan hệ giữa chúng.
- **c.** Vẽ Use Case Diagram hoàn chỉnh.

#### Câu 30
Khi trả xe máy thuê, khách thuê xe sử dụng ki-ốt tự phục vụ tại cửa hàng (*Return Motorbike*). Mỗi lần trả xe, hệ thống luôn phải tính tổng tiền thuê, đồng thời luôn phải cập nhật trạng thái của xe.

Khách có thể chọn thanh toán bằng tiền mặt (nhân viên cửa hàng nhận tiền và xác nhận trên hệ thống) hoặc bằng thẻ/ví điện tử (giao dịch được xử lý qua dịch vụ thanh toán của bên thứ ba). Ngoài ra, khách có thể tùy chọn yêu cầu xuất hóa đơn điện tử và đặt xe về khách sạn (yêu cầu được gửi đến hệ thống của hãng taxi đối tác).

**Yêu cầu:**
- **a.** Xác định Actor chính và các Actor phụ của hệ thống.
- **b.** Xác định các Use Case và mối quan hệ giữa chúng.
- **c.** Vẽ Use Case Diagram hoàn chỉnh.

---

### C. Sequence Diagram

#### Câu 31
Thợ sửa xe (*Mechanic*) mở màn hình xưởng (*Workshop Screen*). Workshop Screen gửi yêu cầu lấy danh sách phiếu sửa chữa đang chờ đến Server; Server trả về danh sách và Workshop Screen hiển thị cho thợ sửa xe. Thợ sửa xe chọn một phiếu để thực hiện. Với mỗi hạng mục trong phiếu (lặp lại cho đến khi hết hạng mục):

- **Nếu còn đủ phụ tùng:** thợ sửa xe cập nhật hạng mục sang trạng thái *"đang sửa"*, Workshop Screen gửi yêu cầu cập nhật trạng thái đến Server và nhận kết quả. Khi sửa xong, thợ sửa xe cập nhật hạng mục sang *"đã xong"*, Workshop Screen gửi yêu cầu cập nhật đến Server; Server gửi thông báo hạng mục hoàn thành (kèm biển số xe) đến màn hình cố vấn dịch vụ (*Advisor Screen*) mà không chờ phản hồi, rồi trả kết quả cập nhật cho Workshop Screen.
- **Ngược lại (hết phụ tùng):** thợ sửa xe đánh dấu hạng mục thiếu phụ tùng, Workshop Screen gửi báo cáo thiếu phụ tùng đến Server; Server tự gọi hàm cập nhật danh sách phụ tùng cần đặt, sau đó trả kết quả cho Workshop Screen.

Sau khi xử lý hết các hạng mục, Workshop Screen tự làm mới danh sách phiếu sửa chữa và hiển thị lại cho thợ sửa xe.

**Yêu cầu:**
- **a.** Xác định Actor và Objects.
- **b.** Xác định các Lifeline tham gia và Activation tương ứng.
- **c.** Sử dụng Combined Fragment (`loop`, `alt`) để thể hiện các trường hợp xử lý.
- **d.** Thể hiện đúng các loại message (*synchronous*, *asynchronous*, *return*, *self-message*).

#### Câu 32
Nhân viên giao hàng (*Shipper*) mở ứng dụng giao hàng (*Delivery App*). Delivery App gửi yêu cầu lấy danh sách chuyến giao đang chờ đến Server; Server trả về danh sách và Delivery App hiển thị cho nhân viên giao hàng. Nhân viên giao hàng chọn một chuyến để thực hiện. Với mỗi kiện hàng trong chuyến (lặp lại cho đến khi hết kiện hàng):

- **Nếu liên lạc được với người nhận:** nhân viên giao hàng cập nhật kiện hàng sang trạng thái *"đang giao"*, Delivery App gửi yêu cầu cập nhật trạng thái đến Server và nhận kết quả. Khi giao xong, nhân viên giao hàng cập nhật kiện hàng sang *"đã giao"*, Delivery App gửi yêu cầu cập nhật đến Server; Server gửi thông báo giao thành công (kèm mã đơn) đến màn hình cửa hàng (*Shop Screen*) mà không chờ phản hồi, rồi trả kết quả cập nhật cho Delivery App.
- **Ngược lại (không liên lạc được):** nhân viên giao hàng đánh dấu giao thất bại, Delivery App gửi báo cáo giao thất bại đến Server; Server tự gọi hàm xếp lại lịch giao của kiện hàng, sau đó trả kết quả cho Delivery App.

Sau khi xử lý hết các kiện hàng, Delivery App tự làm mới danh sách chuyến giao và hiển thị lại cho nhân viên giao hàng.

**Yêu cầu:**
- **a.** Xác định Actor và Objects.
- **b.** Xác định các Lifeline tham gia và Activation tương ứng.
- **c.** Sử dụng Combined Fragment (`loop`, `alt`) để thể hiện các trường hợp xử lý.
- **d.** Thể hiện đúng các loại message (*synchronous*, *asynchronous*, *return*, *self-message*).

#### Câu 33
Nhân viên giáo vụ (*Academic Staff*) mở màn hình giáo vụ (*Academic Screen*). Academic Screen gửi yêu cầu lấy danh sách phiếu đăng ký học phần đang chờ đến Server; Server trả về danh sách và Academic Screen hiển thị cho nhân viên giáo vụ. Nhân viên giáo vụ chọn một phiếu để duyệt. Với mỗi học phần trong phiếu (lặp lại cho đến khi hết học phần):

- **Nếu lớp còn chỗ:** nhân viên giáo vụ duyệt học phần, Academic Screen gửi yêu cầu cập nhật đến Server; Server tự gọi hàm giảm số chỗ còn lại của lớp, sau đó trả kết quả cho Academic Screen.
- **Ngược lại (lớp đã đầy):** nhân viên giáo vụ từ chối học phần, Academic Screen gửi báo cáo lớp đầy đến Server; Server gửi thông báo đề nghị chọn lớp khác (kèm mã phiếu) đến màn hình sinh viên (*Student Screen*) mà không chờ phản hồi, rồi trả kết quả cho Academic Screen.

Sau khi xử lý hết các học phần, Academic Screen tự làm mới danh sách phiếu đăng ký và hiển thị lại cho nhân viên giáo vụ.

**Yêu cầu:**
- **a.** Xác định Actor và Objects.
- **b.** Xác định các Lifeline tham gia và Activation tương ứng.
- **c.** Sử dụng Combined Fragment (`loop`, `alt`) để thể hiện các trường hợp xử lý.
- **d.** Thể hiện đúng các loại message (*synchronous*, *asynchronous*, *return*, *self-message*).

---

### D. Class Diagram

#### Câu 34
Hệ thống bán thiết bị điện tử trực tuyến được mô tả như sau:

- **Sản phẩm (`Product`)** là lớp trừu tượng gồm mã, tên, giá; các thuộc tính này chỉ cho phép lớp con truy cập. Sản phẩm trưng bày (`StoreProduct`) và sản phẩm trong giỏ hàng (`CartProduct`) là hai loại `Product`.
- **`StoreProduct`** có danh sách phụ kiện và danh sách màu có thể chọn. Phụ kiện (`Accessory`) gồm mã, tên, giá. Mỗi `StoreProduct` sở hữu 0 hoặc nhiều phụ kiện; khi `StoreProduct` bị xóa thì các phụ kiện của nó cũng bị xóa theo.
- **Danh mục (`Catalog`)** gồm ít nhất một `StoreProduct`; `StoreProduct` không tồn tại độc lập ngoài danh mục.
- **`CartProduct`** gồm danh sách phụ kiện đã chọn, số lượng, màu, thành tiền. `CartProduct` chỉ tham chiếu đến 0 hoặc nhiều phụ kiện, không sở hữu chúng.
- **Đơn mua (`Purchase`)** gồm: mã đơn, ngày đặt, địa chỉ giao, danh sách `CartProduct`, trạng thái, tổng tiền, ghi chú. Đơn mua có thể thêm sản phẩm, xóa sản phẩm, xác nhận đơn, đổi trạng thái và hiển thị đơn. Mỗi đơn chứa ít nhất một `CartProduct`; `CartProduct` được tạo trong giỏ hàng nên vẫn tồn tại độc lập với đơn mua.
- **Trạng thái đơn mua** là enumeration `PurchaseStates` gồm: `pending`, `shipping`, `delivered`, `cancelled`.
- **Khách hàng (`Customer`)** có mã khách và danh sách đơn mua của mình (riêng tư); có thể tạo đơn và theo dõi đơn theo mã đơn. Mỗi khách tạo 0 hoặc nhiều đơn mua; mỗi đơn mua thuộc về đúng một khách.
- **Cửa hàng (`Store`)** quản lý danh sách đơn mua: thêm đơn, xóa đơn, thông báo đơn đã giao. Mỗi `Store` quản lý ít nhất một đơn; đơn mua không tồn tại ngoài `Store`.
- **`Renderer`** là một interface có hàm `render()`. `Purchase` và `Catalog` sử dụng interface này để gửi dữ liệu hiển thị lên trang web.

**Yêu cầu:**
- **a.** Xác định đầy đủ các Class với attributes và methods.
- **b.** Xác định lớp trừu tượng, quan hệ kế thừa, Enumeration và Interface.
- **c.** Thể hiện đúng các mối quan hệ.
- **d.** Ghi rõ multiplicity trên các quan hệ.

#### Câu 35
Hệ thống cho thuê thiết bị quay phim được mô tả như sau:

- **Thiết bị (`Equipment`)** là lớp trừu tượng gồm mã thiết bị, tên thiết bị, năm sản xuất; các thuộc tính này chỉ cho phép lớp con truy cập. Máy quay (`Camera`) và chân máy (`Tripod`) là hai loại `Equipment`.
- **`Camera`** có độ phân giải và danh sách máy cụ thể. `Tripod` có chiều cao tối đa. Máy cụ thể (`CameraUnit`) gồm số serial và vị trí kho. Mỗi `Camera` sở hữu ít nhất một `CameraUnit`; khi `Camera` bị xóa thì các `CameraUnit` của nó cũng bị xóa theo.
- **Bộ sưu tập (`Collection`)** gồm tên bộ sưu tập và danh sách thiết bị. Mỗi bộ sưu tập chứa 0 hoặc nhiều thiết bị, mỗi thiết bị có thể thuộc 0 hoặc nhiều bộ sưu tập; khi bộ sưu tập bị xóa, thiết bị vẫn còn.
- **Phiếu thuê (`Rental`)** gồm: mã phiếu, ngày thuê, hạn trả, danh sách máy thuê, trạng thái. Phiếu thuê có thể thêm máy, xóa máy, gia hạn và đổi trạng thái. Mỗi phiếu chứa ít nhất một `CameraUnit`; `CameraUnit` tồn tại độc lập với phiếu thuê và theo thời gian có thể nằm trong 0 hoặc nhiều phiếu.
- **Trạng thái phiếu thuê** là enumeration `RentalStatus` gồm: `reserved`, `renting`, `returned`, `overdue`.
- **Khách thuê (`Renter`)** có mã khách và danh sách phiếu thuê của mình (riêng tư); có thể tạo phiếu và theo dõi phiếu theo mã phiếu. Mỗi khách tạo 0 hoặc nhiều phiếu; mỗi phiếu thuộc về đúng một khách.
- **Cửa hàng (`RentalShop`)** quản lý danh sách phiếu thuê: thêm phiếu, xóa phiếu, thông báo quá hạn. Mỗi cửa hàng quản lý 0 hoặc nhiều phiếu; phiếu thuê không tồn tại ngoài cửa hàng.
- **`Exportable`** là một interface có hàm `export()`. `Rental` và `Collection` hiện thực (*implement*) interface này.

**Yêu cầu:**
- **a.** Xác định đầy đủ các Class với attributes và methods.
- **b.** Xác định lớp trừu tượng, quan hệ kế thừa, Enumeration và Interface.
- **c.** Thể hiện đúng các mối quan hệ.
- **d.** Ghi rõ multiplicity trên các quan hệ.

---

*— Hết —*

