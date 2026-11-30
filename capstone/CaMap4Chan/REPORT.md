# Báo cáo nhóm: Mổ xẻ một sự cố

Báo cáo mổ xẻ sự cố của nhóm **CaMap4Chan**. Mỗi kết luận trỏ tới một chi tiết có ngày hoặc nguồn trong hồ sơ. Chấm theo [`Rubric.md`](../../Rubric.md).

- **Nhóm:** CaMap4Chan
- **Thành viên:** Bùi Đặng Nhật Nguyên, Nguyễn Hoàng Gia An, Từ Huy Bảo
- **Ca được giao:** Cả 3 ca (Ca 1: Mars Climate Orbiter; Ca 2: London Whale; Ca 3: Robodebt)

> [!TIP]
> **Viết theo lối "không đổ lỗi"** (blameless): tìm quyết định và quy trình còn thiếu, không tìm người để trách. Ghi chức danh, không ghi tên người.

---

# Phần 1: Ca 1 - Mars Climate Orbiter (NASA, 1999)

## Tóm tắt cho lãnh đạo (viết sau cùng, tối đa 3 câu)

Người đọc chỉ đọc phần này vẫn phải biết chuyện gì xảy ra và cần làm gì. Đưa kết luận lên đầu, chi tiết để ở dưới.

- **Kết luận:** Sự cố mất tàu Mars Climate Orbiter xảy ra không chỉ vì lỗi đơn vị đo mà vì thiếu quyết định quản trị chính thức kích hoạt quy trình xử lý bất thường (khi đã thấy sai lệch từ tháng 4/1999) và thiếu quyết định ký duyệt tuân thủ đặc tả giao tiếp hệ mét (`N.s`) trước vận hành (`D2`, `D3`, `D5`).
- **Con số đáng chú ý nhất:** Độ trễ từ lúc nhận thấy sai lệch đến khi mất tàu kéo dài khoảng 5 tháng (`04/1999 - 23/9/1999`), dẫn đến thiệt hại trực tiếp ước khoảng `125-330 triệu USD` (từ cận dưới chi phí tàu đến tổng chương trình) cùng khoảng `0,3-1 triệu USD` (`2.000-5.000 giờ-người`) chi phí điều tra và làm lại (`D3`, `D6`, `D7`).
- **Đề nghị:** Giám đốc quản lý sứ mệnh phê duyệt triển khai **Cổng kiểm định đơn vị dữ liệu giao diện tự động** (Thẻ 1: chi phí năm đầu `57.300 USD`, từ năm 2 chỉ `7.300 USD/năm`, chặn tận gốc ngay tại Bước 1) do Trưởng kỹ sư giao diện hệ thống sứ mệnh chủ trì trước đợt phát hành kế tiếp, kết hợp triển khai **Thẻ 2** (`41.000 USD`) làm lớp phòng vệ ở Bước 3.

## Dòng thời gian

Từ lúc lỗi bắt đầu đến lúc được phát hiện và xử lý. Khoảng cách giữa "bắt đầu" và "phát hiện" là thời gian phát hiện; ghi rõ nó.

- **Độ trễ phát hiện và hành động:** Lỗi đơn vị tồn tại trong phần mềm mặt đất từ trước vận hành (hồ sơ rút gọn không ghi ngày phát sinh cụ thể); **thời gian phát hiện từ lúc thấy sai lệch đến khi mất tàu là khoảng 5 tháng** (từ tháng 4/1999 đến 23/9/1999) mà không có quyết định xử lý chính thức.

| Ngày | Sự kiện | Ai thấy hoặc làm (chức danh) | Nguồn (tệp, dòng) |
|---|---|---|---|
| Trước 04/1999 (trước vận hành) | Lỗi bắt đầu: Phần mềm mặt đất của nhà thầu xuất dữ liệu xung lực theo đơn vị Anh (`lbf.s`), trái với đặc tả giao tiếp yêu cầu hệ mét (`N.s`). | Kỹ sư phát triển phần mềm mặt đất (nhà thầu) và phụ trách tích hợp giao diện dữ liệu | `docs/ho-so-ca/mars-climate-orbiter.md` (dòng 3); `docs/lab/lab-ngay-1.html` (`D1`, `D2`) |
| 04/1999 | Được phát hiện (tín hiệu ban đầu): Sai lệch quỹ đạo được nhận thấy nhiều tháng trước khi tàu vào quỹ đạo sao Hỏa. | Kỹ sư điều hướng / vận hành sứ mệnh | `docs/ho-so-ca/mars-climate-orbiter.md` (dòng 3); `docs/lab/lab-ngay-1.html` (`D3`) |
| 04/1999 - trước 23/9/1999 | Đứt chuỗi quyết định: Các bên trao đổi qua email; vấn đề không được đưa vào quy trình xử lý bất thường chính thức nên không có quyết định chính thức nào. | Nhân sự vận hành trao đổi qua email (chưa leo thang tới cấp phê duyệt xử lý bất thường) | `docs/ho-so-ca/mars-climate-orbiter.md` (dòng 3); `docs/handouts/04-vong-3-the-ca.md` (dòng 7); `docs/lab/lab-ngay-1.html` (`D4`, `D5`) |
| 23/9/1999 | Hậu quả: Tàu Mars Climate Orbiter bị mất khi tiến vào quỹ đạo sao Hỏa (độ trễ từ lúc thấy sai lệch: ~5 tháng). | Trung tâm điều hành sứ mệnh | `docs/ho-so-ca/mars-climate-orbiter.md` (dòng 3); `docs/lab/lab-ngay-1.html` (`D6`) |
| 10/11/1999 | Được xử lý hậu kiểm: Ban điều tra sự cố (*Mishap Investigation Board*) của NASA công bố Báo cáo giai đoạn I. | Ban điều tra sự cố NASA (*Mishap Investigation Board*) | `docs/ho-so-ca/mars-climate-orbiter.md` (dòng 5, 7); `docs/lab/lab-ngay-1.html` (`D7`) |

## Phần A: Phiếu mổ xẻ

| # | Câu hỏi | Trả lời | Bằng chứng (tệp, ngày, dòng) |
|---|---|---|---|
| 1 | Tóm tắt sự cố trong một câu | Tàu thăm dò Mars Climate Orbiter của NASA bị mất khi tiến vào quỹ đạo sao Hỏa ngày 23/9/1999 sau gần 5 tháng sai lệch quỹ đạo không được đưa vào quy trình xử lý bất thường chính thức. | `docs/ho-so-ca/mars-climate-orbiter.md` (dòng 3, 5); `docs/lab/lab-ngay-1.html` (`D6`, `D7`: NASA MCO MIB Phase I Report, 10/11/1999) |
| 2 | Lỗi gì tồn tại? | Chuỗi 3 bước, Bước 1 (*Lỗi tồn tại: Có*). Phần mềm mặt đất của nhà thầu xuất dữ liệu xung lực theo đơn vị Anh (`lbf.s`), không khớp với đặc tả giao tiếp giữa hai hệ thống yêu cầu hệ mét (`N.s`). | `docs/ho-so-ca/mars-climate-orbiter.md` (dòng 3); `docs/lab/lab-ngay-1.html` (`D1`, `D2`) |
| 3 | Ai đã thấy, khi nào? | Chuỗi 3 bước, Bước 2 (*Có người thấy lỗi: Có*). Các kỹ sư theo dõi/điều hướng quỹ đạo nhận thấy sai lệch từ tháng 4/1999 (nhiều tháng trước khi tàu mất ngày 23/9/1999), nhưng chỉ trao đổi nội bộ qua email. | `docs/ho-so-ca/mars-climate-orbiter.md` (dòng 3); `docs/lab/lab-ngay-1.html` (`D3`, `D4`) |
| 4 | Quyết định nào đã không được ra? | Chuỗi 3 bước, Bước 3 (*Một quyết định chính thức được ra: Không*, chuỗi đứt tại đây). Có hai quyết định quản trị bị thiếu: (1) Quyết định chính thức kích hoạt quy trình xử lý bất thường (*Anomaly Resolution*) và chỉ định đầu mối xác minh/tạm dừng dùng dữ liệu nghi sai ngay khi phát hiện sai lệch tháng 4/1999 thay vì dừng ở email không chính thức; (2) Quyết định phê duyệt tuân thủ đặc tả giao tiếp dữ liệu (*Interface Specification Sign-off*) xác nhận đơn vị hệ mét (`N.s`) trước khi đưa phần mềm nhà thầu vào vận hành. | `docs/ho-so-ca/mars-climate-orbiter.md` (dòng 3: *"vấn đề không vào quy trình xử lý bất thường chính thức"*); `docs/handouts/04-vong-3-the-ca.md` (dòng 7); `docs/lab/lab-ngay-1.html` (`D5`) |
| 5 | Vai trò nào lẽ ra phải ra quyết định đó (owner, steward, custodian, consumer)? Ghi một chức danh và lý do | Vai trò: **Owner**, chức danh: **Giám đốc quản lý sứ mệnh Mars Climate Orbiter** (*Mission Operations Manager*). Lý do: Đây là người chịu trách nhiệm giải trình cao nhất khi dữ liệu điều hướng sai dẫn đến mất tàu, nắm thẩm quyền phê duyệt nghiệm thu đặc tả giao tiếp giữa NASA và nhà thầu, và có quyền chính thức kích hoạt quy trình xử lý bất thường hoặc tạm dừng dùng dữ liệu nghi sai (khác với *Steward*: Trưởng kỹ sư giao diện giữ đặc tả `N.s`; *Custodian*: Kỹ sư phần mềm mặt đất nhà thầu xuất file; *Consumer*: Kỹ sư điều hướng sử dụng dữ liệu và đã báo qua email). | `docs/ho-so-ca/mars-climate-orbiter.md` (dòng 3); `docs/lab/lab-ngay-1.html` (`D2`, `D5`); đối chiếu 4 vai trò Bài 2 (`lab-ngay-1.html`) |
| 6 | Gần với kiểu hỏng nào trong 5 kiểu? Dấu hiệu nào lẽ ra đo được từ trước? | **Kiểu 2: Chính sách không ai thực thi** (quy tắc có trên giấy, không ai buộc làm theo). Đặc tả giao tiếp hệ mét (`N.s`) và quy trình xử lý bất thường đều đã tồn tại nhưng không ai cưỡng chế thực thi. *Dấu hiệu đo được từ trước:* (1) chênh lệch tỷ lệ ~4,45 lần (`1 lbf.s ≈ 4,448 N.s`) giữa dữ liệu xuất ra và đặc tả giao tiếp; (2) sai lệch quỹ đạo tích lũy liên tục trong ~5 tháng (`04/1999 - 23/9/1999`) với nhiều email trao đổi nhưng có `0` phiếu xử lý bất thường (*Anomaly Ticket*) trong hệ thống chính thức. | `docs/ho-so-ca/mars-climate-orbiter.md` (dòng 3); `docs/lab/lab-ngay-1.html` (`D1`, `D2`, `D3`, `D4`, `D5`) |
| 7 | Thiệt hại theo 3 loại: trực tiếp, làm lại, cơ hội bị lỡ (ước đoán ghi khoảng và giả định) | **(a) Thiệt hại trực tiếp (`C_hỏng`):** mất toàn bộ tàu MCO ngày 23/9/1999. *Ước đoán:* **125-330 triệu USD**. Cận dưới là chi phí chế tạo riêng con tàu (~125 triệu USD); cận trên là tổng chương trình MCO + Mars Polar Lander (~327,6 triệu USD, gồm phát triển, phóng và vận hành). *Giả định:* lấy số liệu ngân sách công khai của NASA, không có trong hồ sơ rút gọn; chưa quy đổi lạm phát; hai cận chênh nhau vì phần chi phí phóng và vận hành dùng chung chưa tách riêng cho MCO.<br>**(b) Chi phí làm lại (`C_làm_lại`):** Ban điều tra truy lỗi từ 23/9 đến 10/11/1999 (~7 tuần), cộng thời gian kỹ sư rà lại phần mềm điều hướng và giao diện dữ liệu cho sứ mệnh tiếp theo. *Ước đoán:* **2.000-5.000 giờ-người (~0,3-1 triệu USD)**. *Giả định:* ban gồm 8-12 thành viên × 7 tuần × 40 giờ ≈ 2.200-3.400 giờ, cộng 0-1.600 giờ kỹ sư rà soát; đơn giá 150-200 USD/giờ là ước đoán của nhóm.<br>**(c) Cơ hội bị lỡ (`C_cơ_hội`):** mất khoảng **1 năm sao Hỏa (≈687 ngày Trái Đất)** thu dữ liệu khí hậu theo kế hoạch nhiệm vụ chính, và mất vai trò trạm chuyển tiếp liên lạc cho tàu đổ bộ Mars Polar Lander. Khoản này ghi bằng thời gian, không quy ra tiền vì không có số liệu về giá trị khoa học. *Giả định:* thời lượng nhiệm vụ theo kế hoạch công bố của NASA, nằm ngoài hồ sơ. | `docs/ho-so-ca/mars-climate-orbiter.md` (dòng 3: mất tàu 23/9/1999; dòng 5: báo cáo giai đoạn I ngày 10/11/1999, dùng để tính độ dài đợt điều tra); `docs/lab/lab-ngay-1.html` (`D6`, `D7`). Các số tiền và thời lượng nhiệm vụ **không có trong hồ sơ**: chúng lấy từ số liệu ngân sách và kế hoạch sứ mệnh công khai của NASA, nên được ghi là ước đoán có khoảng. Nhóm cần đối chiếu lại và ghi số trang khi trích dẫn từ báo cáo gốc. |

## Phần B: Thẻ kiểm soát

### Thẻ 1

| Mục | Nội dung |
|---|---|
| Tên kiểm soát | Cổng kiểm định đơn vị dữ liệu giao diện tự động (*Interface Unit Schema Gate*) |
| Đặt ở đâu | Điểm hai hệ thống trao đổi số liệu |
| Ngưỡng hoặc điều kiện | 100% tệp dữ liệu xung lực (*Small Forces*) xuất từ phần mềm mặt đất sang hệ thống điều hướng phải khai báo trường metadata đơn vị là `N.s` (hệ mét) và giá trị nằm trong biên vật lý chuẩn hệ mét; nếu thiếu metadata đơn vị hoặc phát hiện đơn vị khác `N.s` (như `lbf.s`), hệ thống tự động từ chối (`REJECT`) gói dữ liệu và chặn nạp. |
| Người ký (một chức danh) | Trưởng kỹ sư giao diện hệ thống sứ mệnh (*Mission Interface Lead Engineer*) |
| Tự động thế nào | Tích hợp bộ kiểm tra schema/đơn vị (automated validator + contract test trong CI/CD) trực tiếp tại cổng trao đổi dữ liệu giữa phần mềm mặt đất của nhà thầu và hệ thống điều hướng; mỗi lần truyền tệp hoặc phát hành bản cập nhật phần mềm, hệ thống tự động đối chiếu đơn vị với đặc tả, tự động chặn tệp sai và mở phiếu bất thường (*Anomaly Ticket*) tự động mà không chờ email hay cuộc họp. |
| Bằng chứng để lại | Nhật ký kiểm định giao diện có dấu thời gian (`validation_log` gồm mã tệp, phiên bản phần mềm, đơn vị đo, kết quả `PASS/REJECT`), bản ghi ký duyệt điện tử (*sign-off record*) cho mỗi bản phát hành đặc tả giao diện, và mã phiếu bất thường tự động (*Anomaly Ticket ID*). |
| Đáng làm không (chi phí × số lần chạy so với xác suất × thiệt hại; giả định) | **Đáng làm.** Chi phí kiểm soát năm đầu = `50.000 USD` (dựng một lần) + `20 USD/lần × 365 lần/năm` = **57.300 USD/năm** (từ năm 2 chỉ còn ~7.300 USD/năm). Rủi ro kỳ vọng = `1%/năm × 125.000.000 USD` = **1.250.000 USD/năm**. Chi phí kiểm soát thấp hơn ~21 lần so với rủi ro kỳ vọng (ngay cả ở mức xác suất bảo thủ 0,1%/năm, rủi ro kỳ vọng vẫn là 125.000 USD > 57.300 USD). *Giả định:* chi phí dựng tính theo 2 kỹ sư × 1-2 tháng; chi phí chạy tính theo tài nguyên compute/rà soát ngoại lệ hằng ngày; thiệt hại ước đoán cận dưới ~125 triệu USD chi phí tàu (chưa tính chi phí phóng và cơ hội khoa học); xác suất 1%/năm là ước đoán của nhóm cho rủi ro sai lệch giao diện đa nhà thầu. |

### Thẻ 2

| Mục | Nội dung |
|---|---|
| Tên kiểm soát | Ngưỡng kích hoạt phiếu bất thường quỹ đạo tự động (*Mandatory Anomaly Escalation Gate*) |
| Đặt ở đâu | Dùng dữ liệu |
| Ngưỡng hoặc điều kiện | Bất kỳ sai lệch giữa quỹ đạo dự báo và đo đạc thực tế vượt quá `3 sigma` (hoặc sai lệch xung lực vượt `10%` so với mô hình) trong `2` chu kỳ đo liên tiếp phải tự động khóa lệnh điều hướng tiếp theo và mở phiếu bất thường cấp độ 1 (*P1 Anomaly Ticket*); không được đóng nếu chưa có xác minh nguyên nhân gốc. |
| Người ký (một chức danh) | Giám đốc quản lý sứ mệnh Mars Climate Orbiter |
| Tự động thế nào | Hệ thống giám sát điều hướng tự động tính độ lệch sau mỗi chu kỳ cập nhật dữ liệu; khi vượt ngưỡng, hệ thống tự động tạo `P1 Anomaly Ticket` trong công cụ theo dõi sự cố, gửi cảnh báo bắt buộc tới Owner/Steward và khóa quyền phê duyệt lệnh hiệu chỉnh quỹ đạo (TCM) cho đến khi phiếu được ký đóng. |
| Bằng chứng để lại | Mã phiếu `P1 Anomaly Ticket` có dấu thời gian mở/đóng, nhật ký cảnh báo tự động, báo cáo xác minh nguyên nhân gốc đính kèm và chữ ký điện tử phê duyệt đóng phiếu của Giám đốc quản lý sứ mệnh. |
| Đáng làm không | **Đáng làm.** Chi phí năm đầu = `35.000 USD` (dựng một lần) + `50 USD/lần × 120 chu kỳ/năm` = **41.000 USD/năm** (từ năm 2 chỉ còn ~6.000 USD/năm). Rủi ro kỳ vọng = `1%/năm × 125.000.000 USD` = **1.250.000 USD/năm** (41.000 USD << 1.250.000 USD, thấp hơn ~30 lần). *Giả định:* chi phí dựng rule cảnh báo và tích hợp ticketing 1-2 kỹ sư trong 1 tháng; 120 chu kỳ đo quỹ đạo/năm (~50 USD/lần gồm rà soát cảnh báo); thiệt hại cận dưới 125 triệu USD chi phí tàu (`D6`); xác suất 1%/năm là ước đoán của nhóm. |

### Thẻ 3

| Mục | Nội dung |
|---|---|
| Tên kiểm soát | Cổng kiểm thử tích hợp đầu-cuối và ký duyệt đặc tả trước phát hành (*End-to-End Interface Release Gate*) |
| Đặt ở đâu | Tạo hoặc thu thập dữ liệu |
| Ngưỡng hoặc điều kiện | Trước khi đưa bất kỳ bản phần mềm mặt đất nào của nhà thầu vào vận hành chính thức, `100%` bộ test mẫu đầu-cuối (*golden test vectors* theo hệ mét `N.s`) phải khớp kết quả với hệ thống điều hướng trong sai số `<= 0,1%` và có đầy đủ chữ ký nghiệm thu; sai số `> 0,1%` hoặc thiếu chữ ký sẽ chặn triển khai. |
| Người ký (một chức danh) | Giám đốc đảm bảo chất lượng sứ mệnh (*Mission Assurance Manager*) |
| Tự động thế nào | Pipeline phát hành (CI/CD Release Gate) tự động chạy bộ dữ liệu kiểm thử chuẩn đầu-cuối từ phần mềm nhà thầu qua bộ đọc điều hướng NASA mỗi lần build bản phát hành; cổng tự động khóa nút deploy lên môi trường vận hành nếu bài test sai lệch `> 0,1%` hoặc chưa có chữ ký số phê duyệt. |
| Bằng chứng để lại | Báo cáo kết quả chạy CI/CD (`test_report.json` kèm checksum bản build và tỷ lệ sai số), danh sách *golden test vectors* đã đối chiếu hệ mét, và bản ghi ký duyệt phát hành điện tử (*Release Sign-off Log*). |
| Đáng làm không | **Đáng làm.** Chi phí năm đầu = `80.000 USD` (dựng một lần) + `500 USD/lần × 12 đợt/năm` = **86.000 USD/năm** (từ năm 2 chỉ còn ~6.000 USD/năm). Rủi ro kỳ vọng = `1%/năm × 125.000.000 USD` = **1.250.000 USD/năm** (86.000 USD << 1.250.000 USD, thấp hơn ~14,5 lần). *Giả định:* xây dựng môi trường kiểm thử đầu-cuối liên tổ chức ~80.000 USD; 12 đợt phát hành/cập nhật phần mềm mỗi năm (~500 USD/đợt); thiệt hại cận dưới 125 triệu USD (`D6`); xác suất 1%/năm là ước đoán của nhóm. |

## Đề xuất của nhóm (Ca 1)

Kiểm soát nhóm đề cử là "rẻ nhất mà vẫn chặn được sự cố", và lý do (một đoạn ngắn):

Nhóm đề cử **Thẻ 1: Cổng kiểm định đơn vị dữ liệu giao diện tự động (*Interface Unit Schema Gate*)** vì kiểm soát này **chặn sự cố tận gốc ngay tại Bước 1** (ở *Điểm hai hệ thống trao đổi số liệu*), ngăn không cho dữ liệu sai đơn vị `lbf.s` lọt vào hệ thống điều hướng để tích lũy sai lệch suốt 5 tháng và triệt tiêu sự phụ thuộc vào việc con người tự phát hiện qua email (`D1-D5`). Về kinh tế, chi phí năm đầu là **57.300 USD** (chỉ bằng **~4,6%**, thấp hơn **~21,8 lần** rủi ro kỳ vọng 1,25 triệu USD/năm), và từ năm thứ 2 vận hành chỉ còn **7.300 USD/năm** (tương đương ~20 USD/ngày). Mặc dù **Thẻ 2** có chi phí năm đầu thấp hơn (`41.000 USD`), Thẻ 1 chặn ngay từ đầu nguồn; nhóm khuyến nghị triển khai ưu tiên **Thẻ 1** ngay đợt 1 và kết hợp **Thẻ 2** làm lớp phòng vệ thứ hai tại Bước 3.

| Việc cần làm | Chủ trì (một chức danh) | Hạn | Ưu tiên (cao, vừa, thấp) |
|---|---|---|---|
| Triển khai Cổng kiểm định đơn vị dữ liệu giao diện `N.s` tự động (Thẻ 1) | Trưởng kỹ sư giao diện hệ thống sứ mệnh | Tuần 1-2 sau phê duyệt | cao |
| Thiết lập quy tắc ngưỡng 3 sigma và tích hợp mở `P1 Anomaly Ticket` tự động (Thẻ 2) | Giám đốc quản lý sứ mệnh Mars Climate Orbiter | Tuần 2-4 sau phê duyệt | cao |
| Xây dựng bộ *golden test vectors* và cổng CI/CD Release Gate liên tổ chức (Thẻ 3) | Giám đốc đảm bảo chất lượng sứ mệnh | Tháng 2 sau phê duyệt | vừa |

---

# Phần 2: Ca 2 - London Whale (JPMorgan Chase, 2012)

## Tóm tắt cho lãnh đạo

- **Kết luận:** Sự cố London Whale năm 2012 xảy ra do thiếu quyết định chặn đưa mô hình đo rủi ro (VaR) mới vào sử dụng khi điều kiện phê duyệt bắt buộc (cơ sở dữ liệu nạp tự động) chưa hoàn tất, buộc nhân sự nhập tay vào bảng tính lỗi công thức và làm mức rủi ro hiển thị thấp hơn thực tế (`D2-D5`).
- **Con số đáng chú ý nhất:** Khoản lỗ giao dịch trực tiếp của JPMorgan Chase ít nhất **6,2 tỷ USD** năm 2012 (cùng chi phí điều tra, khắc phục hệ thống ước khoảng `15-40 triệu USD`), trong khi chi phí dựng cổng khóa triển khai kiểm soát ngay từ khâu phê duyệt chỉ tốn khoảng **100.000 USD/năm** (`D1`, `D6`).
- **Đề nghị:** Giám đốc Quản trị Rủi ro (*Chief Risk Officer*) phê duyệt và kích hoạt **Thẻ kiểm soát 1** (*Cổng khóa triển khai mô hình có điều kiện chưa nghiệm thu*) trước ngày `30/06/2013` để chấm dứt tình trạng vận hành mô hình chưa đủ điều kiện, đồng thời triển khai song song Thẻ 2 và Thẻ 3.

## Dòng thời gian sự cố

- **Độ trễ phát hiện:** Không tính được số ngày chính xác vì hồ sơ rút gọn (`D2-D5`) không ghi ngày cụ thể của các mốc phê duyệt, đưa mô hình vào dùng và nhập tay dữ liệu; chỉ xác định được độ trễ kéo dài từ lúc vận hành sai quy trình trong năm 2012 đến khi khoản lỗ ít nhất 6,2 tỷ USD bộc lộ và báo cáo điều trần công bố ngày 15/3/2013 (`docs/ho-so-ca/london-whale.md` dòng 3, 5; `docs/lab/lab-ngay-1.html` `D1-D6`).

| Ngày | Sự kiện | Ai thấy hoặc làm (chức danh) | Nguồn (tệp, dòng) |
|---|---|---|---|
| Hồ sơ rút gọn không nêu ngày cụ thể | Mô hình đo rủi ro (VaR) mới được phê duyệt kèm điều kiện bắt buộc phải xây cơ sở dữ liệu nạp tự động. | Cấp phê duyệt mô hình rủi ro ban hành quyết định duyệt có điều kiện (hồ sơ rút gọn không nêu đích danh). | `docs/ho-so-ca/london-whale.md` dòng 3; `docs/lab/lab-ngay-1.html` `D2` |
| Hồ sơ rút gọn không nêu ngày cụ thể | Mô hình VaR mới được đưa vào sử dụng thực tế khi cơ sở dữ liệu nạp tự động vẫn chưa hoàn tất. | Bộ phận vận hành/giao dịch đưa mô hình vào chạy khi điều kiện chưa xong (hồ sơ rút gọn không nêu đích danh). | `docs/ho-so-ca/london-whale.md` dòng 3; `docs/lab/lab-ngay-1.html` `D3` |
| Hồ sơ rút gọn không nêu ngày cụ thể | Dữ liệu được nhập tay vào bảng tính có lỗi công thức, khiến mức rủi ro hiển thị thấp hơn thực tế. | Nhân sự vận hành nhập liệu thủ công vào bảng tính lỗi công thức (hồ sơ rút gọn không nêu ai thấy lỗi trước). | `docs/ho-so-ca/london-whale.md` dòng 3; `docs/lab/lab-ngay-1.html` `D4`, `D5` |
| Năm 2012 - 15/3/2013 | JPMorgan Chase lỗ giao dịch ít nhất 6,2 tỷ USD (2012); Tiểu ban Điều tra Thường trực Thượng viện Mỹ công bố báo cáo và điều trần (15/3/2013). | JPMorgan Chase gánh khoản lỗ; Tiểu ban Điều tra Thường trực Thượng viện Mỹ công bố hồ sơ `S. Hrg. 113-96`. | `docs/ho-so-ca/london-whale.md` dòng 3, 5, 7; `docs/lab/lab-ngay-1.html` `D1`, `D6` |

## Phần A: Phiếu mổ xẻ (Câu 1-7)

| # | Câu hỏi | Bài video | Trả lời | Bằng chứng (tệp, ngày, dòng) |
|---|---|---|---|---|
| 1 | Tóm tắt sự cố trong một câu | | Năm 2012, JPMorgan Chase lỗ giao dịch ít nhất 6,2 tỷ USD sau khi đưa mô hình đo rủi ro mới vào dùng khi điều kiện cơ sở dữ liệu nạp tự động chưa xong, làm mức rủi ro hiện ra thấp hơn thực tế. | `docs/ho-so-ca/london-whale.md` dòng 3; `docs/lab/lab-ngay-1.html` `D1-D5` |
| 2 | Lỗi gì tồn tại? | 3 | Tồn tại hai lỗ hổng: (1) về quy trình, mô hình VaR mới được đưa vào dùng khi điều kiện phê duyệt bắt buộc là cơ sở dữ liệu nạp tự động chưa hoàn tất; (2) về hệ thống và dữ liệu, dữ liệu được nhập tay vào bảng tính có lỗi công thức khiến mức rủi ro hiển thị thấp hơn thực tế. | `docs/ho-so-ca/london-whale.md` dòng 3; `docs/lab/lab-ngay-1.html` `D2`, `D3`, `D4`, `D5` |
| 3 | Ai đã thấy, khi nào? Trỏ tới chi tiết trong hồ sơ | 3 | Chưa rõ: hồ sơ rút gọn chỉ ghi nhận việc đưa mô hình vào dùng khi điều kiện chưa xong và việc nhập tay dữ liệu vào bảng tính lỗi công thức, không nêu đích danh cá nhân hay bộ phận nào đã phát hiện lỗi công thức hoặc biết điều kiện chưa hoàn tất trước sự cố. | `docs/ho-so-ca/london-whale.md` dòng 3; `docs/lab/lab-ngay-1.html` `D2`, `D3`, `D4`, `D5` |
| 4 | Quyết định nào đã không được ra? | 3 | Quyết định chặn (không cho phép) đưa mô hình đo rủi ro (VaR) mới vào sử dụng chính thức và yêu cầu tiếp tục duy trì mô hình cũ khi điều kiện phê duyệt bắt buộc là cơ sở dữ liệu nạp tự động chưa hoàn tất (chuỗi đứt ở bước 3). | `docs/ho-so-ca/london-whale.md` dòng 3; `docs/lab/lab-ngay-1.html` `D2`, `D3` |
| 5 | Vai trò nào lẽ ra phải ra quyết định đó: owner, steward, custodian hay consumer? | 2 | **Owner:** Giám đốc Quản trị Rủi ro (*Chief Risk Officer*). Đây là người chịu trách nhiệm giải trình cao nhất về tính chính xác của chỉ số đo lường rủi ro và nắm thẩm quyền phê duyệt hoặc ban hành quyết định chặn đưa mô hình VaR mới vào sử dụng khi điều kiện tiên quyết là cơ sở dữ liệu nạp tự động chưa hoàn tất. | `docs/ho-so-ca/london-whale.md` dòng 3; `docs/lab/lab-ngay-1.html` `D2`, `D3`, `D5` |
| 6 | Gần với kiểu hỏng nào trong 5 kiểu? Dấu hiệu nào lẽ ra đo được từ trước? | 4 | **Kiểu 2: Chính sách không ai thực thi.** Điều kiện phải xây cơ sở dữ liệu nạp tự động có trên giấy khi phê duyệt nhưng không được cưỡng chế thực thi trước vận hành. *Dấu hiệu đo được từ trước:* trạng thái hoàn thành của cơ sở dữ liệu nạp tự động vẫn ghi nhận là "Chưa hoàn thành" tại thời điểm kích hoạt mô hình và phương thức nhập liệu đầu vào vào bảng tính đang ở trạng thái "Nhập tay" thay vì luồng nạp tự động. | `docs/ho-so-ca/london-whale.md` dòng 3; `docs/lab/lab-ngay-1.html` `D2-D5` |
| 7 | Thiệt hại theo 3 loại: trực tiếp, làm lại, cơ hội bị lỡ (ước đoán ghi khoảng và giả định) | 3 | **(a) Thiệt hại trực tiếp (`C_hỏng`):** JPMorgan Chase lỗ giao dịch ít nhất **6,2 tỷ USD** trong năm 2012.<br>**(b) Chi phí làm lại (`C_làm_lại`):** Chi phí điều tra nội bộ, khắc phục bảng tính lỗi công thức, hoàn thiện cơ sở dữ liệu nạp tự động, rà soát mô hình rủi ro và phục vụ điều trần Thượng viện Mỹ công bố ngày 15/3/2013. *Ước đoán:* **15-40 triệu USD**. *Giả định:* huy động 50-100 nhân sự kỹ sư dữ liệu, chuyên gia định lượng rủi ro, kiểm toán nội bộ và pháp chế trong 6-12 tháng với chi phí bình quân 150-200 USD/giờ, cộng chi phí hạ tầng dữ liệu.<br>**(c) Cơ hội bị lỡ (`C_cơ_hội`):** Tổn hại uy tín thương hiệu, hạn chế năng lực giao dịch và nguồn lực ban điều hành bị phân tán cho xử lý khủng hoảng; chưa có số liệu định lượng cụ thể trong hồ sơ nên không quy đổi tùy tiện ra tiền. | `docs/ho-so-ca/london-whale.md` dòng 3 (`D1`: ít nhất 6,2 tỷ USD), dòng 5, 7 (`D6`: báo cáo điều trần 15/3/2013); `docs/lab/lab-ngay-1.html` `D1`, `D6` |

## Phần B: Thẻ kiểm soát (Ca 2)

### Thẻ 1

| Mục | Nội dung |
|---|---|
| Tên kiểm soát | Cổng khóa triển khai mô hình có điều kiện chưa nghiệm thu (*Conditional Model Release Gate*) |
| Đặt ở đâu | AI: phê duyệt mô hình |
| Ngưỡng hoặc điều kiện | 100% điều kiện phê duyệt bắt buộc (cơ sở dữ liệu nạp tự động hoàn tất kiểm thử nghiệm thu) phải đạt trạng thái `PASSED`; còn từ 1 điều kiện ở trạng thái `OPEN`, hệ thống chặn hoàn toàn quyền đưa mô hình vào sử dụng chính thức (`D2`, `D3`). |
| Người ký (một chức danh) | Giám đốc Quản trị Rủi ro (*Chief Risk Officer*) |
| Tự động thế nào | Hệ thống quản trị vòng đời mô hình (*Model Registry / CI-CD Gate*) tự động kiểm tra trạng thái các điều kiện ràng buộc trong cơ sở dữ liệu quản trị và tự động khóa quyền triển khai lên môi trường thật nếu thiếu cờ `PASSED` và chữ ký số. |
| Bằng chứng để lại | Nhật ký `Model Release Gate Log` có dấu thời gian (mã mô hình, danh sách điều kiện, trạng thái `PASS/BLOCK`), biên bản nghiệm thu cơ sở dữ liệu và chữ ký số phê duyệt của Giám đốc Quản trị Rủi ro. |
| Đáng làm không | Vế chi phí `100.000 USD` < vế rủi ro `310.000.000 USD`: **đáng làm**. *Giả định:* thiệt hại tối thiểu 6,2 tỷ USD lấy từ `docs/ho-so-ca/london-whale.md` dòng 3 (`D1`); chi phí dựng cổng kiểm soát ~100.000 USD; chi phí chạy là 0 USD/lần (cho 20 đợt phát hành mô hình/năm) do hệ thống tự động kiểm tra cờ trạng thái nên chi phí biên mỗi lần chạy bằng 0 và đã nằm trong hạ tầng cũng như công duyệt định kỳ; xác suất sự cố 5%/năm là ước đoán của nhóm. Kiểm tra nhạy cảm ở mức xác suất bảo thủ `0,1%/năm`: vế rủi ro = `0,1% × 6,2 tỷ USD = 6.200.000 USD/năm > 100.000 USD/năm`, kiểm soát vẫn hoàn toàn đáng làm. |

### Thẻ 2

| Mục | Nội dung |
|---|---|
| Tên kiểm soát | Cổng kiểm định nạp dữ liệu tự động và chặn bảng tính nhập tay (*Automated Ingestion & Schema Lock Gate*) |
| Đặt ở đâu | Điểm hai hệ thống trao đổi số liệu |
| Ngưỡng hoặc điều kiện | 100% luồng dữ liệu giao dịch nạp vào mô hình VaR phải đi qua đường ống tự động và khớp đối soát (sai lệch `<= 0,01%`, `0` lỗi kiểm tra schema/đối soát); phát hiện dữ liệu ngoài luồng tự động hoặc lệch đối soát `> 0,01%` sẽ tự động từ chối (`REJECT`) phiên tính VaR (`D2`, `D4`, `D5`). |
| Người ký (một chức danh) | Trưởng quản trị Dữ liệu Rủi ro (*Head of Risk Data Governance*) |
| Tự động thế nào | Bộ kiểm định dữ liệu tự động (*Automated ETL & Schema Validator*) chạy trước mỗi phiên tính VaR hằng ngày; tự động khóa tính năng tải lên file bảng tính thủ công trên môi trường thật và chặn tính toán nếu dữ liệu không đến từ cơ sở dữ liệu chuẩn. |
| Bằng chứng để lại | Nhật ký `ETL Ingestion & DQ Log` hằng ngày (nguồn dữ liệu, checksum đối soát, kết quả `PASS/REJECT`, dấu thời gian) và phiếu cảnh báo tự động (*Incident Ticket*) mỗi khi luồng nạp bị từ chối. |
| Đáng làm không | Vế chi phí `262.500 USD` < vế rủi ro `310.000.000 USD`: **đáng làm**. *Giả định:* thiệt hại tối thiểu 6,2 tỷ USD lấy từ `docs/ho-so-ca/london-whale.md` dòng 3 (`D1`); chi phí dựng đường ống kiểm định ~250.000 USD, vận hành ~50 USD/ngày × 250 ngày giao dịch/năm; xác suất sự cố 5%/năm là ước đoán của nhóm. Kiểm tra nhạy cảm ở mức xác suất bảo thủ `0,1%/năm`: vế rủi ro = `0,1% × 6,2 tỷ USD = 6.200.000 USD/năm > 262.500 USD/năm`, kiểm soát vẫn đáng làm. |

### Thẻ 3

| Mục | Nội dung |
|---|---|
| Tên kiểm soát | Giám sát biến động bất thường VaR và tự động đóng băng hạn mức giao dịch (*Automated VaR Variance & Limit Freeze Gate*) |
| Đặt ở đâu | AI: theo dõi sau triển khai |
| Ngưỡng hoặc điều kiện | Nếu kết quả kiểm định ngược (*backtesting*) cho thấy số ngày lỗ thực tế vượt mức VaR dự báo quá `3` lần trong `30` ngày giao dịch liên tiếp, hoặc mức VaR giảm đột ngột `> 20%` giữa hai ngày liên tiếp khi danh mục giao dịch không giảm tương ứng, hệ thống tự động đóng băng hạn mức tăng vị thế giao dịch mới và kích hoạt rà soát mô hình (`D1`, `D4`, `D5`). |
| Người ký (một chức danh) | Giám đốc Kiểm soát Rủi ro Thị trường (*Market Risk Controller*) |
| Tự động thế nào | Hệ thống giám sát rủi ro hằng ngày tự động chạy *backtesting* và so sánh biến động VaR với danh mục giao dịch cuối ngày; khi vượt ngưỡng, tự động khóa hạn mức mở thêm vị thế trên hệ thống giao dịch và mở phiếu cảnh báo `P1` tới Giám đốc Kiểm soát Rủi ro Thị trường. |
| Bằng chứng để lại | Báo cáo `Backtesting & Variance Log` hằng ngày có dấu thời gian, mã phiếu `P1` tự sinh khi đóng băng hạn mức, và biên bản ký duyệt mở lại hạn mức của Giám đốc Kiểm soát Rủi ro Thị trường. |
| Đáng làm không | Vế chi phí `162.500 USD` < vế rủi ro `310.000.000 USD`: **đáng làm**. *Giả định:* thiệt hại tối thiểu 6,2 tỷ USD lấy từ `docs/ho-so-ca/london-whale.md` dòng 3 (`D1`); chi phí dựng hệ thống backtesting và khóa hạn mức ~150.000 USD, vận hành ~50 USD/ngày × 250 ngày giao dịch/năm; xác suất sự cố 5%/năm là ước đoán của nhóm. Kiểm tra nhạy cảm ở mức xác suất bảo thủ `0,1%/năm`: vế rủi ro = `0,1% × 6,2 tỷ USD = 6.200.000 USD/năm > 162.500 USD/năm`, kiểm soát vẫn đáng làm. |

## Đề xuất và kế hoạch hành động (Ca 2)

Nhóm đề cử **Thẻ 1: Cổng khóa triển khai mô hình có điều kiện chưa nghiệm thu** vì đây là kiểm soát rẻ nhất (**100.000 USD/năm**, so với Thẻ 3 `162.500 USD` và Thẻ 2 `262.500 USD`) đồng thời chặn ngay tại Bước 3 (*phê duyệt và đưa mô hình vào sử dụng*), không cho phép vận hành mô hình khi điều kiện cơ sở dữ liệu nạp tự động chưa hoàn tất; nhóm khuyến nghị kết hợp Thẻ 2 và Thẻ 3 để khóa dữ liệu nhập tay và giám sát sau triển khai.

| Việc cần làm | Chủ trì (một chức danh) | Hạn | Đầu ra |
|---|---|---|---|
| Phê duyệt và kích hoạt Cổng khóa triển khai mô hình có điều kiện (Thẻ 1) trên hệ thống Model Registry | Giám đốc Quản trị Rủi ro (*Chief Risk Officer*) | 30/06/2013 | Quyết định ban hành chính sách và cấu hình khóa triển khai tự động kèm `Model Release Gate Log` |
| Hoàn thiện cơ sở dữ liệu nạp tự động, khóa tính năng tải bảng tính nhập tay và bật cổng kiểm định dữ liệu (Thẻ 2) | Trưởng quản trị Dữ liệu Rủi ro (*Head of Risk Data Governance*) | 31/07/2013 | Cơ sở dữ liệu nạp tự động vận hành chính thức và nhật ký đối soát `ETL Ingestion & DQ Log` |
| Thiết lập cảnh báo tự động biến động bất thường VaR và cơ chế đóng băng hạn mức giao dịch (Thẻ 3) | Giám đốc Kiểm soát Rủi ro Thị trường (*Market Risk Controller*) | 15/08/2013 | Quy tắc giám sát tự động hoạt động hằng ngày và báo cáo `Backtesting & Variance Log` |
| Rà soát toàn bộ các mô hình rủi ro đang vận hành có điều kiện kèm theo và dừng các mô hình chưa đạt điều kiện | Giám đốc Quản trị Rủi ro (*Chief Risk Officer*) | 31/08/2013 | Danh mục kiểm kê trạng thái điều kiện mô hình và biên bản xử lý các mô hình chưa đạt chuẩn |

---

# Phần 3: Ca 3 - Robodebt (Chính phủ Úc, 2015-2019)

## Tóm tắt cho lãnh đạo

- **Kết luận:** Sự cố Robodebt (2015-2019) xảy ra do thiếu quyết định thẩm định và phê duyệt tuân thủ pháp lý trước khi kích hoạt thuật toán tính nợ tự động bằng cách lấy trung bình thu nhập năm (trái luật tính theo thu nhập thực từng kỳ), đồng thời thiếu quyết định chính thức dừng chương trình khi cơ chế này chạy nhiều năm (`D1-D4`).
- **Con số đáng chú ý nhất:** Chương trình vận hành sai luật trong khoảng 4 năm (`2015-2019`), buộc nhà nước hoàn **746 triệu AUD** cho khoảng `381.000` người và xóa hoặc giảm tổng cộng **1,751 tỷ AUD** tiền nợ (đã gồm khoản hoàn), cùng chi phí làm lại ước khoảng `20-45 triệu AUD` (`D1`, `D4`, `D5`, `D7`).
- **Đề nghị:** Giám đốc Điều hành Chương trình Tuân thủ Phúc lợi phê duyệt và kích hoạt **Thẻ kiểm soát 1** (*Cổng phê duyệt tuân thủ pháp lý thuật toán trước triển khai*, chi phí `120.000 AUD/năm`, rẻ nhất trong 3 thẻ) trước mọi đợt phát hành công thức tính tự động, kết hợp triển khai **Thẻ 2** và **Thẻ 3** để chặn dữ liệu bình quân và tự động ngắt khi khiếu nại tăng cao.

## Dòng thời gian sự cố

| Ngày | Sự kiện | Ai thấy hoặc làm | Nguồn |
| --- | --- | --- | --- |
| Năm 2015 (hồ sơ rút gọn không nêu ngày/tháng cụ thể) | Khởi chạy chương trình Robodebt: hệ thống tự động tính nợ trợ cấp của người dân bằng cách lấy trung bình thu nhập năm chia đều cho từng kỳ, trái với luật tính theo thu nhập thực của từng kỳ. | Cơ quan triển khai chương trình phúc lợi của Chính phủ Úc đưa hệ thống tự động vào vận hành (hồ sơ rút gọn không nêu đích danh cá nhân phê duyệt). | `docs/ho-so-ca/robodebt.md` dòng 1, 3; `docs/lab/lab-ngay-1.html` D1, D2, D3 |
| Giai đoạn 2015–2019 (hồ sơ rút gọn không nêu mốc ngày cụ thể) | Cơ chế tính nợ bằng trung bình thu nhập chạy liên tục trong nhiều năm trước khi bị dừng, tạo ra hàng trăm nghìn khoản nợ sai quy định pháp luật. | Hệ thống tự động phát hành khoản nợ qua nhiều năm; hồ sơ rút gọn không nêu đích danh ai phát hiện sai phạm trước khi dừng. | `docs/ho-so-ca/robodebt.md` dòng 1, 3; `docs/lab/lab-ngay-1.html` D1, D2, D4 |
| Ngày 7/7/2023 | Ủy ban Hoàng gia (Royal Commission into the Robodebt Scheme) công bố báo cáo, kết luận cơ chế này là "thô thiển và tàn nhẫn", bất hợp pháp, ghi nhận hoàn 746 triệu AUD cho khoảng 381.000 người, tổng nợ xóa/giảm 1,751 tỷ AUD và đưa ra 57 khuyến nghị. | Ủy ban Hoàng gia công bố báo cáo điều tra chính thức (`robodebt.royalcommission.gov.au`). | `docs/ho-so-ca/robodebt.md` dòng 5, 7, 9; `docs/lab/lab-ngay-1.html` D5, D6, D7 |

* **Độ trễ phát hiện:** Không tính được số ngày chính xác vì hồ sơ rút gọn (`D1–D4`) chỉ nêu khoảng năm `2015–2019` mà không ghi ngày/tháng khởi chạy hay ngày/tháng dừng hệ thống; chỉ xác định được cơ chế tính nợ trái luật đã vận hành kéo dài suốt **nhiều năm (trong giai đoạn 2015–2019)** trước khi bị dừng và công bố báo cáo tổng kết vào ngày **7/7/2023** (`docs/ho-so-ca/robodebt.md` dòng 1, 3, 7; `docs/lab/lab-ngay-1.html` D1–D6).

## Phần A: Phiếu mổ xẻ (Câu 1-7)

| # | Câu hỏi | Bài video | Trả lời | Bằng chứng (tệp, ngày, dòng) |
|---|---|---|---|---|
| 1 | Tóm tắt sự cố trong một câu | | Chương trình Robodebt của Chính phủ Úc (2015-2019) tự động tính nợ trợ cấp theo cách lấy trung bình thu nhập trái luật trong nhiều năm, buộc nhà nước hoàn 746 triệu AUD cho khoảng 381.000 người và xóa hoặc giảm tổng cộng 1,751 tỷ AUD tiền nợ. | `docs/ho-so-ca/robodebt.md` dòng 1, 3, 5; `docs/lab/lab-ngay-1.html` `D1-D5` |
| 2 | Lỗi gì tồn tại? | 3 | Chuỗi 3 bước, Bước 1 (*Lỗi tồn tại: Có*). Hệ thống tự động tính nợ trợ cấp bằng cách lấy trung bình thu nhập năm (*income averaging*) chia đều cho từng kỳ, sai lệch với quy định pháp luật yêu cầu tính theo thu nhập thực của từng kỳ. | `docs/ho-so-ca/robodebt.md` dòng 3; `docs/lab/lab-ngay-1.html` `D2`, `D3` |
| 3 | Ai đã thấy, khi nào? Trỏ tới chi tiết trong hồ sơ | 3 | Chưa rõ trong hồ sơ rút gọn: tài liệu chỉ ghi nhận cách tính trái luật đã chạy nhiều năm giai đoạn 2015-2019 trước khi bị dừng và chưa nêu đích danh cá nhân hay thời điểm đầu tiên nội bộ phát hiện sai lệch. | `docs/ho-so-ca/robodebt.md` dòng 1, 3; `docs/lab/lab-ngay-1.html` `D1`, `D4` |
| 4 | Quyết định nào đã không được ra? | 3 | Chuỗi 3 bước, Bước 3 (*Một quyết định chính thức được ra: Không*, chuỗi đứt tại đây). Thiếu hai quyết định quản trị bắt buộc: (1) Quyết định thẩm định và phê duyệt tuân thủ pháp lý (*Legal Compliance Sign-off*) trước khi đưa công thức tính nợ tự động vào vận hành; (2) Quyết định chính thức dừng chương trình thu hồi nợ tự động ngay khi xuất hiện sai lệch so với luật tính theo thu nhập thực từng kỳ thay vì để chạy nhiều năm (`2015-2019`). *(Lưu ý: Robodebt là hệ thống tự động, chưa phải AI, nhưng cùng bài học về điểm phê duyệt và theo dõi.)* | `docs/ho-so-ca/robodebt.md` dòng 3, 7, 11; `docs/lab/lab-ngay-1.html` `D2`, `D3`, `D4`, `D6` |
| 5 | Vai trò nào lẽ ra phải ra quyết định đó: owner, steward, custodian hay consumer? | 2 | **Owner:** Giám đốc Điều hành Chương trình Tuân thủ Phúc lợi (*Program Director, Welfare Compliance*). Đây là người chịu trách nhiệm giải trình cao nhất về tính hợp pháp và chính xác của cơ chế thu hồi nợ trợ cấp, nắm thẩm quyền phê duyệt hoặc ban hành quyết định chặn đưa hệ thống tính nợ tự động vào vận hành khi thuật toán chưa tuân thủ luật tính theo thu nhập thực của từng kỳ. | `docs/ho-so-ca/robodebt.md` dòng 3; `docs/lab/lab-ngay-1.html` `D2`, `D3`, `D4` |
| 6 | Gần với kiểu hỏng nào trong 5 kiểu? Dấu hiệu nào lẽ ra đo được từ trước? | 4 | **Kiểu 2: Chính sách không ai thực thi.** Quy định pháp luật bắt buộc tính nợ theo thu nhập thực của từng kỳ đã tồn tại rõ ràng, nhưng không có cơ chế kiểm soát cưỡng chế tuân thủ khi triển khai và vận hành hệ thống tự động. *Dấu hiệu đo được từ trước:* phương thức tính trên hồ sơ xuất nợ sử dụng "thu nhập trung bình năm" thay vì "thu nhập thực từng kỳ" và trạng thái thẩm định tuân thủ pháp lý của công thức ghi nhận "Chưa đạt / Không khớp quy định luật" ngay trước khi kích hoạt hệ thống giai đoạn 2015-2019. | `docs/ho-so-ca/robodebt.md` dòng 1, 3; `docs/lab/lab-ngay-1.html` `D1-D4` |
| 7 | Thiệt hại theo 3 loại: trực tiếp, làm lại, cơ hội bị lỡ (ước đoán ghi khoảng và giả định) | 3 | Hoàn trả tiền và xóa/giảm nợ sai quy định cho người dân. **Thiệt hại trực tiếp (`C_hỏng`):** hoàn 746 triệu AUD cho khoảng 381.000 người, tổng nợ bị xóa hoặc giảm là 1,751 tỷ AUD (đã gồm khoản hoàn). Rà soát lại hàng trăm nghìn hồ sơ nợ, sửa đổi hệ thống/quy trình tính toán, vận hành hoàn tiền và phục vụ điều tra Ủy ban Hoàng gia. **Chi phí làm lại (`C_làm_lại`):** khoảng 20-45 triệu AUD (*Giả định:* huy động 100-150 nhân sự nghiệp vụ phúc lợi, kỹ sư dữ liệu, kiểm toán và pháp chế × 100-150 AUD/giờ × 2.000 giờ/người trong 12 tháng). Suy giảm niềm tin công chúng và nguồn lực hành chính bị phân tán để thực hiện 57 khuyến nghị. **Cơ hội bị lỡ (`C_cơ_hội`):** chưa có số liệu định lượng trong hồ sơ nên không quy đổi tùy tiện ra tiền. | `docs/ho-so-ca/robodebt.md` dòng 5, 7; `docs/lab/lab-ngay-1.html` `D4`, `D5`, `D6`, `D7` |

## Phần B: Thẻ kiểm soát (Ca 3)

### Thẻ 1

| Mục | Nội dung |
| --- | --- |
| Tên kiểm soát | Cổng thẩm định pháp lý và phê duyệt thuật toán tính nợ trước vận hành (Legal & Algorithmic Approval Gate) |
| Đặt ở đâu | Bước của vòng đời dữ liệu, hoặc điểm kiểm soát AI | AI: phê duyệt mô hình |
| Ngưỡng hoặc điều kiện | 100% quy tắc/công thức tính nợ trợ cấp tự động phải khớp quy định pháp luật tính theo thu nhập thực của từng kỳ và có biên bản thẩm định pháp lý đạt trạng thái PASSED; còn từ 1 điều kiện tuân thủ ở trạng thái OPEN hoặc sử dụng công thức trung bình thu nhập, hệ thống chặn hoàn toàn quyền đưa vào vận hành (`D2`, `D3`). |
| Người ký | Giám đốc Điều hành Chương trình Tuân thủ Phúc lợi (Program Director, Welfare Compliance) |
| Tự động thế nào | Hệ thống quản lý phát hành quy tắc nghiệp vụ (Rule/Model Release Gate) tự động kiểm tra cờ xác nhận tuân thủ pháp lý (`Legal_Compliance = PASSED`) và chữ ký số trong cơ sở dữ liệu quản trị; tự động khóa nút kích hoạt chạy tự động trên môi trường thật nếu thiếu xác nhận. |
| Bằng chứng để lại | Nhật ký `Rule Release Gate Log` có dấu thời gian (mã phiên bản quy tắc tính nợ, kết quả thẩm định khớp luật, trạng thái PASS/BLOCK), biên bản thẩm định pháp lý đính kèm và chữ ký số của Giám đốc Điều hành Chương trình Tuân thủ Phúc lợi. |
| Đáng làm không | Vế chi phí 120.000 AUD < vế rủi ro 87.550.000 AUD: đáng làm. Giả định: thiệt hại 1,751 tỷ AUD (tổng nợ bị xóa/giảm đã gồm 746 triệu AUD hoàn trả) lấy từ `docs/ho-so-ca/robodebt.md` dòng 5 (`D5`); chi phí dựng cổng thẩm định ~120.000 AUD; chi phí chạy là 0 AUD/lần (cho 12 đợt cập nhật quy tắc/năm) vì hệ thống tự động kiểm tra cờ trạng thái khi phát hành nên chi phí biên mỗi lần chạy bằng 0 và đã nằm trong hạ tầng cũng như công duyệt định kỳ; xác suất sự cố 5%/năm là ước đoán của nhóm. Kiểm tra nhạy cảm ở mức xác suất bảo thủ 0,1%/năm: vế rủi ro = 0,1% × 1,751 tỷ AUD = 1.751.000 AUD/năm > 120.000 AUD/năm, kiểm soát vẫn hoàn toàn đáng làm. |

### Thẻ 2

| Mục | Nội dung |
|---|---|
| Tên kiểm soát | Bộ lọc chặn xuất thông báo nợ từ dữ liệu thu nhập bình quân (*Period-Actual Income Verification Gate*) |
| Đặt ở đâu | Dùng dữ liệu |
| Ngưỡng hoặc điều kiện | 100% hồ sơ tính nợ trợ cấp phải sử dụng dữ liệu thu nhập thực của từng kỳ (`ACTUAL_PERIOD`) có đầy đủ chứng từ theo kỳ lương; bất kỳ hồ sơ nào sử dụng dữ liệu thu nhập trung bình năm (`AVERAGED`) hoặc thiếu dữ liệu thu nhập thực từng kỳ đều bị tự động từ chối (`REJECT`) và chặn phát hành thông báo nợ (`D2`, `D3`). |
| Người ký (một chức danh) | Trưởng quản trị Dữ liệu Phúc lợi (*Head of Welfare Data Governance*) |
| Tự động thế nào | Bộ kiểm định quy tắc dữ liệu tự động chạy trước mỗi đợt phát hành thông báo nợ; tự động tách và khóa các hồ sơ dùng phương pháp chia bình quân thu nhập, chặn lệnh gửi thông báo thu hồi nợ tự động tới người dân. |
| Bằng chứng để lại | Nhật ký `Debt Calculation Audit Log` hằng ngày (mã hồ sơ, loại dữ liệu thu nhập đầu vào `ACTUAL_PERIOD` hoặc `AVERAGED`, kết quả `PASS/REJECT`, dấu thời gian) và phiếu ngoại lệ tự động chuyển thẩm định viên xử lý thủ công. |
| Đáng làm không | Vế chi phí `425.000 AUD` < vế rủi ro `87.550.000 AUD`: **đáng làm**. *Giả định:* thiệt hại 1,751 tỷ AUD lấy từ `docs/ho-so-ca/robodebt.md` dòng 5 (`D5`); chi phí dựng bộ lọc kiểm định ~400.000 AUD, vận hành ~100 AUD/ngày × 250 ngày làm việc/năm; xác suất sự cố 5%/năm là ước đoán của nhóm. Kiểm tra nhạy cảm ở mức xác suất bảo thủ `0,1%/năm`: vế rủi ro = `0,1% × 1,751 tỷ AUD = 1.751.000 AUD/năm > 425.000 AUD/năm`, kiểm soát vẫn đáng làm. |

### Thẻ 3

| Mục | Nội dung |
|---|---|
| Tên kiểm soát | Cầu dao ngắt tự động theo dõi tỷ lệ khiếu nại và hủy/giảm nợ sau phát hành (*Post-Deployment Debt Reversal & Dispute Circuit Breaker*) |
| Đặt ở đâu | AI: theo dõi sau triển khai |
| Ngưỡng hoặc điều kiện | Nếu tỷ lệ hồ sơ nợ tự động bị người dân khiếu nại hoặc phải điều chỉnh giảm/xóa sau khi đối chiếu chứng từ thu nhập thực vượt quá `5%` trong `1` tháng, hoặc tổng số hồ sơ phát sinh nợ tự động tăng đột biến `> 20%` so với trung bình cùng kỳ trước khi tự động hóa, hệ thống tự động tạm dừng phát hành thông báo nợ hàng loạt (`D2`, `D4`, `D5`). |
| Người ký (một chức danh) | Giám đốc Kiểm soát Tuân thủ và Khiếu nại (*Compliance & Dispute Controller*) |
| Tự động thế nào | Hệ thống giám sát sau triển khai tự động tổng hợp tỷ lệ hủy/giảm nợ và lượng khiếu nại hằng tuần; khi vượt ngưỡng, tự động kích hoạt cầu dao ngắt (*Circuit Breaker*) tạm khóa luồng phát hành thông báo nợ tự động và mở phiếu điều tra cấp độ `P1`. |
| Bằng chứng để lại | Báo cáo `Post-Deployment Dispute & Reversal Log` hằng tuần, mã phiếu `P1 Circuit Breaker Ticket` có dấu thời gian tạm dừng hệ thống và biên bản ký xác nhận nguyên nhân gốc của Giám đốc Kiểm soát Tuân thủ và Khiếu nại. |
| Đáng làm không | Vế chi phí `254.160 AUD` < vế rủi ro `87.550.000 AUD`: **đáng làm**. *Giả định:* thiệt hại 1,751 tỷ AUD lấy từ `docs/ho-so-ca/robodebt.md` dòng 5 (`D5`); chi phí xây dựng bộ giám sát và cầu dao ngắt ~250.000 AUD, vận hành ~80 AUD/tuần × 52 tuần/năm; xác suất sự cố 5%/năm là ước đoán của nhóm. Kiểm tra nhạy cảm ở mức xác suất bảo thủ `0,1%/năm`: vế rủi ro = `0,1% × 1,751 tỷ AUD = 1.751.000 AUD/năm > 254.160 AUD/năm`, kiểm soát vẫn đáng làm. |

## Đề xuất và kế hoạch hành động (Ca 3)

Nhóm đề cử **Thẻ 1: Cổng phê duyệt tuân thủ pháp lý thuật toán trước triển khai** vì đây là kiểm soát rẻ nhất (**120.000 AUD/năm**, so với Thẻ 3 `254.160 AUD` và Thẻ 2 `425.000 AUD`) đồng thời chặn ngay công thức trái luật trước khi phát hành thông báo nợ cho người dân; nhóm khuyến nghị kết hợp Thẻ 2 (chặn dữ liệu thu nhập bình quân) và Thẻ 3 (cầu dao ngắt sau triển khai) thành ba lớp kiểm soát đồng bộ.

| Việc cần làm | Ai làm | Hạn | Đầu ra | Ưu tiên |
| --- | --- | --- | --- | --- |
| Phê duyệt và kích hoạt Cổng thẩm định pháp lý trước vận hành (Thẻ 1) trên hệ thống quản lý quy tắc tính trợ cấp | Giám đốc Điều hành Chương trình Tuân thủ Phúc lợi (Program Director, Welfare Compliance) | 30/09/2023 | Quyết định ban hành chính sách & cấu hình khóa phát hành tự động kèm `Rule Release Gate Log` | cao |
| Thiết lập bộ lọc chặn xuất thông báo nợ từ dữ liệu thu nhập bình quân và bắt buộc xác minh thu nhập thực từng kỳ (Thẻ 2) | Trưởng quản trị Dữ liệu Phúc lợi (Head of Welfare Data Governance) | 31/10/2023 | Quy tắc kiểm định dữ liệu tự động hoạt động & nhật ký `Debt Calculation Audit Log` | cao |
| Triển khai cầu dao ngắt tự động theo dõi tỷ lệ khiếu nại và hủy/giảm nợ sau phát hành (Thẻ 3) | Giám đốc Kiểm soát Tuân thủ và Khiếu nại (Compliance & Dispute Controller) | 30/11/2023 | Bảng giám sát tự động hằng tuần & cơ chế kích hoạt phiếu `P1 Circuit Breaker Ticket` | cao |
| Rà soát toàn bộ 57 khuyến nghị của Ủy ban Hoàng gia và kiểm toán tuân thủ pháp lý các hệ thống tính trợ cấp tự động hiện hành | Giám đốc Điều hành Chương trình Tuân thủ Phúc lợi (Program Director, Welfare Compliance) | 31/12/2023 | Báo cáo đối chiếu 57 khuyến nghị & biên bản xác nhận tuân thủ của từng hệ thống tự động | vừa |
