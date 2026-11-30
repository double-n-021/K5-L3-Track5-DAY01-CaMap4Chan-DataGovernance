# Checklist Phân Công Công Việc · Nhóm `CaMap4Chan` (3 thành viên)

- **Ca được giao:** `Ca 1 · Mars Climate Orbiter (NASA, 1999)`
- **Tên repo chuẩn cần nộp (theo `README.md`):** `K5-L3-Track5-DAY01-CaMap4Chan-DataGovernance`
- **Thư mục bài nộp:** `TEAM.md` (ở gốc repo) + `capstone/CaMap4Chan/` (`REPORT.md`, `cam-ket-nhom.md`, `ban-do-vai-tro.md`)

---

## Sơ đồ ghép 5 vai Handout 06 cho nhóm 3 người

| Thành viên | Vai trò gộp | Trách nhiệm chính | Người kiểm chéo |
|---|---|---|---|
| **TV1** | **Trưởng nhóm (A)** + **Người trình bày** | Giữ đồng hồ, chốt quyết định nhóm khi bất đồng (`A`), dựng Dòng thời gian + Câu 1–3 Phần A, Thẻ 1, `cam-ket-nhom.md`, Tóm tắt lãnh đạo, chạy kiểm tra nộp bài, trình bày 2 phút. | TV2 |
| **TV2** | **Steward dữ liệu** + **Phụ trách rủi ro AI** | Giữ nhất quán thuật ngữ & bằng chứng, làm Câu 5–6 Phần A (Vai trò + Kiểu hỏng + Dấu hiệu), Thẻ 2, cột *Bảng doanh thu theo kênh* (`ban-do-vai-tro.md`), rà 4 tiêu chí thẻ kiểm soát. | TV3 |
| **TV3** | **Phụ trách quyền riêng tư** *(+ Kiểm toán chi phí & Rubric)* | Đối chiếu Luật `60/2024` & `91/2025`, làm Câu 7 Phần A (3 loại chi phí + giả định), Thẻ 3, cột *Bảng dữ liệu chuyến đi* (`ban-do-vai-tro.md`), kiểm PII & chấm thử `Rubric.md`. | TV1 |

---

## Giai đoạn 0 · Thiết lập Repo & Quy tắc bắt buộc

- [ ] **TV1:** Tạo repo mới trên GitHub của nhóm đúng tên `K5-L3-Track5-DAY01-CaMap4Chan-DataGovernance` (theo quy ước trong `README.md`), mời TV2 và TV3 làm Collaborator.
- [ ] **TV1:** Đổi remote `origin` ở máy cục bộ về repo của nhóm và push nhánh `main` ban đầu lên.
- [ ] **Cả 3:** Điền họ tên thật, MSSV thật và tên lớp của mình vào [`TEAM.md`](../../TEAM.md) ngay trên máy cục bộ *(nhưng **tuyệt đối không** đưa dữ liệu cá nhân nhạy cảm hay dữ liệu thật của khách hàng/công ty vào bài nộp hoặc prompt AI)*.
- [ ] **TV1:** Xác nhận chạy `python scripts/prepare_data.py` và `python check_setup.py` báo `Sẵn sàng`.
- [ ] **Cả 3:** Cam kết **không sửa** `data/`, `data/MANIFEST.json`, `labkit/`.

---

## Giai đoạn 1 · Đọc hồ sơ & Chốt lõi Ca 1 · Mars Climate Orbiter *(Cả 3 cùng làm · 5–10 phút)*

> **Tài liệu nguồn cần đọc:**
> - [`docs/ho-so-ca/mars-climate-orbiter.md`](../../docs/ho-so-ca/mars-climate-orbiter.md)
> - [`docs/handouts/04-vong-3-the-ca.md`](../../docs/handouts/04-vong-3-the-ca.md)
> - [`docs/handouts/05-lab-phieu-mo-xe.md`](../../docs/handouts/05-lab-phieu-mo-xe.md)
> - [`docs/lab/lab-ngay-1.html`](../../docs/lab/lab-ngay-1.html) (mở bằng trình duyệt để xem các dữ kiện đánh mã `D1–D7` và dùng bộ tự kiểm)
> - *(Nếu có tra thêm trang cụ thể trong báo cáo gốc `NASA MCO MIB Phase I Report, 10/11/1999`, phải ghi rõ số trang khi trích dẫn.)*

- [ ] **Cả 3:** Đọc hết 7 dữ kiện (`D1–D7`) của Ca 1 và phân biệt đâu là **lỗi kỹ thuật**, đâu là **chuỗi 3 bước** (*Lỗi tồn tại → Có người thấy → Một quyết định chính thức được ra*).
- [ ] **Cả 3:** Thống nhất **chuỗi 3 bước đứt ở đâu** và trích chính xác dữ kiện chứng minh.
- [ ] **Cả 3:** Thống nhất **Quyết định bị thiếu** (tiêu chí **20 điểm** — viết thành một quyết định cụ thể: *ai lẽ ra phải quyết điều gì*, **không** viết "lỗi đổi đơn vị" hay "lỗi kỹ thuật").
- [ ] **Cả 3:** Thống nhất văn phong **blameless**: dùng **chức danh**, không đổ lỗi cá nhân.

---

## Giai đoạn 2 · Chia việc song song Lab Phần A (`REPORT.md` · 15 phút)

- [ ] **TV1 — Dòng thời gian + Câu 1, 2, 3, 4 (sau khi cả nhóm chốt Câu 4):**
  - [ ] Dựng bảng *Dòng thời gian* đủ các mốc: `Lỗi bắt đầu` → `Có người thấy` → `Được xử lý / Hậu quả`, tính rõ **độ trễ phát hiện** (khoảng thời gian từ lúc lỗi tồn tại/được thấy đến khi mất tàu).
  - [ ] Viết Câu 1 (tóm tắt 1 câu), Câu 2 (lỗi tồn tại), Câu 3 (ai thấy, khi nào), Câu 4 (quyết định đã không được ra).
  - [ ] Mỗi câu đều gắn bằng chứng trỏ tới ngày, nguồn (`mars-climate-orbiter.md`, `D1..D7`, hoặc số trang báo cáo NASA MIB nếu tra thêm).
- [ ] **TV2 — Câu 5 (Vai trò) & Câu 6 (Kiểu hỏng):**
  - [ ] Câu 5 (15 điểm): Chọn đúng 1 trong 4 vai (`owner`, `steward`, `custodian`, `consumer`), ghi **đúng một chức danh cụ thể** (ví dụ: không ghi "phòng kỹ thuật", "IT" hay "nhà thầu" chung chung) và giải thích **vì sao** vai trò đó giữ quyết định.
  - [ ] Câu 6 (10 điểm): Đối chiếu 5 kiểu governance thất bại (trong `lab-ngay-1.html`) hoặc chọn *"Không khớp gọn với kiểu nào"* nếu có lập luận thuyết phục; bắt buộc kèm **dấu hiệu đo được từ trước** có nguồn/ngày giờ.
- [ ] **TV3 — Câu 7 (Chi phí sự cố 3 loại):**
  - [ ] Xếp các khoản chi phí vào 3 loại: **Thiệt hại trực tiếp** (`C_hỏng`), **Chi phí làm lại** (`C_làm_lại`), **Cơ hội bị lỡ** (`C_cơ_hội` — chỉ ghi khi có số liệu hoặc nêu rõ vì sao để trống/khoảng).
  - [ ] Phân biệt rạch ròi: **con số có nguồn** (ghi nguồn/trang báo cáo nếu có) với **ước đoán của nhóm** (bắt buộc ghi **khoảng giá trị** và **giả định** rõ ràng).

---

## Giai đoạn 3 · Chia việc song song Lab Phần B: 3 Thẻ Kiểm Soát (`REPORT.md` · 15–20 phút)

Mỗi thành viên chịu trách nhiệm thiết kế **1 thẻ kiểm soát** đặt ở các điểm khác nhau trong vòng đời dữ liệu/hệ thống (xem danh sách 10 điểm đặt trong `lab-ngay-1.html`, ví dụ: *Điểm hai hệ thống trao đổi số liệu*, *Tạo hoặc thu thập dữ liệu*, *Dùng dữ liệu*...):

- [ ] **TV1 viết Thẻ 1** (gợi ý trọng tâm: kiểm soát tại *Điểm hai hệ thống trao đổi số liệu / giao diện dữ liệu*).
- [ ] **TV2 viết Thẻ 2** (gợi ý trọng tâm: kiểm soát tại *Quy trình xử lý bất thường / ngưỡng kích hoạt leo thang*).
- [ ] **TV3 viết Thẻ 3** (gợi ý trọng tâm: kiểm soát tại *Cổng phê duyệt trước vận hành / kiểm định đặc tả đầu ra*).

**Checklist bắt buộc cho TỪNG thẻ (thiếu 1 tiêu chí = mất điểm cả thẻ theo `Rubric.md`):**
- [ ] **Tiêu chí 1 — Ngưỡng hoặc điều kiện:** Cụ thể, kiểm tra được bằng Có/Không (cấm viết "chú ý hơn", "nâng cao nhận thức", "kiểm tra định kỳ").
- [ ] **Tiêu chí 2 — Người ký:** Đúng **một chức danh** cụ thể (không ghi phòng ban/nhóm/IT).
- [ ] **Tiêu chí 3 — Tự động thế nào:** Hệ thống tự kiểm tra/chặn/cảnh báo ra sao mà không phụ thuộc vào việc nhớ họp hay gửi email tự phát.
- [ ] **Tiêu chí 4 — Bằng chứng để lại:** Log, bản ghi phê duyệt, ticket/phiếu có mã định danh để truy vết lại được.
- [ ] **Đánh giá "Đáng làm không" (10 điểm):** Có công thức so sánh `(Chi phí dựng 1 lần + Chi phí/lần × Số lần chạy/năm)` với `(Xác suất sự cố/năm × Thiệt hại nếu xảy ra)` và **ghi rõ giả định** của các con số.

**Bước chốt Phần B & Tóm tắt (Cả 3 cùng làm · 5 phút):**
- [ ] **Đổi chéo soi lỗi:** TV1 soi Thẻ 2, TV2 soi Thẻ 3, TV3 soi Thẻ 1 (hoặc paste thử vào `docs/lab/lab-ngay-1.html` để công cụ tự quét từ mơ hồ/tên phòng ban).
- [ ] **Chọn kiểm soát đề cử (mục Đề xuất của nhóm):** Thống nhất 1 thẻ *"rẻ nhất mà vẫn chặn được sự cố"* + điền bảng việc cần làm (chủ trì = 1 chức danh, hạn, ưu tiên).
- [ ] **TV1 viết *Tóm tắt cho lãnh đạo* (viết sau cùng, tối đa 3 câu):** Đủ 3 ý: Kết luận quyết định bị thiếu → Con số đáng chú ý nhất → Đề nghị ai duyệt kiểm soát nào trước ngày nào.

---

## Giai đoạn 4 · Capstone CaseCo (`cam-ket-nhom.md` & `ban-do-vai-tro.md` · 35 phút)

> **Tài liệu nguồn:** [`01-ho-so-caseco.md`](../../docs/handouts/01-ho-so-caseco.md), [`06-capstone-lam-quen-caseco.md`](../../docs/handouts/06-capstone-lam-quen-caseco.md), [`08-trich-luat-du-lieu-60-2024.md`](../../docs/handouts/08-trich-luat-du-lieu-60-2024.md), [`09-trich-luat-bao-ve-du-lieu-ca-nhan-91-2025.md`](../../docs/handouts/09-trich-luat-bao-ve-du-lieu-ca-nhan-91-2025.md).

- [ ] **TV1 — `cam-ket-nhom.md`:** Điền đủ 5 mục Bước 2 (thành viên & vai, mục tiêu 1 câu, cơ chế chốt khi bất đồng, lịch làm việc cố định hằng tuần, nơi lưu & người giữ).
- [ ] **TV2 — `ban-do-vai-tro.md` (cột *Bảng doanh thu theo kênh*):** Điền đủ 11 dòng (Owner là 1 chức danh, Steward, Custodian, Consumer, ánh xạ Luật 60/2024, Luật 91/2025 nếu có, 4 câu hỏi quyền/đúng/sửa, và câu chưa trả lời được).
- [ ] **TV3 — `ban-do-vai-tro.md` (cột *Bảng dữ liệu chuyến đi*):** Điền đủ 11 dòng, đặc biệt đối chiếu chính xác **Luật Dữ liệu 60/2024** và **Luật BVDLCN 91/2025** (dữ liệu tên, SĐT, vị trí hành khách; lưu ý phân biệt pháp nhân *Bên kiểm soát* với chức danh *Owner*).
- [ ] **Cả 3 — Tick đủ 5 ô tự kiểm Handout 06:**
  - [ ] Không ô owner nào ghi tên một phòng ban.
  - [ ] Data Engineering không là owner của bảng nào.
  - [ ] Bảng chuyến đi có ghi vai trò theo Luật 91/2025.
  - [ ] Hành khách (chủ thể dữ liệu) không bị ghi là một vai trò quản trị.
  - [ ] Dòng cuối có ít nhất một câu chưa trả lời được.

---

## Giai đoạn 5 · Nghiệm thu, Nộp bài & Cá nhân

- [ ] **Cả 3 — Hoàn thiện `TEAM.md` mục `INDIVIDUAL`:** Mỗi người tự viết `Phần tôi đã đóng góp` và `Điều tôi học được`.
- [ ] **TV3 — Chấm thử `REPORT.md` theo [`Rubric.md`](../../Rubric.md):** Kiểm tra 7 tiêu chí (100đ), đảm bảo mỗi bằng chứng chỉ tính cho 1 tiêu chí và tiêu chí *Quyết định bị thiếu* đạt đủ 20/20.
- [ ] **TV1 — Chạy lệnh kiểm tra hình thức:**
  ```bash
  python -c "import labkit as L; L.check_submission('capstone/CaMap4Chan')"
  ```
  Phải in `[OK]` đủ 3 tệp, `0` chỗ `"…"` còn sót trong `REPORT.md`, và kết thúc bằng `Sẵn sàng nộp`.
- [ ] **TV1 — Kiểm tra `git status`:** Đảm bảo không sửa `data/`, `data/MANIFEST.json`, `labkit/` rồi commit & push lên repo `K5-L3-Track5-DAY01-CaMap4Chan-DataGovernance`.
- [ ] **TV1 (hỗ trợ bởi TV2 & TV3) — Chuẩn bị trình bày 2 phút trên giấy A1:** Tập trung vào Quyết định bị thiếu, bằng chứng đứt chuỗi, và kiểm soát *"rẻ nhất mà vẫn chặn được sự cố"*.
- [ ] **Mỗi cá nhân (TV1, TV2, TV3) — Phiếu ra lớp (0/1/2 điểm):** Tự viết 1 quyết định chưa rõ người chịu trách nhiệm ở trường/nơi làm việc + 1 chức danh phía nghiệp vụ giữ quyết định + 1 câu lý do.
