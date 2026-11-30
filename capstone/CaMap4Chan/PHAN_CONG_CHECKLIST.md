# Checklist Phân Công Công Việc · Nhóm `CaMap4Chan` (3 thành viên)

- **Ca được giao:** `Ca 1 · Mars Climate Orbiter (NASA, 1999)`
- **Tên repo chuẩn cần nộp (theo `README.md`):** `K5-L3-Track5-DAY01-CaMap4Chan-DataGovernance`
- **Thư mục bài nộp:** `TEAM.md` (ở gốc repo) + `capstone/CaMap4Chan/` (`REPORT.md`, `cam-ket-nhom.md`, `ban-do-vai-tro.md`)

---

## Sơ đồ ghép 5 vai Handout 06 cho nhóm 3 người

| Thành viên | Vai trò gộp | Trách nhiệm chính | Người kiểm chéo |
|---|---|---|---|
| **TV1 (Bùi Đặng Nhật Nguyên)** | **Trưởng nhóm (A)** + **Người trình bày** | Giữ đồng hồ, chốt quyết định nhóm khi bất đồng (`A`), dựng Dòng thời gian + Câu 1–3 Phần A, Thẻ 1, `cam-ket-nhom.md`, Tóm tắt lãnh đạo, chạy kiểm tra nộp bài, trình bày 2 phút. | TV2 |
| **TV2 (Nguyễn Hoàng Gia An)** | **Steward dữ liệu** + **Phụ trách rủi ro AI** | Giữ nhất quán thuật ngữ & bằng chứng, làm Câu 5–6 Phần A (Vai trò + Kiểu hỏng + Dấu hiệu), Thẻ 2, cột *Bảng doanh thu theo kênh* (`ban-do-vai-tro.md`), rà 4 tiêu chí thẻ kiểm soát. | TV3 |
| **TV3 ([Thành viên 3])** | **Phụ trách quyền riêng tư** *(+ Kiểm toán chi phí & Rubric)* | Đối chiếu Luật `60/2024` & `91/2025`, làm Câu 7 Phần A (3 loại chi phí + giả định), Thẻ 3, cột *Bảng dữ liệu chuyến đi* (`ban-do-vai-tro.md`), kiểm PII & chấm thử `Rubric.md`. | TV1 |

---

## Giai đoạn 0 · Thiết lập Repo & Quy tắc bắt buộc

- [x] **TV1:** Tạo repo mới trên GitHub của nhóm đúng tên `K5-L3-Track5-DAY01-CaMap4Chan-DataGovernance` (theo quy ước trong `README.md`), mời TV2 và TV3 làm Collaborator.
- [x] **TV1:** Đổi remote `origin` ở máy cục bộ về repo của nhóm và push nhánh `main` ban đầu lên.
- [ ] **Cả 3:** Điền họ tên thật, MSSV thật và tên lớp của mình vào [`TEAM.md`](../../TEAM.md) *(TV1 Bùi Đặng Nhật Nguyên & TV2 Nguyễn Hoàng Gia An đã điền xong; còn **TV3** điền tên/MSSV)*.
- [x] **TV1:** Xác nhận chạy `python scripts/prepare_data.py` và `python check_setup.py` báo `Sẵn sàng`.
- [x] **Cả 3:** Cam kết **không sửa** `data/`, `data/MANIFEST.json`, `labkit/`.

---

## Giai đoạn 1 · Đọc hồ sơ & Chốt lõi Ca 1 · Mars Climate Orbiter *(Cả 3 cùng làm · 5–10 phút)*

> **Tài liệu nguồn cần đọc:**
> - [`docs/ho-so-ca/mars-climate-orbiter.md`](../../docs/ho-so-ca/mars-climate-orbiter.md)
> - [`docs/handouts/04-vong-3-the-ca.md`](../../docs/handouts/04-vong-3-the-ca.md)
> - [`docs/handouts/05-lab-phieu-mo-xe.md`](../../docs/handouts/05-lab-phieu-mo-xe.md)
> - [`docs/lab/lab-ngay-1.html`](../../docs/lab/lab-ngay-1.html) (mở bằng trình duyệt để xem các dữ kiện đánh mã `D1–D7` và dùng bộ tự kiểm)

- [x] **Cả 3:** Đọc hết 7 dữ kiện (`D1–D7`) của Ca 1 và phân biệt đâu là **lỗi kỹ thuật**, đâu là **chuỗi 3 bước** (*Lỗi tồn tại → Có người thấy → Một quyết định chính thức được ra*).
- [x] **Cả 3:** Thống nhất **chuỗi 3 bước đứt ở đâu** và trích chính xác dữ kiện chứng minh.
- [x] **Cả 3:** Thống nhất **Quyết định bị thiếu** (tiêu chí **20 điểm** — viết thành một quyết định cụ thể: *ai lẽ ra phải quyết điều gì*, **không** viết "lỗi đổi đơn vị" hay "lỗi kỹ thuật").
- [x] **Cả 3:** Thống nhất văn phong **blameless**: dùng **chức danh**, không đổ lỗi cá nhân.

---

## Giai đoạn 2 · Chia việc song song Lab Phần A (`REPORT.md` · 15 phút)

- [x] **TV1 — Dòng thời gian + Câu 1, 2, 3, 4 (sau khi cả nhóm chốt Câu 4):**
  - [x] Dựng bảng *Dòng thời gian* đủ các mốc: `Lỗi bắt đầu` → `Có người thấy` → `Được xử lý / Hậu quả`, tính rõ **độ trễ phát hiện** (~5 tháng).
  - [x] Viết Câu 1 (tóm tắt 1 câu), Câu 2 (lỗi tồn tại), Câu 3 (ai thấy, khi nào), Câu 4 (quyết định đã không được ra).
  - [x] Mỗi câu đều gắn bằng chứng trỏ tới ngày, nguồn (`mars-climate-orbiter.md`, `D1..D7`).
- [x] **TV2 — Câu 5 (Vai trò) & Câu 6 (Kiểu hỏng):**
  - [x] Câu 5 (15 điểm): Chọn đúng `Owner`, ghi **đúng một chức danh cụ thể** (*Giám đốc quản lý sứ mệnh Mars Climate Orbiter*) và giải thích **vì sao**.
  - [x] Câu 6 (10 điểm): Chọn *Kiểu 2 · Chính sách không ai thực thi* kèm **dấu hiệu đo được từ trước** có nguồn/ngày giờ.
- [x] **TV3 — Câu 7 (Chi phí sự cố 3 loại):**
  - [x] Xếp các khoản chi phí vào 3 loại: **Thiệt hại trực tiếp** (`125–330 triệu USD`), **Chi phí làm lại** (`0,3–1 triệu USD / 2.000–5.000 giờ-người`), **Cơ hội bị lỡ** (`~1 năm sao Hỏa / ≈687 ngày Trái Đất`).
  - [x] Phân biệt rạch ròi con số nguồn công khai với ước đoán có **khoảng giá trị** và **giả định** rõ ràng.

---

## Giai đoạn 3 · Chia việc song song Lab Phần B: 3 Thẻ Kiểm Soát (`REPORT.md` · 15–20 phút)

- [x] **TV1 viết Thẻ 1:** *Cổng kiểm định đơn vị dữ liệu giao diện tự động (Interface Unit Schema Gate)* tại *Điểm hai hệ thống trao đổi số liệu*.
- [x] **TV2 viết Thẻ 2:** *Ngưỡng kích hoạt phiếu bất thường quỹ đạo tự động (Mandatory Anomaly Escalation Gate)* tại *Dùng dữ liệu*.
- [x] **TV3 viết Thẻ 3:** *Cổng kiểm thử tích hợp đầu-cuối và ký duyệt đặc tả trước phát hành (End-to-End Interface Release Gate)* tại *Tạo hoặc thu thập dữ liệu*.
- [x] **Đủ 4 tiêu chí + bài toán kinh tế ở cả 3 thẻ** (kiểm tra tự động qua `lab-ngay-1.html`: `0 lỗi`, `0 cảnh báo`, `3/3 thẻ đạt`).
- [x] **Đổi chéo soi lỗi, chọn kiểm soát đề cử (Thẻ 1 chặn tận gốc Bước 1) & TV1 viết *Tóm tắt cho lãnh đạo* (<= 3 câu).**

---

## Giai đoạn 4 · Capstone CaseCo (`cam-ket-nhom.md` & `ban-do-vai-tro.md` · 35 phút)

- [x] **TV1 — `cam-ket-nhom.md`:** Điền đủ 5 mục Bước 2.
- [x] **TV2 — `ban-do-vai-tro.md` (cột *Bảng doanh thu theo kênh*):** Điền đủ 11 dòng + ánh xạ Luật 60/2024.
- [x] **TV3 — `ban-do-vai-tro.md` (cột *Bảng dữ liệu chuyến đi*):** Điền đủ 11 dòng + ánh xạ Luật 60/2024 & Luật 91/2025.
- [x] **Cả 3 — Tick đủ 5 ô tự kiểm Handout 06.**

---

## Giai đoạn 5 · Nghiệm thu, Nộp bài & Cá nhân

- [ ] **Cả 3 — Hoàn thiện `TEAM.md` mục `INDIVIDUAL`:** TV1 & TV2 đã hoàn thành; còn **TV3** tự điền `Phần tôi đã đóng góp` và `Điều tôi học được` *(và thay `[Thành viên 3]` trong `REPORT.md`, `cam-ket-nhom.md`)*.
- [x] **TV3 — Chấm thử `REPORT.md` theo [`Rubric.md`](../../Rubric.md):** Đủ 7 tiêu chí, không dùng trùng bằng chứng, Câu 4 rõ quyết định bị thiếu.
- [x] **TV1 — Chạy lệnh kiểm tra hình thức:** `L.check_submission('capstone/CaMap4Chan')` in `[OK]` đủ 3 tệp và `Sẵn sàng nộp`.
- [x] **TV1 — Kiểm tra `git status` & đảm bảo `data/`, `data/MANIFEST.json`, `labkit/` nguyên vẹn.**
- [x] **TV1 — Chuẩn bị trình bày 2 phút:** Hoàn thiện slide HTML tương tác [`demo-2phut.html`](demo-2phut.html) cho Thẻ 1 (`http://localhost:8765/demo-2phut.html`).
- [ ] **Mỗi cá nhân (TV1, TV2, TV3) — Phiếu ra lớp (0/1/2 điểm):** Mỗi bạn tự nộp phiếu ra lớp cá nhân (1 quyết định cụ thể + 1 chức danh phía nghiệp vụ + 1 câu lý do).
