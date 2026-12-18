# ĐÁP ÁN PHẦN II. BÀI TẬP — CÔNG NGHỆ PHẦN MỀM

> **Tài liệu nguồn:** [CNPM_OnTap_TongHop_2.md](CNPM_OnTap_TongHop_2.md) (Câu 25 – Câu 35).

---

## A. Phân loại và đặc tả yêu cầu

### Câu 25
> **Đề bài:** Một trung tâm ngoại ngữ muốn xây dựng hệ thống đăng ký khóa học trực tuyến. Học viên gồm thiếu nhi (phụ huynh đăng ký thay), sinh viên và người đi làm. Các yêu cầu:
> - R1. Học viên có thể tìm khóa học theo tên hoặc theo trình độ.
> - R2. Nhân viên giáo vụ có thể xếp và điều chỉnh lịch học.
> - R3. Trang danh sách khóa học phải hiển thị trong vòng 2 giây.
> - R4. Phụ huynh có thể xem điểm và tình hình chuyên cần của con.
> - R5. Hệ thống phải tuân thủ quy định của pháp luật về bảo vệ dữ liệu cá nhân của trẻ em.
> - R6. Hệ thống phải sẵn sàng từ 6h đến 23h hằng ngày; tổng thời gian ngừng hoạt động trong khung giờ này không quá 5 phút mỗi tháng.
> - R7. Kế toán có thể xuất báo cáo học phí theo tháng và theo quý.
> - R8. Giao diện phải đẹp và dễ sử dụng.
>
> **Yêu cầu:** a) Phân loại FR/NFR (Product, Organisational, External). b) Chỉ ra yêu cầu chưa kiểm chứng được, viết lại cho đo lường được và đề xuất thêm 1 NFR về Usability.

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
> **Đề bài:** Một hãng xe khách liên tỉnh muốn xây dựng ứng dụng đặt vé trực tuyến. Hành khách thuộc nhiều độ tuổi, nhiều người ít dùng ứng dụng di động và thường đặt vé khi đang ở ngoài đường. Các yêu cầu:
> - R1. Hệ thống phải xác nhận đặt vé trong vòng 3 giây khi có 500 hành khách đặt vé đồng thời.
> - R2. Hành khách có thể tìm chuyến xe theo điểm đi, điểm đến và ngày khởi hành.
> - R3. Hành khách có thể hủy vé trước giờ khởi hành ít nhất 4 giờ.
> - R4. Mã nguồn và tài liệu phải tuân theo chuẩn phát triển phần mềm nội bộ của hãng xe.
> - R5. Tài xế có thể xem danh sách hành khách của chuyến xe.
> - R6. Ứng dụng phải hoạt động tin cậy và hiếm khi gặp lỗi.
> - R7. Hệ thống phải tuân thủ quy định của pháp luật về hóa đơn điện tử.
> - R8. Nhân viên phòng vé có thể đặt vé thay cho hành khách gọi điện đến.
>
> **Yêu cầu:** a) Phân loại FR/NFR. b) Chỉ ra yêu cầu chưa kiểm chứng được, viết lại và đề xuất thêm 1 NFR Usability.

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
> **Đề bài:** Một chuỗi phòng tập thể thao muốn xây dựng ứng dụng cho hội viên. Hội viên gồm người trẻ, người trung niên và người lớn tuổi; nhiều người dùng ứng dụng bằng một tay trong lúc tập. Các yêu cầu:
> - R1. Hội viên có thể đặt chỗ lớp tập theo khung giờ.
> - R2. Mật khẩu và chỉ số sức khỏe của hội viên phải được mã hóa khi lưu trữ và khi truyền qua mạng.
> - R3. Huấn luyện viên có thể cập nhật giáo án tập của hội viên.
> - R4. Ứng dụng phải phản hồi nhanh ngay cả trong giờ cao điểm.
> - R5. Phần mềm phải được bàn giao thành 3 đợt theo quy trình quản lý dự án của công ty chủ quản.
> - R6. Quản lý có thể xem thống kê lượt hội viên đến tập theo ngày và theo tuần.
> - R7. Hệ thống phải tuân thủ quy định của pháp luật về bảo vệ dữ liệu sức khỏe cá nhân.
> - R8. Hệ thống gửi thông báo nhắc lịch cho hội viên trước giờ tập 2 giờ.
>
> **Yêu cầu:** a) Phân loại FR/NFR. b) Chỉ ra yêu cầu chưa kiểm chứng được, viết lại và đề xuất thêm 1 NFR Usability.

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
> **Đề bài:** Sau khi chọn hàng, khách mua hàng sử dụng quầy tự thanh toán của siêu thị (*Checkout*). Mỗi lần thanh toán, hệ thống luôn phải tính khuyến mãi và tổng tiền của giỏ hàng. Khách có thể chọn thanh toán bằng tiền mặt (nhân viên thu ngân nhận tiền và xác nhận trên hệ thống) hoặc bằng thẻ/ví điện tử (giao dịch được xử lý qua dịch vụ thanh toán của bên thứ ba). Ngoài ra, khách có thể tùy chọn yêu cầu xuất hóa đơn điện tử và tích điểm thành viên.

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
    UC_CO -. "<<include>>" .-> UC_KM
    UC_CO -. "<<include>>" .-> UC_TT
    UC_CO -. "<<include>>" .-> UC_PAY

    UC_CASH --|> UC_PAY
    UC_CARD --|> UC_PAY

    UC_INV -. "<<extend>>" .-> UC_CO
    UC_PTS -. "<<extend>>" .-> UC_CO

    UC_CASH --- TN
    UC_CARD --- PG
```

---

### Câu 29
> **Đề bài:** Sau khi sạc xe, tài xế sử dụng màn hình tại trạm sạc xe điện để thanh toán (*Checkout*). Mỗi lần thanh toán, hệ thống luôn phải tính lượng điện đã sạc và phí sạc. Tài xế có thể chọn thanh toán bằng tiền mặt (nhân viên trạm sạc nhận tiền và xác nhận trên hệ thống) hoặc bằng thẻ/ví điện tử (giao dịch được xử lý qua dịch vụ thanh toán của bên thứ ba). Ngoài ra, tài xế có thể tùy chọn yêu cầu xuất hóa đơn điện tử và báo cáo sự cố của trụ sạc.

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
    UC_CO -. "<<include>>" .-> UC_EL
    UC_CO -. "<<include>>" .-> UC_FEE
    UC_CO -. "<<include>>" .-> UC_PAY

    UC_CASH --|> UC_PAY
    UC_CARD --|> UC_PAY

    UC_INV -. "<<extend>>" .-> UC_CO
    UC_ERR -. "<<extend>>" .-> UC_CO

    UC_CASH --- NV
    UC_CARD --- PG
```

---

### Câu 30
> **Đề bài:** Khi trả xe máy thuê, khách thuê xe sử dụng ki-ốt tự phục vụ tại cửa hàng (*Return Motorbike*). Mỗi lần trả xe, hệ thống luôn phải tính tổng tiền thuê, đồng thời luôn phải cập nhật trạng thái của xe. Khách có thể chọn thanh toán bằng tiền mặt (nhân viên cửa hàng nhận tiền và xác nhận trên hệ thống) hoặc bằng thẻ/ví điện tử (giao dịch được xử lý qua dịch vụ thanh toán của bên thứ ba). Ngoài ra, khách có thể tùy chọn yêu cầu xuất hóa đơn điện tử và đặt xe về khách sạn (yêu cầu được gửi đến hệ thống của hãng taxi đối tác).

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
    UC_RET -. "<<include>>" .-> UC_FEE
    UC_RET -. "<<include>>" .-> UC_UPD
    UC_RET -. "<<include>>" .-> UC_PAY

    UC_CASH --|> UC_PAY
    UC_CARD --|> UC_PAY

    UC_INV -. "<<extend>>" .-> UC_RET
    UC_TAXI -. "<<extend>>" .-> UC_RET

    UC_CASH --- NV
    UC_CARD --- PG
    UC_TAXI --- TX
```

---

## C. Sequence Diagram

### Câu 31
> **Đề bài:** Thợ sửa xe (*Mechanic*) mở màn hình xưởng (*Workshop Screen*). Workshop Screen lấy danh sách phiếu sửa chữa đang chờ từ Server và hiển thị. Thợ chọn một phiếu; lặp qua từng hạng mục:
> - Nếu còn đủ phụ tùng: cập nhật "đang sửa" (Server trả kết quả) → sửa xong cập nhật "đã xong" → Server gửi thông báo bất đồng bộ (kèm biển số xe) đến Advisor Screen rồi trả kết quả cho Workshop Screen.
> - Ngược lại (hết phụ tùng): báo cáo thiếu phụ tùng → Server tự gọi hàm cập nhật danh sách phụ tùng cần đặt → trả kết quả cho Workshop Screen.
> Sau khi xử lý hết, Workshop Screen tự làm mới danh sách phiếu và hiển thị lại cho thợ.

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

    M->>+WS: mở màn hình xưởng()
    WS->>+S: lấyDanhSáchPhiếuChờ()
    S-->>-WS: trả về danh sách phiếu
    WS-->>-M: hiển thị danh sách phiếu

    M->>+WS: chọnPhiếuSửaChữa(mãPhiếu)
    loop Với mỗi hạng mục trong phiếu
        alt Còn đủ phụ tùng
            M->>WS: cậpNhậtTrạngThái("đang sửa")
            WS->>+S: updateItemStatus(id, "đang sửa")
            S-->>-WS: kết quả cập nhật
            M->>WS: cậpNhậtTrạngThái("đã xong")
            WS->>+S: updateItemStatus(id, "đã xong")
            S-)AS: thôngBáoHoànThành(hạngMục, biểnSốXe)
            S-->>-WS: kết quả cập nhật
        else Hết phụ tùng
            M->>WS: đánhDấuThiếuPhụTùng(id)
            WS->>+S: reportMissingParts(id)
            S->>S: cậpNhậtDSPhụTùngCầnĐặt()
            S-->>-WS: kết quả báo cáo
        end
    end
    WS->>WS: làmMớiDanhSáchPhiếu()
    WS-->>-M: hiển thị danh sách phiếu mới
```

---

### Câu 32
> **Đề bài:** Nhân viên giao hàng (*Shipper*) mở *Delivery App*, lấy danh sách chuyến giao từ Server, chọn 1 chuyến và lặp qua từng kiện hàng:
> - Liên lạc được người nhận: cập nhật "đang giao" → giao xong cập nhật "đã giao" → Server gửi thông báo bất đồng bộ (kèm mã đơn) đến Shop Screen → trả kết quả cho Delivery App.
> - Không liên lạc được: báo cáo giao thất bại → Server tự gọi hàm xếp lại lịch giao → trả kết quả cho Delivery App.
> Xong hết, Delivery App tự làm mới danh sách chuyến giao và hiển thị lại cho Shipper.

**Trả lời:**
- **a. Actor & Objects:** Actor: `Shipper`. Objects: `Delivery App`, `Server`, `Shop Screen`.
- **b, c, d. Sequence Diagram:**

```mermaid
sequenceDiagram
    actor SH as Shipper
    participant DA as Delivery App
    participant S as Server
    participant SS as Shop Screen

    SH->>+DA: mở ứng dụng giao hàng()
    DA->>+S: lấyDanhSáchChuyếnGiaoChờ()
    S-->>-DA: trả về danh sách chuyến giao
    DA-->>-SH: hiển thị danh sách chuyến giao

    SH->>+DA: chọnChuyếnGiao(mãChuyến)
    loop Với mỗi kiện hàng trong chuyến
        alt Liên lạc được với người nhận
            SH->>DA: cậpNhậtTrạngThái("đang giao")
            DA->>+S: updatePackageStatus(id, "đang giao")
            S-->>-DA: kết quả cập nhật
            SH->>DA: cậpNhậtTrạngThái("đã giao")
            DA->>+S: updatePackageStatus(id, "đã giao")
            S-)SS: thôngBáoGiaoThànhCông(mãĐơn)
            S-->>-DA: kết quả cập nhật
        else Không liên lạc được
            SH->>DA: đánhDấuGiaoThấtBại(id)
            DA->>+S: reportDeliveryFailed(id)
            S->>S: xếpLạiLịchGiao(id)
            S-->>-DA: kết quả báo cáo
        end
    end
    DA->>DA: làmMớiDanhSáchChuyếnGiao()
    DA-->>-SH: hiển thị danh sách mới
```

---

### Câu 33
> **Đề bài:** Nhân viên giáo vụ (*Academic Staff*) mở *Academic Screen*, lấy danh sách phiếu đăng ký học phần đang chờ từ Server, chọn 1 phiếu và lặp qua từng học phần:
> - Lớp còn chỗ: duyệt học phần → Server tự gọi hàm giảm số chỗ còn lại → trả kết quả cho Academic Screen.
> - Lớp đã đầy: từ chối học phần → Server gửi thông báo bất đồng bộ đề nghị chọn lớp khác (kèm mã phiếu) đến Student Screen → trả kết quả cho Academic Screen.
> Xong hết, Academic Screen tự làm mới danh sách phiếu đăng ký và hiển thị lại.

**Trả lời:**
- **a. Actor & Objects:** Actor: `Academic Staff`. Objects: `Academic Screen`, `Server`, `Student Screen`.
- **b, c, d. Sequence Diagram:**

```mermaid
sequenceDiagram
    actor AS as Academic Staff
    participant AC as Academic Screen
    participant S as Server
    participant ST as Student Screen

    AS->>+AC: mở màn hình giáo vụ()
    AC->>+S: lấyDSPhiếuĐăngKýChờ()
    S-->>-AC: trả về danh sách phiếu
    AC-->>-AS: hiển thị danh sách phiếu

    AS->>+AC: chọnPhiếuDuyệt(mãPhiếu)
    loop Với mỗi học phần trong phiếu
        alt Lớp còn chỗ
            AS->>AC: duyệtHọcPhần(mãHP)
            AC->>+S: approveCourse(mãPhiếu, mãHP)
            S->>S: giảmSốChỗCònLại(mãLớp)
            S-->>-AC: kết quả duyệt
        else Lớp đã đầy
            AS->>AC: từChốiHọcPhần(mãHP)
            AC->>+S: reportClassFull(mãPhiếu, mãHP)
            S-)ST: thôngBáoChọnLớpKhác(mãPhiếu)
            S-->>-AC: kết quả từ chối
        end
    end
    AC->>AC: làmMớiDSPhiếuĐăngKý()
    AC-->>-AS: hiển thị danh sách mới
```

---

## D. Class Diagram

### Câu 34
> **Đề bài:** Hệ thống bán thiết bị điện tử trực tuyến gồm: `Product` (abstract), `StoreProduct`, `CartProduct`, `Accessory`, `Catalog`, `Purchase`, `PurchaseStates` (enum), `Customer`, `Store`, `Renderer` (interface).

**Trả lời:**
- **a & b. Thành phần chính:**
  - *Abstract Class:* `Product` (`#id`, `#name`, `#price` — `protected`).
  - *Kế thừa:* `StoreProduct`, `CartProduct` kế thừa `Product`.
  - *Enumeration:* `PurchaseStates` (`pending`, `shipping`, `delivered`, `cancelled`).
  - *Interface:* `Renderer` (`+render()`). `Purchase` và `Catalog` **sử dụng** (`Dependency ..>`) `Renderer`.
- **c & d. Quan hệ & Multiplicity:**
  - `StoreProduct "1" *-- "0..*" Accessory` (Composition — xóa `StoreProduct` xóa `Accessory`).
  - `Catalog "1" *-- "1..*" StoreProduct` (Composition — không tồn tại ngoài `Catalog`).
  - `CartProduct "0..*" --> "0..*" Accessory` (Association — chỉ tham chiếu, không sở hữu).
  - `Purchase "0..*" o-- "1..*" CartProduct` (Aggregation — `CartProduct` tồn tại độc lập).
  - `Customer "1" -- "0..*" Purchase` (Association).
  - `Store "1" *-- "1..*" Purchase` (Composition — không tồn tại ngoài `Store`).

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
    Purchase "0..*" o-- "1..*" CartProduct
    Purchase --> PurchaseStates
    Customer "1" -- "0..*" Purchase
    Store "1" *-- "1..*" Purchase
    Purchase ..> Renderer
    Catalog ..> Renderer
```

---

### Câu 35
> **Đề bài:** Hệ thống cho thuê thiết bị quay phim gồm: `Equipment` (abstract), `Camera`, `Tripod`, `CameraUnit`, `Collection`, `Rental`, `RentalStatus` (enum), `Renter`, `RentalShop`, `Exportable` (interface).

**Trả lời:**
- **a & b. Thành phần chính:**
  - *Abstract Class:* `Equipment` (`#equipmentId`, `#name`, `#manufactureYear` — `protected`).
  - *Kế thừa:* `Camera`, `Tripod` kế thừa `Equipment`.
  - *Enumeration:* `RentalStatus` (`reserved`, `renting`, `returned`, `overdue`).
  - *Interface:* `Exportable` (`+export()`). `Rental` và `Collection` **hiện thực** (`Realization <|..`) `Exportable`.
- **c & d. Quan hệ & Multiplicity:**
  - `Camera "1" *-- "1..*" CameraUnit` (Composition — xóa `Camera` xóa `CameraUnit`).
  - `Collection "0..*" o-- "0..*" Equipment` (Aggregation — xóa `Collection` thiết bị vẫn còn).
  - `Rental "0..*" o-- "1..*" CameraUnit` (Aggregation — `CameraUnit` tồn tại độc lập, có thể nằm trong 0..* phiếu theo thời gian).
  - `Renter "1" -- "0..*" Rental` (Association).
  - `RentalShop "1" *-- "0..*" Rental` (Composition — phiếu thuê không tồn tại ngoài cửa hàng).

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
