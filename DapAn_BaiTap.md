# ĐÁP ÁN PHẦN II. BÀI TẬP — CÔNG NGHỆ PHẦN MỀM

> **Tài liệu nguồn:** [CNPM_OnTap_TongHop_2.md](CNPM_OnTap_TongHop_2.md) (Câu 25 – Câu 35).

---

## A. Phân loại và đặc tả yêu cầu

### Câu 25
> **Đề bài:** Một trung tâm ngoại ngữ muốn xây dựng hệ thống đăng ký khóa học trực tuyến. Học viên gồm thiếu nhi (phụ huynh đăng ký thay), sinh viên và người đi làm. Nhóm phân tích đã thu thập được các yêu cầu sau:
>
> - **R1.** Học viên có thể tìm khóa học theo tên hoặc theo trình độ.
> - **R2.** Nhân viên giáo vụ có thể xếp và điều chỉnh lịch học.
> - **R3.** Trang danh sách khóa học phải hiển thị trong vòng 2 giây.
> - **R4.** Phụ huynh có thể xem điểm và tình hình chuyên cần của con.
> - **R5.** Hệ thống phải tuân thủ quy định của pháp luật về bảo vệ dữ liệu cá nhân của trẻ em.
> - **R6.** Hệ thống phải sẵn sàng từ 6h đến 23h hằng ngày; tổng thời gian ngừng hoạt động trong khung giờ này không quá 5 phút mỗi tháng.
> - **R7.** Kế toán có thể xuất báo cáo học phí theo tháng và theo quý.
> - **R8.** Giao diện phải đẹp và dễ sử dụng.
>
> **Yêu cầu:**
> - **a.** Phân loại các yêu cầu từ R1 đến R8 thành yêu cầu chức năng và phi chức năng. Với mỗi yêu cầu phi chức năng, cho biết thuộc nhóm *Product*, *Organisational* hay *External*.
> - **b.** Chỉ ra yêu cầu chưa kiểm chứng được (*not testable*) và viết lại cho đo lường được. Dựa vào đặc điểm học viên và phụ huynh, đề xuất thêm 1 yêu cầu phi chức năng về tính dễ sử dụng (*usability*).

**Trả lời:**

#### a. Phân loại yêu cầu
| Mã | Loại | Nhóm NFR (nếu có) | Giải thích ngắn |
| :---: | :--- | :--- | :--- |
| **R1** | Chức năng (FR) | — | Tính năng tìm kiếm khóa học |
| **R2** | Chức năng (FR) | — | Tính năng quản lý lịch học |
| **R3** | Phi chức năng (NFR) | **Product** | Ràng buộc hiệu năng (thời gian phản hồi) |
| **R4** | Chức năng (FR) | — | Tính năng xem điểm và chuyên cần |
| **R5** | Phi chức năng (NFR) | **External** | Ràng buộc pháp luật bên ngoài |
| **R6** | Phi chức năng (NFR) | **Product** | Ràng buộc độ sẵn sàng (*Availability*) |
| **R7** | Chức năng (FR) | — | Tính năng xuất báo cáo học phí |
| **R8** | Phi chức năng (NFR) | **Product** | Ràng buộc tính dễ dùng (*Usability*) |

#### b. Yêu cầu chưa kiểm chứng được & Đề xuất Usability
- **Chưa kiểm chứng được:** **R8** (*"đẹp và dễ sử dụng"* mang tính chủ quan, không có tiêu chí đo).
- **Viết lại đo lường được:** *"Ít nhất 90% học viên và phụ huynh mới hoàn thành việc tìm và đăng ký khóa học lần đầu trong vòng 3 phút mà không cần hướng dẫn, tỷ lệ lỗi thao tác dưới 5%."*
- **Đề xuất thêm 1 NFR Usability:** *"Giao diện hỗ trợ cỡ chữ tối thiểu 16px, phân tách rõ luồng 'Đăng ký cho bản thân' và 'Phụ huynh đăng ký cho con' với tối đa 4 bước để phụ huynh lớn tuổi dễ thao tác."*

---

### Câu 26
> **Đề bài:** Một hãng xe khách liên tỉnh muốn xây dựng ứng dụng đặt vé trực tuyến. Hành khách thuộc nhiều độ tuổi, nhiều người ít dùng ứng dụng di động và thường đặt vé khi đang ở ngoài đường. Nhóm phân tích đã thu thập được các yêu cầu sau:
>
> - **R1.** Hệ thống phải xác nhận đặt vé trong vòng 3 giây khi có 500 hành khách đặt vé đồng thời.
> - **R2.** Hành khách có thể tìm chuyến xe theo điểm đi, điểm đến và ngày khởi hành.
> - **R3.** Hành khách có thể hủy vé trước giờ khởi hành ít nhất 4 giờ.
> - **R4.** Mã nguồn và tài liệu phải tuân theo chuẩn phát triển phần mềm nội bộ của hãng xe.
> - **R5.** Tài xế có thể xem danh sách hành khách của chuyến xe.
> - **R6.** Ứng dụng phải hoạt động tin cậy và hiếm khi gặp lỗi.
> - **R7.** Hệ thống phải tuân thủ quy định của pháp luật về hóa đơn điện tử.
> - **R8.** Nhân viên phòng vé có thể đặt vé thay cho hành khách gọi điện đến.
>
> **Yêu cầu:**
> - **a.** Phân loại các yêu cầu từ R1 đến R8 thành yêu cầu chức năng và phi chức năng. Với mỗi yêu cầu phi chức năng, cho biết thuộc nhóm *Product*, *Organisational* hay *External*.
> - **b.** Chỉ ra yêu cầu chưa kiểm chứng được (*not testable*) và viết lại cho đo lường được. Dựa vào đặc điểm hành khách, đề xuất thêm 1 yêu cầu phi chức năng về tính dễ sử dụng (*usability*).

**Trả lời:**

#### a. Phân loại yêu cầu
| Mã | Loại | Nhóm NFR (nếu có) | Giải thích ngắn |
| :---: | :--- | :--- | :--- |
| **R1** | Phi chức năng (NFR) | **Product** | Ràng buộc hiệu năng & chịu tải |
| **R2** | Chức năng (FR) | — | Tính năng tìm chuyến xe |
| **R3** | Chức năng (FR) | — | Tính năng hủy vé |
| **R4** | Phi chức năng (NFR) | **Organisational** | Chuẩn phát triển nội bộ của tổ chức |
| **R5** | Chức năng (FR) | — | Tính năng xem danh sách hành khách |
| **R6** | Phi chức năng (NFR) | **Product** | Ràng buộc độ tin cậy (*Reliability*) |
| **R7** | Phi chức năng (NFR) | **External** | Ràng buộc pháp luật về hóa đơn điện tử |
| **R8** | Chức năng (FR) | — | Tính năng đặt vé hộ qua điện thoại |

#### b. Yêu cầu chưa kiểm chứng được & Đề xuất Usability
- **Chưa kiểm chứng được:** **R6** (*"tin cậy và hiếm khi gặp lỗi"* không có ngưỡng định lượng).
- **Viết lại đo lường được:** *"Tỷ lệ giao dịch đặt vé lỗi do hệ thống phải dưới 0,1% mỗi tháng và thời gian trung bình giữa các sự cố (MTBF) tối thiểu 720 giờ."*
- **Đề xuất thêm 1 NFR Usability:** *"Giao diện đạt độ tương phản cao (≥ 4.5:1 theo WCAG AA) để đọc rõ ngoài trời nắng, nút bấm tối thiểu 48×48dp và quy trình đặt vé tối đa 5 chạm cho người ít dùng ứng dụng di động."*

---

### Câu 27
> **Đề bài:** Một chuỗi phòng tập thể thao muốn xây dựng ứng dụng cho hội viên. Hội viên gồm người trẻ, người trung niên và người lớn tuổi; nhiều người dùng ứng dụng bằng một tay trong lúc tập. Nhóm phân tích đã thu thập được các yêu cầu sau:
>
> - **R1.** Hội viên có thể đặt chỗ lớp tập theo khung giờ.
> - **R2.** Mật khẩu và chỉ số sức khỏe của hội viên phải được mã hóa khi lưu trữ và khi truyền qua mạng.
> - **R3.** Huấn luyện viên có thể cập nhật giáo án tập của hội viên.
> - **R4.** Ứng dụng phải phản hồi nhanh ngay cả trong giờ cao điểm.
> - **R5.** Phần mềm phải được bàn giao thành 3 đợt theo quy trình quản lý dự án của công ty chủ quản.
> - **R6.** Quản lý có thể xem thống kê lượt hội viên đến tập theo ngày và theo tuần.
> - **R7.** Hệ thống phải tuân thủ quy định của pháp luật về bảo vệ dữ liệu sức khỏe cá nhân.
> - **R8.** Hệ thống gửi thông báo nhắc lịch cho hội viên trước giờ tập 2 giờ.
>
> **Yêu cầu:**
> - **a.** Phân loại các yêu cầu từ R1 đến R8 thành yêu cầu chức năng và phi chức năng. Với mỗi yêu cầu phi chức năng, cho biết thuộc nhóm *Product*, *Organisational* hay *External*.
> - **b.** Chỉ ra yêu cầu chưa kiểm chứng được (*not testable*) và viết lại cho đo lường được. Dựa vào đặc điểm hội viên, đề xuất thêm 1 yêu cầu phi chức năng về tính dễ sử dụng (*usability*).

**Trả lời:**

#### a. Phân loại yêu cầu
| Mã | Loại | Nhóm NFR (nếu có) | Giải thích ngắn |
| :---: | :--- | :--- | :--- |
| **R1** | Chức năng (FR) | — | Tính năng đặt chỗ lớp tập |
| **R2** | Phi chức năng (NFR) | **Product** | Ràng buộc bảo mật (*Security*) |
| **R3** | Chức năng (FR) | — | Tính năng cập nhật giáo án |
| **R4** | Phi chức năng (NFR) | **Product** | Ràng buộc hiệu năng (*Performance*) |
| **R5** | Phi chức năng (NFR) | **Organisational** | Quy trình bàn giao của công ty chủ quản |
| **R6** | Chức năng (FR) | — | Tính năng thống kê lượt tập |
| **R7** | Phi chức năng (NFR) | **External** | Ràng buộc pháp luật bảo vệ dữ liệu sức khỏe |
| **R8** | Chức năng (FR) | — | Tính năng gửi thông báo nhắc lịch |

#### b. Yêu cầu chưa kiểm chứng được & Đề xuất Usability
- **Chưa kiểm chứng được:** **R4** (*"phản hồi nhanh"* chưa có con số cụ thể).
- **Viết lại đo lường được:** *"95% thao tác đặt chỗ và xem lịch tập phải phản hồi trong ≤ 1,5 giây khi có 1.000 hội viên truy cập đồng thời trong giờ cao điểm (17h–20h)."*
- **Đề xuất thêm 1 NFR Usability:** *"Các nút chức năng chính đặt ở nửa dưới màn hình (vùng ngón cái) với kích thước ≥ 48×48dp và chữ ≥ 16sp, cho phép 90% hội viên thao tác đặt chỗ bằng một tay trong ≤ 20 giây."*

---

## B. Use Case Diagram

### Câu 28
> **Đề bài:** Sau khi chọn hàng, khách mua hàng sử dụng quầy tự thanh toán của siêu thị (*Checkout*). Mỗi lần thanh toán, hệ thống luôn phải tính khuyến mãi và tổng tiền của giỏ hàng.
>
> Khách có thể chọn thanh toán bằng tiền mặt (nhân viên thu ngân nhận tiền và xác nhận trên hệ thống) hoặc bằng thẻ/ví điện tử (giao dịch được xử lý qua dịch vụ thanh toán của bên thứ ba). Ngoài ra, khách có thể tùy chọn yêu cầu xuất hóa đơn điện tử và tích điểm thành viên.
>
> **Yêu cầu:**
> - **a.** Xác định Actor chính và các Actor phụ của hệ thống.
> - **b.** Xác định các Use Case và mối quan hệ giữa chúng.
> - **c.** Vẽ Use Case Diagram hoàn chỉnh.

**Trả lời:**
- **a. Actors:**
  - *Actor chính:* Khách mua hàng.
  - *Actor phụ:* Nhân viên thu ngân, Dịch vụ thanh toán bên thứ ba.
- **b. Use Cases & Mối quan hệ:**
  - `Checkout (Thanh toán)` **`<<include>>`** `Tính khuyến mãi`, `Tính tổng tiền giỏ hàng`, `Thực hiện thanh toán`.
  - `Thanh toán tiền mặt` *(liên kết Nhân viên thu ngân)* và `Thanh toán thẻ/ví điện tử` *(liên kết Dịch vụ thanh toán bên thứ ba)* là **Generalization** (kế thừa) của `Thực hiện thanh toán`.
  - `Xuất hóa đơn điện tử` và `Tích điểm thành viên` **`<<extend>>`** tới `Checkout`.
- **c. Use Case Diagram:**

```mermaid
flowchart LR
    KH(["Khách mua hàng"])
    TN(["Nhân viên thu ngân"])
    PG(["Dịch vụ thanh toán bên thứ 3"])

    subgraph SYS["Hệ thống Quầy tự thanh toán siêu thị"]
        UC_CO(("Checkout"))
        UC_KM(("Tính khuyến mãi"))
        UC_TT(("Tính tổng tiền giỏ hàng"))
        UC_PAY(("Thực hiện thanh toán"))
        UC_CASH(("Thanh toán tiền mặt"))
        UC_CARD(("Thanh toán thẻ/ví điện tử"))
        UC_INV(("Xuất hóa đơn điện tử"))
        UC_PTS(("Tích điểm thành viên"))
    end

    KH --- UC_CO
    UC_CO -.->|"«include»"| UC_KM
    UC_CO -.->|"«include»"| UC_TT
    UC_CO -.->|"«include»"| UC_PAY

    UC_CASH -->|"kế thừa"| UC_PAY
    UC_CARD -->|"kế thừa"| UC_PAY

    UC_INV -.->|"«extend»"| UC_CO
    UC_PTS -.->|"«extend»"| UC_CO

    UC_CASH --- TN
    UC_CARD --- PG
```

---

### Câu 29
> **Đề bài:** Sau khi sạc xe, tài xế sử dụng màn hình tại trạm sạc xe điện để thanh toán (*Checkout*). Mỗi lần thanh toán, hệ thống luôn phải tính lượng điện đã sạc và phí sạc.
>
> Tài xế có thể chọn thanh toán bằng tiền mặt (nhân viên trạm sạc nhận tiền và xác nhận trên hệ thống) hoặc bằng thẻ/ví điện tử (giao dịch được xử lý qua dịch vụ thanh toán của bên thứ ba). Ngoài ra, tài xế có thể tùy chọn yêu cầu xuất hóa đơn điện tử và báo cáo sự cố của trụ sạc.
>
> **Yêu cầu:**
> - **a.** Xác định Actor chính và các Actor phụ của hệ thống.
> - **b.** Xác định các Use Case và mối quan hệ giữa chúng.
> - **c.** Vẽ Use Case Diagram hoàn chỉnh.

**Trả lời:**
- **a. Actors:**
  - *Actor chính:* Tài xế.
  - *Actor phụ:* Nhân viên trạm sạc, Dịch vụ thanh toán bên thứ ba.
- **b. Use Cases & Mối quan hệ:**
  - `Checkout (Thanh toán)` **`<<include>>`** `Tính lượng điện đã sạc`, `Tính phí sạc`, `Thực hiện thanh toán`.
  - `Thanh toán tiền mặt` *(liên kết Nhân viên trạm sạc)* và `Thanh toán thẻ/ví điện tử` *(liên kết Dịch vụ thanh toán bên thứ ba)* — **Generalization** của `Thực hiện thanh toán`.
  - `Xuất hóa đơn điện tử` và `Báo cáo sự cố trụ sạc` — **`<<extend>>`** tới `Checkout`.
- **c. Use Case Diagram:**

```mermaid
flowchart LR
    TX(["Tài xế"])
    NV(["Nhân viên trạm sạc"])
    PG(["Dịch vụ thanh toán bên thứ 3"])

    subgraph SYS["Hệ thống Thanh toán Trạm sạc xe điện"]
        UC_CO(("Checkout"))
        UC_EL(("Tính lượng điện đã sạc"))
        UC_FEE(("Tính phí sạc"))
        UC_PAY(("Thực hiện thanh toán"))
        UC_CASH(("Thanh toán tiền mặt"))
        UC_CARD(("Thanh toán thẻ/ví điện tử"))
        UC_INV(("Xuất hóa đơn điện tử"))
        UC_ERR(("Báo cáo sự cố trụ sạc"))
    end

    TX --- UC_CO
    UC_CO -.->|"«include»"| UC_EL
    UC_CO -.->|"«include»"| UC_FEE
    UC_CO -.->|"«include»"| UC_PAY

    UC_CASH -->|"kế thừa"| UC_PAY
    UC_CARD -->|"kế thừa"| UC_PAY

    UC_INV -.->|"«extend»"| UC_CO
    UC_ERR -.->|"«extend»"| UC_CO

    UC_CASH --- NV
    UC_CARD --- PG
```

---

### Câu 30
> **Đề bài:** Khi trả xe máy thuê, khách thuê xe sử dụng ki-ốt tự phục vụ tại cửa hàng (*Return Motorbike*). Mỗi lần trả xe, hệ thống luôn phải tính tổng tiền thuê, đồng thời luôn phải cập nhật trạng thái của xe.
>
> Khách có thể chọn thanh toán bằng tiền mặt (nhân viên cửa hàng nhận tiền và xác nhận trên hệ thống) hoặc bằng thẻ/ví điện tử (giao dịch được xử lý qua dịch vụ thanh toán của bên thứ ba). Ngoài ra, khách có thể tùy chọn yêu cầu xuất hóa đơn điện tử và đặt xe về khách sạn (yêu cầu được gửi đến hệ thống của hãng taxi đối tác).
>
> **Yêu cầu:**
> - **a.** Xác định Actor chính và các Actor phụ của hệ thống.
> - **b.** Xác định các Use Case và mối quan hệ giữa chúng.
> - **c.** Vẽ Use Case Diagram hoàn chỉnh.

**Trả lời:**
- **a. Actors:**
  - *Actor chính:* Khách thuê xe.
  - *Actor phụ:* Nhân viên cửa hàng, Dịch vụ thanh toán bên thứ ba, Hệ thống hãng taxi đối tác.
- **b. Use Cases & Mối quan hệ:**
  - `Return Motorbike (Trả xe)` **`<<include>>`** `Tính tổng tiền thuê`, `Cập nhật trạng thái xe`, `Thực hiện thanh toán`.
  - `Thanh toán tiền mặt` *(liên kết Nhân viên cửa hàng)* và `Thanh toán thẻ/ví điện tử` *(liên kết Dịch vụ thanh toán bên thứ ba)* — **Generalization** của `Thực hiện thanh toán`.
  - `Xuất hóa đơn điện tử` và `Đặt xe về khách sạn` *(liên kết Hệ thống hãng taxi đối tác)* — **`<<extend>>`** tới `Return Motorbike`.
- **c. Use Case Diagram:**

```mermaid
flowchart LR
    KH(["Khách thuê xe"])
    NV(["Nhân viên cửa hàng"])
    PG(["Dịch vụ thanh toán bên thứ 3"])
    TX(["Hệ thống hãng taxi đối tác"])

    subgraph SYS["Hệ thống Ki-ốt Trả xe máy"]
        UC_RET(("Return Motorbike"))
        UC_FEE(("Tính tổng tiền thuê"))
        UC_UPD(("Cập nhật trạng thái xe"))
        UC_PAY(("Thực hiện thanh toán"))
        UC_CASH(("Thanh toán tiền mặt"))
        UC_CARD(("Thanh toán thẻ/ví điện tử"))
        UC_INV(("Xuất hóa đơn điện tử"))
        UC_TAXI(("Đặt xe về khách sạn"))
    end

    KH --- UC_RET
    UC_RET -.->|"«include»"| UC_FEE
    UC_RET -.->|"«include»"| UC_UPD
    UC_RET -.->|"«include»"| UC_PAY

    UC_CASH -->|"kế thừa"| UC_PAY
    UC_CARD -->|"kế thừa"| UC_PAY

    UC_INV -.->|"«extend»"| UC_RET
    UC_TAXI -.->|"«extend»"| UC_RET

    UC_CASH --- NV
    UC_CARD --- PG
    UC_TAXI --- TX
```

---

## C. Sequence Diagram

### Câu 31
> **Đề bài:** Thợ sửa xe (*Mechanic*) mở màn hình xưởng (*Workshop Screen*). Workshop Screen gửi yêu cầu lấy danh sách phiếu sửa chữa đang chờ đến Server; Server trả về danh sách và Workshop Screen hiển thị cho thợ sửa xe. Thợ sửa xe chọn một phiếu để thực hiện. Với mỗi hạng mục trong phiếu (lặp lại cho đến khi hết hạng mục):
>
> - **Nếu còn đủ phụ tùng:** thợ sửa xe cập nhật hạng mục sang trạng thái *"đang sửa"*, Workshop Screen gửi yêu cầu cập nhật trạng thái đến Server và nhận kết quả. Khi sửa xong, thợ sửa xe cập nhật hạng mục sang *"đã xong"*, Workshop Screen gửi yêu cầu cập nhật đến Server; Server gửi thông báo hạng mục hoàn thành (kèm biển số xe) đến màn hình cố vấn dịch vụ (*Advisor Screen*) mà không chờ phản hồi, rồi trả kết quả cập nhật cho Workshop Screen.
> - **Ngược lại (hết phụ tùng):** thợ sửa xe đánh dấu hạng mục thiếu phụ tùng, Workshop Screen gửi báo cáo thiếu phụ tùng đến Server; Server tự gọi hàm cập nhật danh sách phụ tùng cần đặt, sau đó trả kết quả cho Workshop Screen.
>
> Sau khi xử lý hết các hạng mục, Workshop Screen tự làm mới danh sách phiếu sửa chữa và hiển thị lại cho thợ sửa xe.
>
> **Yêu cầu:**
> - **a.** Xác định Actor và Objects.
> - **b.** Xác định các Lifeline tham gia và Activation tương ứng.
> - **c.** Sử dụng Combined Fragment (`loop`, `alt`) để thể hiện các trường hợp xử lý.
> - **d.** Thể hiện đúng các loại message (*synchronous*, *asynchronous*, *return*, *self-message*).

**Trả lời:**
- **a. Actor & Objects:** Actor: `Mechanic`. Objects: `Workshop Screen`, `Server`, `Advisor Screen`.
- **b. Lifelines & Activations:** 4 lifeline (`Mechanic`, `Workshop Screen`, `Server`, `Advisor Screen`) với thanh activation tương ứng trong từng luồng gọi.
- **c & d. Sequence Diagram** (đủ `loop`, `alt`, synchronous `->>`, asynchronous `-)`, return `-->>`, self-message):

```mermaid
sequenceDiagram
    actor M as Mechanic
    participant WS as Workshop Screen
    participant S as Server
    participant AS as Advisor Screen

    M->>+WS: mở màn hình()
    WS->>+S: lấy DS phiếu chờ()
    S-->>-WS: DS phiếu
    WS-->>-M: hiển thị DS phiếu

    M->>+WS: chọn phiếu(mã)
    loop Với mỗi hạng mục trong phiếu
        alt Còn đủ phụ tùng
            M->>WS: cập nhật("đang sửa")
            WS->>+S: cập nhật trạng thái("đang sửa")
            S-->>-WS: kết quả
            M->>WS: cập nhật("đã xong")
            WS->>+S: cập nhật trạng thái("đã xong")
            S-)+AS: báo hoàn thành(biển số xe)
            deactivate AS
            S-->>-WS: kết quả
        else Hết phụ tùng
            M->>WS: đánh dấu thiếu phụ tùng()
            WS->>+S: báo thiếu phụ tùng()
            S->>S: cập nhật DS phụ tùng cần đặt()
            S-->>-WS: kết quả
        end
    end
    WS->>WS: làm mới DS phiếu()
    WS-->>-M: hiển thị DS mới
```

---

### Câu 32
> **Đề bài:** Nhân viên giao hàng (*Shipper*) mở ứng dụng giao hàng (*Delivery App*). Delivery App gửi yêu cầu lấy danh sách chuyến giao đang chờ đến Server; Server trả về danh sách và Delivery App hiển thị cho nhân viên giao hàng. Nhân viên giao hàng chọn một chuyến để thực hiện. Với mỗi kiện hàng trong chuyến (lặp lại cho đến khi hết kiện hàng):
>
> - **Nếu liên lạc được với người nhận:** nhân viên giao hàng cập nhật kiện hàng sang trạng thái *"đang giao"*, Delivery App gửi yêu cầu cập nhật trạng thái đến Server và nhận kết quả. Khi giao xong, nhân viên giao hàng cập nhật kiện hàng sang *"đã giao"*, Delivery App gửi yêu cầu cập nhật đến Server; Server gửi thông báo giao thành công (kèm mã đơn) đến màn hình cửa hàng (*Shop Screen*) mà không chờ phản hồi, rồi trả kết quả cập nhật cho Delivery App.
> - **Ngược lại (không liên lạc được):** nhân viên giao hàng đánh dấu giao thất bại, Delivery App gửi báo cáo giao thất bại đến Server; Server tự gọi hàm xếp lại lịch giao của kiện hàng, sau đó trả kết quả cho Delivery App.
>
> Sau khi xử lý hết các kiện hàng, Delivery App tự làm mới danh sách chuyến giao và hiển thị lại cho nhân viên giao hàng.
>
> **Yêu cầu:**
> - **a.** Xác định Actor và Objects.
> - **b.** Xác định các Lifeline tham gia và Activation tương ứng.
> - **c.** Sử dụng Combined Fragment (`loop`, `alt`) để thể hiện các trường hợp xử lý.
> - **d.** Thể hiện đúng các loại message (*synchronous*, *asynchronous*, *return*, *self-message*).

**Trả lời:**
- **a. Actor & Objects:** Actor: `Shipper`. Objects: `Delivery App`, `Server`, `Shop Screen`.
- **b, c, d. Sequence Diagram:**

```mermaid
sequenceDiagram
    actor SH as Shipper
    participant DA as Delivery App
    participant S as Server
    participant SS as Shop Screen

    SH->>+DA: mở ứng dụng()
    DA->>+S: lấy DS chuyến giao()
    S-->>-DA: DS chuyến giao
    DA-->>-SH: hiển thị DS chuyến giao

    SH->>+DA: chọn chuyến(mã)
    loop Với mỗi kiện hàng trong chuyến
        alt Liên lạc được với người nhận
            SH->>DA: cập nhật("đang giao")
            DA->>+S: cập nhật trạng thái("đang giao")
            S-->>-DA: kết quả
            SH->>DA: cập nhật("đã giao")
            DA->>+S: cập nhật trạng thái("đã giao")
            S-)+SS: báo giao thành công(mã đơn)
            deactivate SS
            S-->>-DA: kết quả
        else Không liên lạc được
            SH->>DA: đánh dấu giao thất bại()
            DA->>+S: báo giao thất bại()
            S->>S: xếp lại lịch giao()
            S-->>-DA: kết quả
        end
    end
    DA->>DA: làm mới DS chuyến giao()
    DA-->>-SH: hiển thị DS mới
```

---

### Câu 33
> **Đề bài:** Nhân viên giáo vụ (*Academic Staff*) mở màn hình giáo vụ (*Academic Screen*). Academic Screen gửi yêu cầu lấy danh sách phiếu đăng ký học phần đang chờ đến Server; Server trả về danh sách và Academic Screen hiển thị cho nhân viên giáo vụ. Nhân viên giáo vụ chọn một phiếu để duyệt. Với mỗi học phần trong phiếu (lặp lại cho đến khi hết học phần):
>
> - **Nếu lớp còn chỗ:** nhân viên giáo vụ duyệt học phần, Academic Screen gửi yêu cầu cập nhật đến Server; Server tự gọi hàm giảm số chỗ còn lại của lớp, sau đó trả kết quả cho Academic Screen.
> - **Ngược lại (lớp đã đầy):** nhân viên giáo vụ từ chối học phần, Academic Screen gửi báo cáo lớp đầy đến Server; Server gửi thông báo đề nghị chọn lớp khác (kèm mã phiếu) đến màn hình sinh viên (*Student Screen*) mà không chờ phản hồi, rồi trả kết quả cho Academic Screen.
>
> Sau khi xử lý hết các học phần, Academic Screen tự làm mới danh sách phiếu đăng ký và hiển thị lại cho nhân viên giáo vụ.
>
> **Yêu cầu:**
> - **a.** Xác định Actor và Objects.
> - **b.** Xác định các Lifeline tham gia và Activation tương ứng.
> - **c.** Sử dụng Combined Fragment (`loop`, `alt`) để thể hiện các trường hợp xử lý.
> - **d.** Thể hiện đúng các loại message (*synchronous*, *asynchronous*, *return*, *self-message*).

**Trả lời:**
- **a. Actor & Objects:** Actor: `Academic Staff`. Objects: `Academic Screen`, `Server`, `Student Screen`.
- **b, c, d. Sequence Diagram:**

```mermaid
sequenceDiagram
    actor AS as Academic Staff
    participant AC as Academic Screen
    participant S as Server
    participant ST as Student Screen

    AS->>+AC: mở màn hình()
    AC->>+S: lấy DS phiếu chờ()
    S-->>-AC: DS phiếu
    AC-->>-AS: hiển thị DS phiếu

    AS->>+AC: chọn phiếu(mã)
    loop Với mỗi học phần trong phiếu
        alt Lớp còn chỗ
            AS->>AC: duyệt học phần()
            AC->>+S: cập nhật duyệt()
            S->>S: giảm số chỗ còn lại()
            S-->>-AC: kết quả
        else Lớp đã đầy
            AS->>AC: từ chối học phần()
            AC->>+S: báo lớp đầy()
            S-)+ST: báo chọn lớp khác(mã phiếu)
            deactivate ST
            S-->>-AC: kết quả
        end
    end
    AC->>AC: làm mới DS phiếu()
    AC-->>-AS: hiển thị DS mới
```

---

## D. Class Diagram

### Câu 34
> **Đề bài:** Hệ thống bán thiết bị điện tử trực tuyến được mô tả như sau:
>
> - **Sản phẩm (`Product`)** là lớp trừu tượng gồm mã, tên, giá; các thuộc tính này chỉ cho phép lớp con truy cập. Sản phẩm trưng bày (`StoreProduct`) và sản phẩm trong giỏ hàng (`CartProduct`) là hai loại `Product`.
> - **`StoreProduct`** có danh sách phụ kiện và danh sách màu có thể chọn. Phụ kiện (`Accessory`) gồm mã, tên, giá. Mỗi `StoreProduct` sở hữu 0 hoặc nhiều phụ kiện; khi `StoreProduct` bị xóa thì các phụ kiện của nó cũng bị xóa theo.
> - **Danh mục (`Catalog`)** gồm ít nhất một `StoreProduct`; `StoreProduct` không tồn tại độc lập ngoài danh mục.
> - **`CartProduct`** gồm danh sách phụ kiện đã chọn, số lượng, màu, thành tiền. `CartProduct` chỉ tham chiếu đến 0 hoặc nhiều phụ kiện, không sở hữu chúng.
> - **Đơn mua (`Purchase`)** gồm: mã đơn, ngày đặt, địa chỉ giao, danh sách `CartProduct`, trạng thái, tổng tiền, ghi chú. Đơn mua có thể thêm sản phẩm, xóa sản phẩm, xác nhận đơn, đổi trạng thái và hiển thị đơn. Mỗi đơn chứa ít nhất một `CartProduct`; `CartProduct` được tạo trong giỏ hàng nên vẫn tồn tại độc lập với đơn mua.
> - **Trạng thái đơn mua** là enumeration `PurchaseStates` gồm: `pending`, `shipping`, `delivered`, `cancelled`.
> - **Khách hàng (`Customer`)** có mã khách và danh sách đơn mua của mình (riêng tư); có thể tạo đơn và theo dõi đơn theo mã đơn. Mỗi khách tạo 0 hoặc nhiều đơn mua; mỗi đơn mua thuộc về đúng một khách.
> - **Cửa hàng (`Store`)** quản lý danh sách đơn mua: thêm đơn, xóa đơn, thông báo đơn đã giao. Mỗi `Store` quản lý ít nhất một đơn; đơn mua không tồn tại ngoài `Store`.
> - **`Renderer`** là một interface có hàm `render()`. `Purchase` và `Catalog` sử dụng interface này để gửi dữ liệu hiển thị lên trang web.
>
> **Yêu cầu:**
> - **a.** Xác định đầy đủ các Class với attributes và methods.
> - **b.** Xác định lớp trừu tượng, quan hệ kế thừa, Enumeration và Interface.
> - **c.** Thể hiện đúng các mối quan hệ.
> - **d.** Ghi rõ multiplicity trên các quan hệ.

**Trả lời:**
- **a. Danh sách Class (Attributes & Methods):**
  - `Product` *(abstract)*: `#id`, `#name`, `#price`.
  - `StoreProduct`: `-accessories: List<Accessory>`, `-availableColors: List<String>`.
  - `CartProduct`: `-selectedAccessories: List<Accessory>`, `-quantity`, `-color`, `-subtotal`.
  - `Accessory`: `-id`, `-name`, `-price`.
  - `Catalog`: `-products: List<StoreProduct>`.
  - `Purchase`: `-purchaseId`, `-orderDate`, `-shippingAddress`, `-items: List<CartProduct>`, `-state: PurchaseStates`, `-totalAmount`, `-note`; `+addProduct()`, `+removeProduct()`, `+confirmOrder()`, `+changeState()`, `+displayOrder()`.
  - `Customer`: `-customerId`, `-purchases: List<Purchase>`; `+createPurchase()`, `+trackPurchase(purchaseId)`.
  - `Store`: `-purchases: List<Purchase>`; `+addPurchase()`, `+removePurchase()`, `+notifyDelivered()`.
- **b. Lớp trừu tượng, Kế thừa, Enumeration & Interface:**
  - *Abstract Class:* `Product` (các thuộc tính `protected #` chỉ lớp con truy cập).
  - *Kế thừa (`Inheritance`):* `StoreProduct`, `CartProduct` kế thừa `Product`.
  - *Enumeration:* `PurchaseStates` (`pending`, `shipping`, `delivered`, `cancelled`).
  - *Interface:* `Renderer` (`+render()`).
- **c & d. Quan hệ & Multiplicity:**
  - `StoreProduct (1)` **Composition (`*--`)** `Accessory (0..*)` *(xóa `StoreProduct` xóa `Accessory`)*.
  - `Catalog (1)` **Composition (`*--`)** `StoreProduct (1..*)` *(không tồn tại ngoài `Catalog`)*.
  - `CartProduct (0..*)` **Association (`-->`)** `Accessory (0..*)` *(chỉ tham chiếu, không sở hữu)*.
  - `Purchase (0..1)` **Aggregation (`o--`)** `CartProduct (1..*)` *(`CartProduct` tồn tại độc lập trong giỏ hàng)*.
  - `Purchase` **Association (`-->`)** `PurchaseStates` *(dùng enum trạng thái)*.
  - `Customer (1)` **Association (`--`)** `Purchase (0..*)`.
  - `Store (1)` **Composition (`*--`)** `Purchase (1..*)` *(đơn mua không tồn tại ngoài `Store`)*.
  - `Purchase`, `Catalog` **Dependency (`..>`)** `Renderer` *(sử dụng interface để hiển thị)*.

```mermaid
classDiagram
    class Product {
        <<abstract>>
        #String id
        #String name
        #double price
    }
    class StoreProduct {
        -List~Accessory~ accessories
        -List~String~ availableColors
    }
    class CartProduct {
        -List~Accessory~ selectedAccessories
        -int quantity
        -String color
        -double subtotal
    }
    class Accessory {
        -String id
        -String name
        -double price
    }
    class Catalog {
        -List~StoreProduct~ products
    }
    class Purchase {
        -String purchaseId
        -Date orderDate
        -String shippingAddress
        -List~CartProduct~ items
        -PurchaseStates state
        -double totalAmount
        -String note
        +addProduct(CartProduct)
        +removeProduct(CartProduct)
        +confirmOrder()
        +changeState(PurchaseStates)
        +displayOrder()
    }
    class PurchaseStates {
        <<enumeration>>
        pending
        shipping
        delivered
        cancelled
    }
    class Customer {
        -String customerId
        -List~Purchase~ purchases
        +createPurchase() Purchase
        +trackPurchase(String purchaseId) Purchase
    }
    class Store {
        -List~Purchase~ purchases
        +addPurchase(Purchase)
        +removePurchase(String purchaseId)
        +notifyDelivered(String purchaseId)
    }
    class Renderer {
        <<interface>>
        +render()
    }

    Product <|-- StoreProduct
    Product <|-- CartProduct
    StoreProduct "1" *-- "0..*" Accessory
    Catalog "1" *-- "1..*" StoreProduct
    CartProduct "0..*" --> "0..*" Accessory
    Purchase "0..1" o-- "1..*" CartProduct
    Purchase --> PurchaseStates
    Customer "1" -- "0..*" Purchase
    Store "1" *-- "1..*" Purchase
    Purchase ..> Renderer
    Catalog ..> Renderer
```

---

### Câu 35
> **Đề bài:** Hệ thống cho thuê thiết bị quay phim được mô tả như sau:
>
> - **Thiết bị (`Equipment`)** là lớp trừu tượng gồm mã thiết bị, tên thiết bị, năm sản xuất; các thuộc tính này chỉ cho phép lớp con truy cập. Máy quay (`Camera`) và chân máy (`Tripod`) là hai loại `Equipment`.
> - **`Camera`** có độ phân giải và danh sách máy cụ thể. `Tripod` có chiều cao tối đa. Máy cụ thể (`CameraUnit`) gồm số serial và vị trí kho. Mỗi `Camera` sở hữu ít nhất một `CameraUnit`; khi `Camera` bị xóa thì các `CameraUnit` của nó cũng bị xóa theo.
> - **Bộ sưu tập (`Collection`)** gồm tên bộ sưu tập và danh sách thiết bị. Mỗi bộ sưu tập chứa 0 hoặc nhiều thiết bị, mỗi thiết bị có thể thuộc 0 hoặc nhiều bộ sưu tập; khi bộ sưu tập bị xóa, thiết bị vẫn còn.
> - **Phiếu thuê (`Rental`)** gồm: mã phiếu, ngày thuê, hạn trả, danh sách máy thuê, trạng thái. Phiếu thuê có thể thêm máy, xóa máy, gia hạn và đổi trạng thái. Mỗi phiếu chứa ít nhất một `CameraUnit`; `CameraUnit` tồn tại độc lập với phiếu thuê và theo thời gian có thể nằm trong 0 hoặc nhiều phiếu.
> - **Trạng thái phiếu thuê** là enumeration `RentalStatus` gồm: `reserved`, `renting`, `returned`, `overdue`.
> - **Khách thuê (`Renter`)** có mã khách và danh sách phiếu thuê của mình (riêng tư); có thể tạo phiếu và theo dõi phiếu theo mã phiếu. Mỗi khách tạo 0 hoặc nhiều phiếu; mỗi phiếu thuộc về đúng một khách.
> - **Cửa hàng (`RentalShop`)** quản lý danh sách phiếu thuê: thêm phiếu, xóa phiếu, thông báo quá hạn. Mỗi cửa hàng quản lý 0 hoặc nhiều phiếu; phiếu thuê không tồn tại ngoài cửa hàng.
> - **`Exportable`** là một interface có hàm `export()`. `Rental` và `Collection` hiện thực (*implement*) interface này.
>
> **Yêu cầu:**
> - **a.** Xác định đầy đủ các Class với attributes và methods.
> - **b.** Xác định lớp trừu tượng, quan hệ kế thừa, Enumeration và Interface.
> - **c.** Thể hiện đúng các mối quan hệ.
> - **d.** Ghi rõ multiplicity trên các quan hệ.

**Trả lời:**
- **a. Danh sách Class (Attributes & Methods):**
  - `Equipment` *(abstract)*: `#equipmentId`, `#name`, `#manufactureYear`.
  - `Camera`: `-resolution`, `-units: List<CameraUnit>`.
  - `Tripod`: `-maxHeight`.
  - `CameraUnit`: `-serialNumber`, `-warehouseLocation`.
  - `Collection`: `-name`, `-equipments: List<Equipment>`; `+export()`.
  - `Rental`: `-rentalId`, `-rentalDate`, `-dueDate`, `-units: List<CameraUnit>`, `-status: RentalStatus`; `+addUnit()`, `+removeUnit()`, `+extendRental()`, `+changeStatus()`, `+export()`.
  - `Renter`: `-renterId`, `-rentals: List<Rental>`; `+createRental()`, `+trackRental(rentalId)`.
  - `RentalShop`: `-rentals: List<Rental>`; `+addRental()`, `+removeRental()`, `+notifyOverdue()`.
- **b. Lớp trừu tượng, Kế thừa, Enumeration & Interface:**
  - *Abstract Class:* `Equipment` (các thuộc tính `protected #` chỉ lớp con truy cập).
  - *Kế thừa (`Inheritance`):* `Camera`, `Tripod` kế thừa `Equipment`.
  - *Enumeration:* `RentalStatus` (`reserved`, `renting`, `returned`, `overdue`).
  - *Interface:* `Exportable` (`+export()`).
- **c & d. Quan hệ & Multiplicity:**
  - `Camera (1)` **Composition (`*--`)** `CameraUnit (1..*)` *(xóa `Camera` xóa `CameraUnit`)*.
  - `Collection (0..*)` **Aggregation (`o--`)** `Equipment (0..*)` *(xóa `Collection` thiết bị vẫn còn)*.
  - `Rental (0..*)` **Aggregation (`o--`)** `CameraUnit (1..*)` *(`CameraUnit` tồn tại độc lập, có thể nằm trong 0..* phiếu theo thời gian)*.
  - `Rental` **Association (`-->`)** `RentalStatus` *(dùng enum trạng thái)*.
  - `Renter (1)` **Association (`--`)** `Rental (0..*)`.
  - `RentalShop (1)` **Composition (`*--`)** `Rental (0..*)` *(phiếu thuê không tồn tại ngoài cửa hàng)*.
  - `Rental`, `Collection` **Realization (`..|>`)** `Exportable` *(hiện thực interface)*.

```mermaid
classDiagram
    class Equipment {
        <<abstract>>
        #String equipmentId
        #String name
        #int manufactureYear
    }
    class Camera {
        -String resolution
        -List~CameraUnit~ units
    }
    class Tripod {
        -double maxHeight
    }
    class CameraUnit {
        -String serialNumber
        -String warehouseLocation
    }
    class Collection {
        -String name
        -List~Equipment~ equipments
        +export()
    }
    class Rental {
        -String rentalId
        -Date rentalDate
        -Date dueDate
        -List~CameraUnit~ units
        -RentalStatus status
        +addUnit(CameraUnit)
        +removeUnit(CameraUnit)
        +extendRental(Date newDueDate)
        +changeStatus(RentalStatus)
        +export()
    }
    class RentalStatus {
        <<enumeration>>
        reserved
        renting
        returned
        overdue
    }
    class Renter {
        -String renterId
        -List~Rental~ rentals
        +createRental() Rental
        +trackRental(String rentalId) Rental
    }
    class RentalShop {
        -List~Rental~ rentals
        +addRental(Rental)
        +removeRental(String rentalId)
        +notifyOverdue(String rentalId)
    }
    class Exportable {
        <<interface>>
        +export()
    }

    Equipment <|-- Camera
    Equipment <|-- Tripod
    Camera "1" *-- "1..*" CameraUnit
    Collection "0..*" o-- "0..*" Equipment
    Rental "0..*" o-- "1..*" CameraUnit
    Rental --> RentalStatus
    Renter "1" -- "0..*" Rental
    RentalShop "1" *-- "0..*" Rental
    Exportable <|.. Rental
    Exportable <|.. Collection
```

