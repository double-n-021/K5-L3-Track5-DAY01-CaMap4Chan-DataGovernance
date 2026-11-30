# Báo cáo nhóm: Mổ xẻ một sự cố

Báo cáo mổ xẻ sự cố của nhóm **CaMap4Chan**. Mỗi kết luận trỏ tới một chi tiết có ngày hoặc nguồn trong hồ sơ. Chấm theo [`Rubric.md`](../../Rubric.md).

- **Nhóm:** CaMap4Chan
- **Thành viên:** Bùi Đặng Nhật Nguyên, Nguyễn Hoàng Gia An, Từ Huy Bảo
- **Ca được giao:** Ca 1: Mars Climate Orbiter (NASA, 1999)

> [!TIP]
> **Viết theo lối "không đổ lỗi"** (blameless): tìm quyết định và quy trình còn thiếu, không tìm người để trách. Ghi chức danh, không ghi tên người.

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

## Đề xuất của nhóm

Kiểm soát nhóm đề cử là "rẻ nhất mà vẫn chặn được sự cố", và lý do (một đoạn ngắn):

Nhóm đề cử **Thẻ 1: Cổng kiểm định đơn vị dữ liệu giao diện tự động (*Interface Unit Schema Gate*)** vì kiểm soát này **chặn sự cố tận gốc ngay tại Bước 1** (ở *Điểm hai hệ thống trao đổi số liệu*), ngăn không cho dữ liệu sai đơn vị `lbf.s` lọt vào hệ thống điều hướng để tích lũy sai lệch suốt 5 tháng và triệt tiêu sự phụ thuộc vào việc con người tự phát hiện qua email (`D1-D5`). Về kinh tế, chi phí năm đầu là **57.300 USD** (chỉ bằng **~4,6%**, thấp hơn **~21,8 lần** rủi ro kỳ vọng 1,25 triệu USD/năm), và từ năm thứ 2 vận hành chỉ còn **7.300 USD/năm** (tương đương ~20 USD/ngày). Mặc dù **Thẻ 2** có chi phí năm đầu thấp hơn (`41.000 USD`), Thẻ 1 chặn ngay từ đầu nguồn; nhóm khuyến nghị triển khai ưu tiên **Thẻ 1** ngay đợt 1 và kết hợp **Thẻ 2** làm lớp phòng vệ thứ hai tại Bước 3.

| Việc cần làm | Chủ trì (một chức danh) | Hạn | Ưu tiên (cao, vừa, thấp) |
|---|---|---|---|
| Triển khai Cổng kiểm định đơn vị dữ liệu giao diện `N.s` tự động (Thẻ 1) | Trưởng kỹ sư giao diện hệ thống sứ mệnh | Tuần 1-2 sau phê duyệt | cao |
| Thiết lập quy tắc ngưỡng 3 sigma và tích hợp mở `P1 Anomaly Ticket` tự động (Thẻ 2) | Giám đốc quản lý sứ mệnh Mars Climate Orbiter | Tuần 2-4 sau phê duyệt | cao |
| Xây dựng bộ *golden test vectors* và cổng CI/CD Release Gate liên tổ chức (Thẻ 3) | Giám đốc đảm bảo chất lượng sứ mệnh | Tháng 2 sau phê duyệt | vừa |
