# ÔN THI CUỐI KỲ — CÔNG NGHỆ PHẦN MỀM (`841047`)

Tài liệu tổng hợp đề cương ôn tập, đề thi các năm và đáp án ngắn gọn, trọng tâm (kèm sơ đồ UML/DFD/ERD).

---

## Lộ trình ôn tập ưu tiên

> **Chiến lược:** Tập trung **85–90% thời gian** vào **Đề cương ôn tập tổng hợp** + **Đề HK1 2025–2026** (khớp form đề mới nhất gần như 100%, không dùng tài liệu).

### Giai đoạn 1 — Ăn chắc phần Bài tập UML (~5–6 điểm)
Tập trung nắm vững ký hiệu, cấu trúc câu trả lời `a, b, c, d` và tự vẽ tay lại các sơ đồ:
- [x] **Use Case Diagram:** Actor chính/phụ, `<<include>>`, `<<extend>>`, Generalization → Câu 28–30 ([DapAn_BaiTap.md](DapAn_BaiTap.md)) + Câu 4 ([DapAn_2025_2026.md](DeThiCacNam/2025-2026/DapAn_2025_2026.md)).
- [ ] **Sequence Diagram:** Actor/Objects, Lifeline/Activation, `loop`/`alt`, synchronous/asynchronous/return/self-message → Câu 31–33 ([DapAn_BaiTap.md](DapAn_BaiTap.md)) + Câu 5 ([DapAn_2025_2026.md](DeThiCacNam/2025-2026/DapAn_2025_2026.md)).
- [ ] **Class Diagram:** Abstract class, Inheritance, Enumeration, Interface (`uses ..>` vs `implement ..|>`), Composition (`*--`), Aggregation (`o--`), Multiplicity → Câu 34–35 ([DapAn_BaiTap.md](DapAn_BaiTap.md)) + Câu 6 ([DapAn_2025_2026.md](DeThiCacNam/2025-2026/DapAn_2025_2026.md)).
- [ ] **Phân loại & đặc tả yêu cầu:** FR vs NFR (*Product / Organisational / External*), viết lại yêu cầu đo lường được, đề xuất Usability → Câu 25–27 ([DapAn_BaiTap.md](DapAn_BaiTap.md)).

### Giai đoạn 2 — Học thuộc ý chính Lý thuyết (~3–4 điểm)
- [ ] **Quy trình & Agile / Scrum / XP:** Waterfall, Incremental, Plan-driven vs Agile, 4 hoạt động cơ bản, Verification vs Validation, vai trò Scrum, 5 giá trị & thực hành XP, tính velocity/story → Câu 4, 8, 10, 12, 14, 16, 17, 20, 24 ([DapAn_LyThuyet.md](DapAn_LyThuyet.md)) + Câu 1–3 ([DapAn_2025_2026.md](DeThiCacNam/2025-2026/DapAn_2025_2026.md)).
- [ ] **Kiến trúc phần mềm & Thiết kế:** Pipe & Filter, Layered (4 lớp), MVC, Repository vs Client–Server, 4+1 View, NFR ảnh hưởng kiến trúc, Cohesion & Coupling → Câu 1, 2, 3, 6, 9, 15, 19, 22 ([DapAn_LyThuyet.md](DapAn_LyThuyet.md)).
- [ ] **Kỹ thuật yêu cầu & Đặc tả Use Case:** Stakeholder, Interviewing vs Ethnography, User vs System Requirements, FR vs NFR, Thẩm định yêu cầu (5 kiểm tra, 3 kỹ thuật), Quản lý thay đổi yêu cầu, Đặc tả Use Case → Câu 5, 7, 11, 13, 18, 21, 23 ([DapAn_LyThuyet.md](DapAn_LyThuyet.md)).

### Giai đoạn 3 — Củng cố (nếu còn dư thời gian)
- [ ] Làm nhanh 12 câu trắc nghiệm + câu so sánh Waterfall vs Incremental ở [DapAn_2023_2024.md](DeThiCacNam/2023-2024/DapAn_2023_2024.md).
- [ ] *(Tham khảo thêm, không ưu tiên)* Đề 2022–2023 và 2020–2021 thuộc chương trình cũ (DFD, ERD, bảng biến cố).

---

## Mẹo nhớ nhanh ký hiệu Class Diagram khi vẽ tay
| Quan hệ | Ký hiệu | Ghi nhớ nhanh |
| :--- | :---: | :--- |
| **Association** | `────` / `───>` | Liên kết bình thường |
| **Dependency (`uses`)** | `- - ->` | Sử dụng / gọi dịch vụ tạm thời (mũi tên nhọn nét đứt) |
| **Realization (`implement`)** | `- - -▷` | Hiện thực interface (tam giác rỗng nét đứt) |
| **Inheritance** | `───▷` | Kế thừa lớp (tam giác rỗng nét liền) |
| **Aggregation** | `◇───` | Tập hợp — xóa cha, con vẫn sống (thoi rỗng phía cha) |
| **Composition** | `◆───` | Hợp thành — xóa cha, con bị xóa theo (thoi đen phía cha) |

---

## Mục lục tài liệu trong Repo

### Đề ôn tập tổng hợp
- Đề gốc (Markdown): [CNPM_OnTap_TongHop_2.md](CNPM_OnTap_TongHop_2.md) | PDF: [CNPM_OnTap_TongHop_2.pdf](CNPM_OnTap_TongHop_2.pdf)
- Đáp án Phần I (Lý thuyết, Câu 1–24): [DapAn_LyThuyet.md](DapAn_LyThuyet.md)
- Đáp án Phần II (Bài tập, Câu 25–35): [DapAn_BaiTap.md](DapAn_BaiTap.md)

### Đề thi các năm
| Năm học | Đề thi | Đáp án | Mức ưu tiên |
| :--- | :--- | :--- | :---: |
| **HK1, 2025–2026** | [DeThi_2025_2026.md](DeThiCacNam/2025-2026/DeThi_2025_2026.md) | [DapAn_2025_2026.md](DeThiCacNam/2025-2026/DapAn_2025_2026.md) | **Rất cao** |
| **HK1, 2023–2024** | [DeThi_2023_2024.md](DeThiCacNam/2023-2024/DeThi_2023_2024.md) | [DapAn_2023_2024.md](DeThiCacNam/2023-2024/DapAn_2023_2024.md) | Trung bình |
| **HK2, 2022–2023** | [DeThi_2022_2023.md](DeThiCacNam/2022-2023/DeThi_2022_2023.md) | [DapAn_2022_2023.md](DeThiCacNam/2022-2023/DapAn_2022_2023.md) | Thấp (form cũ) |
| **HK1, 2020–2021** | [DeThi_2020_2021.md](DeThiCacNam/2020-2021/DeThi_2020_2021.md) | [DapAn_2020_2021.md](DeThiCacNam/2020-2021/DapAn_2020_2021.md) | Thấp (form cũ) |

