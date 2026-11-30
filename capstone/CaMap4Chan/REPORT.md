# Báo cáo nhóm · Mổ xẻ một sự cố

Chép tệp này thành `capstone/<ten-nhom>/REPORT.md` rồi thay mọi dấu "…" bằng nội dung của nhóm. Mỗi kết luận trỏ tới một chi tiết có ngày hoặc nguồn trong hồ sơ. Chấm theo [`Rubric.md`](../../Rubric.md).

- **Nhóm:** CaMap4Chan
- **Thành viên:** [Thành viên 1], [Thành viên 2], [Thành viên 3]
- **Ca được giao:** Ca 1 · Mars Climate Orbiter (NASA, 1999)

> [!TIP]
> **Viết theo lối "không đổ lỗi"** (blameless): tìm quyết định và quy trình còn thiếu, không tìm người để trách. Ghi chức danh, không ghi tên người.

## Tóm tắt cho lãnh đạo (viết sau cùng, tối đa 3 câu)

Người đọc chỉ đọc phần này vẫn phải biết chuyện gì xảy ra và cần làm gì. Đưa kết luận lên đầu, chi tiết để ở dưới.

- **Kết luận:** sự cố xảy ra vì quyết định nào chưa ai ra? …
- **Con số đáng chú ý nhất:** thiệt hại hoặc độ trễ phát hiện, kèm khoảng ước đoán. …
- **Đề nghị:** chức danh nào phê duyệt kiểm soát nào, trước ngày nào. …

## Dòng thời gian

Từ lúc lỗi bắt đầu đến lúc được phát hiện và xử lý. Khoảng cách giữa "bắt đầu" và "phát hiện" là thời gian phát hiện; ghi rõ nó.

- **Độ trễ phát hiện & hành động:** Lỗi đơn vị tồn tại trong phần mềm mặt đất từ trước vận hành (hồ sơ rút gọn không ghi ngày phát sinh cụ thể); **thời gian phát hiện từ lúc thấy sai lệch đến khi mất tàu là khoảng 5 tháng** (từ tháng 4/1999 đến 23/9/1999) mà không có quyết định xử lý chính thức.

| Ngày | Sự kiện | Ai thấy hoặc làm (chức danh) | Nguồn (tệp, dòng) |
|---|---|---|---|
| Trước 04/1999 (trước vận hành) | Lỗi bắt đầu: Phần mềm mặt đất của nhà thầu xuất dữ liệu xung lực theo đơn vị Anh (`lbf·s`), trái với đặc tả giao tiếp yêu cầu hệ mét (`N·s`). | Kỹ sư phát triển phần mềm mặt đất (nhà thầu) & phụ trách tích hợp giao diện dữ liệu | `docs/ho-so-ca/mars-climate-orbiter.md` (dòng 3); `docs/lab/lab-ngay-1.html` (`D1`, `D2`) |
| 04/1999 | Được phát hiện (tín hiệu ban đầu): Sai lệch quỹ đạo được nhận thấy nhiều tháng trước khi tàu vào quỹ đạo sao Hỏa. | Kỹ sư điều hướng / vận hành sứ mệnh | `docs/ho-so-ca/mars-climate-orbiter.md` (dòng 3); `docs/lab/lab-ngay-1.html` (`D3`) |
| 04/1999 – trước 23/9/1999 | Đứt chuỗi quyết định: Các bên trao đổi qua email; vấn đề không được đưa vào quy trình xử lý bất thường chính thức nên không có quyết định chính thức nào. | Nhân sự vận hành trao đổi qua email (chưa leo thang tới cấp phê duyệt xử lý bất thường) | `docs/ho-so-ca/mars-climate-orbiter.md` (dòng 3); `docs/handouts/04-vong-3-the-ca.md` (dòng 7); `docs/lab/lab-ngay-1.html` (`D4`, `D5`) |
| 23/9/1999 | Hậu quả: Tàu Mars Climate Orbiter bị mất khi tiến vào quỹ đạo sao Hỏa (độ trễ từ lúc thấy sai lệch: ~5 tháng). | Trung tâm điều hành sứ mệnh | `docs/ho-so-ca/mars-climate-orbiter.md` (dòng 3); `docs/lab/lab-ngay-1.html` (`D6`) |
| 10/11/1999 | Được xử lý hậu kiểm: Ban điều tra sự cố (*Mishap Investigation Board*) của NASA công bố Báo cáo giai đoạn I. | Ban điều tra sự cố NASA (*Mishap Investigation Board*) | `docs/ho-so-ca/mars-climate-orbiter.md` (dòng 5, 7); `docs/lab/lab-ngay-1.html` (`D7`) |

## Phần A · Phiếu mổ xẻ

| # | Câu hỏi | Trả lời | Bằng chứng (tệp, ngày, dòng) |
|---|---|---|---|
| 1 | Tóm tắt sự cố trong một câu | Tàu thăm dò Mars Climate Orbiter của NASA bị mất khi tiến vào quỹ đạo sao Hỏa ngày 23/9/1999 sau khi sai lệch đơn vị đo giữa phần mềm mặt đất của nhà thầu và đặc tả giao tiếp kéo dài ~5 tháng mà không được đưa vào quy trình xử lý bất thường chính thức. | `docs/ho-so-ca/mars-climate-orbiter.md` (dòng 3, 5); `docs/lab/lab-ngay-1.html` (`D6`, `D7` — NASA MCO MIB Phase I Report, 10/11/1999) |
| 2 | Lỗi gì tồn tại? | Chuỗi 3 bước — Bước 1 (*Lỗi tồn tại: Có*). Phần mềm mặt đất của nhà thầu xuất dữ liệu xung lực theo đơn vị Anh (`lbf·s`), không khớp với đặc tả giao tiếp giữa hai hệ thống yêu cầu hệ mét (`N·s`). | `docs/ho-so-ca/mars-climate-orbiter.md` (dòng 3); `docs/lab/lab-ngay-1.html` (`D1`, `D2`) |
| 3 | Ai đã thấy, khi nào? | Chuỗi 3 bước — Bước 2 (*Có người thấy lỗi: Có*). Các kỹ sư theo dõi/điều hướng quỹ đạo nhận thấy sai lệch từ tháng 4/1999 (nhiều tháng trước khi tàu mất ngày 23/9/1999), nhưng chỉ trao đổi nội bộ qua email. | `docs/ho-so-ca/mars-climate-orbiter.md` (dòng 3); `docs/lab/lab-ngay-1.html` (`D3`, `D4`) |
| 4 | Quyết định nào đã không được ra? | Chuỗi 3 bước — Bước 3 (*Một quyết định chính thức được ra: Không* — chuỗi đứt tại đây). Có hai quyết định quản trị bị thiếu: (1) Quyết định chính thức kích hoạt quy trình xử lý bất thường (*Anomaly Resolution*) và chỉ định đầu mối xác minh/tạm dừng dùng dữ liệu nghi sai ngay khi phát hiện sai lệch tháng 4/1999 thay vì dừng ở email không chính thức; (2) Quyết định phê duyệt tuân thủ đặc tả giao tiếp dữ liệu (*Interface Specification Sign-off*) xác nhận đơn vị hệ mét (`N·s`) trước khi đưa phần mềm nhà thầu vào vận hành. | `docs/ho-so-ca/mars-climate-orbiter.md` (dòng 3: *"vấn đề không vào quy trình xử lý bất thường chính thức"*); `docs/handouts/04-vong-3-the-ca.md` (dòng 7); `docs/lab/lab-ngay-1.html` (`D5`) |
| 5 | Vai trò nào lẽ ra phải ra quyết định đó (owner, steward, custodian, consumer)? Ghi một chức danh và lý do | … | … |
| 6 | Gần với kiểu hỏng nào trong 5 kiểu? Dấu hiệu nào lẽ ra đo được từ trước? | … | … |
| 7 | Thiệt hại theo 3 loại: trực tiếp, làm lại, cơ hội bị lỡ (ước đoán ghi khoảng và giả định) | **(a) Thiệt hại trực tiếp (`C_hỏng`):** mất toàn bộ tàu MCO ngày 23/9/1999. *Ước đoán:* **125–330 triệu USD**. Cận dưới là chi phí chế tạo riêng con tàu (~125 triệu USD); cận trên là tổng chương trình MCO + Mars Polar Lander (~327,6 triệu USD, gồm phát triển, phóng và vận hành). *Giả định:* lấy số liệu ngân sách công khai của NASA, không có trong hồ sơ rút gọn; chưa quy đổi lạm phát; hai cận chênh nhau vì phần chi phí phóng và vận hành dùng chung chưa tách riêng cho MCO.<br>**(b) Chi phí làm lại (`C_làm_lại`):** Ban điều tra truy lỗi từ 23/9 đến 10/11/1999 (~7 tuần), cộng thời gian kỹ sư rà lại phần mềm điều hướng và giao diện dữ liệu cho sứ mệnh tiếp theo. *Ước đoán:* **2.000–5.000 giờ-người (~0,3–1 triệu USD)**. *Giả định:* ban gồm 8–12 thành viên × 7 tuần × 40 giờ ≈ 2.200–3.400 giờ, cộng 0–1.600 giờ kỹ sư rà soát; đơn giá 150–200 USD/giờ là ước đoán của nhóm.<br>**(c) Cơ hội bị lỡ (`C_cơ_hội`):** mất khoảng **1 năm sao Hỏa (≈687 ngày Trái Đất)** thu dữ liệu khí hậu theo kế hoạch nhiệm vụ chính, và mất vai trò trạm chuyển tiếp liên lạc cho tàu đổ bộ Mars Polar Lander. Khoản này ghi bằng thời gian, không quy ra tiền vì không có số liệu về giá trị khoa học. *Giả định:* thời lượng nhiệm vụ theo kế hoạch công bố của NASA, nằm ngoài hồ sơ. | `docs/ho-so-ca/mars-climate-orbiter.md` (dòng 3: mất tàu 23/9/1999; dòng 5: báo cáo giai đoạn I ngày 10/11/1999, dùng để tính độ dài đợt điều tra); `docs/lab/lab-ngay-1.html` (`D6`, `D7`). Các số tiền và thời lượng nhiệm vụ **không có trong hồ sơ**: chúng lấy từ số liệu ngân sách và kế hoạch sứ mệnh công khai của NASA, nên được ghi là ước đoán có khoảng. Nhóm cần đối chiếu lại và ghi số trang khi trích dẫn từ báo cáo gốc. |

## Phần B · Thẻ kiểm soát

### Thẻ 1

| Mục | Nội dung |
|---|---|
| Tên kiểm soát | … |
| Đặt ở đâu | … |
| Ngưỡng hoặc điều kiện | … |
| Người ký (một chức danh) | … |
| Tự động thế nào | … |
| Bằng chứng để lại | … |
| Đáng làm không (chi phí × số lần chạy so với xác suất × thiệt hại; giả định) | … |

### Thẻ 2

| Mục | Nội dung |
|---|---|
| Tên kiểm soát | … |
| Đặt ở đâu | … |
| Ngưỡng hoặc điều kiện | … |
| Người ký (một chức danh) | … |
| Tự động thế nào | … |
| Bằng chứng để lại | … |
| Đáng làm không | … |

### Thẻ 3

| Mục | Nội dung |
|---|---|
| Tên kiểm soát | … |
| Đặt ở đâu | … |
| Ngưỡng hoặc điều kiện | … |
| Người ký (một chức danh) | … |
| Tự động thế nào | … |
| Bằng chứng để lại | … |
| Đáng làm không | … |

## Đề xuất của nhóm

Kiểm soát nhóm đề cử là "rẻ nhất mà vẫn chặn được sự cố", và lý do (một đoạn ngắn):

…

| Việc cần làm | Chủ trì (một chức danh) | Hạn | Ưu tiên (cao, vừa, thấp) |
|---|---|---|---|
| … | … | … | … |
