# TEAM - Track 5 - Day 01

- **Tên nhóm:** CaMap4Chan
- **Lớp:** L3B - Track 5
- **Ca được giao:** Cả 3 ca (Ca 1: Mars Climate Orbiter; Ca 2: London Whale; Ca 3: Robodebt)

## Thành viên và phân công

Điền một dòng cho mỗi thành viên. Dùng vai trò đã thống nhất trong [handout 06](docs/handouts/06-capstone-lam-quen-caseco.md) và ghi rõ phần việc mỗi người phụ trách (nhóm 3 người ghép 5 vai của Handout 06).

| STT | Họ và tên | MSSV | Vai trò | Phần việc phụ trách |
|---:|---|---|---|---|
| 1 | Bùi Đặng Nhật Nguyên | 2A202603937 | Trưởng nhóm (A) + Người trình bày | Giữ tiến độ, là người chốt (`A`) khi bất đồng; dựng Dòng thời gian + Câu 1-4 Phần A (`REPORT.md`); viết Thẻ kiểm soát 1; hoàn thiện `cam-ket-nhom.md`; tổng hợp Tóm tắt lãnh đạo (<= 3 câu); chạy `L.check_submission()`; trình bày 2 phút và bảo vệ bài. |
| 2 | Nguyễn Hoàng Gia An | 2A202603799 | Steward dữ liệu + Phụ trách rủi ro AI | Giữ nhất quán thuật ngữ và bằng chứng (`ngày/nguồn/trang`); làm Câu 5-6 Phần A (Vai trò + Kiểu hỏng + dấu hiệu đo được); viết Thẻ kiểm soát 2; hoàn thiện cột *Bảng doanh thu theo kênh* (`ban-do-vai-tro.md`); rà soát chéo 4 tiêu chí cho cả 3 thẻ kiểm soát. |
| 3 | Từ Huy Bảo | 2A202604021 | Phụ trách quyền riêng tư (kiêm Kiểm toán chi phí và Rubric) | Đối chiếu Luật Dữ liệu `60/2024` và Luật BVDLCN `91/2025`; làm Câu 7 Phần A (3 loại chi phí kèm khoảng và giả định); viết Thẻ kiểm soát 3; hoàn thiện cột *Bảng dữ liệu chuyến đi* (`ban-do-vai-tro.md`); kiểm tra không lọt PII thật và chấm thử theo `Rubric.md`. |

## INDIVIDUAL

Mỗi thành viên sao chép mẫu dưới đây, đổi tiêu đề thành `HoVaTen-MSSV` của mình và điền phần của mình. Nêu một việc cụ thể bạn đã làm và một điều bạn học được từ ca của nhóm.

### BuiDangNhatNguyen-2A202603937

- **Phần tôi đã đóng góp:** Thiết lập repo nhóm `K5-L3-Track5-DAY01-CaMap4Chan-DataGovernance` và checklist phân công 3 thành viên; hoàn thiện Dòng thời gian (độ trễ ~5 tháng), Câu 1-4 Phần A (chuỗi 3 bước và quyết định quản trị bị thiếu), Thẻ kiểm soát 1 (*Cổng kiểm định đơn vị dữ liệu giao diện tự động*), Bản cam kết nhóm (`cam-ket-nhom.md`), Tóm tắt lãnh đạo trong `REPORT.md`; xây dựng bản trình chiếu demo 2 phút (`demo-2phut.html`), chạy `L.check_submission()` kiểm tra nộp bài và trình bày bảo vệ bài nhóm.
- **Điều tôi học được:** Một sự cố dữ liệu nghiêm trọng như Mars Climate Orbiter hiếm khi dừng ở lỗi kỹ thuật đơn lẻ (sai đơn vị `lbf.s` và `N.s`), mà xảy ra khi không có quyết định chính thức gắn với đúng một chức danh chịu trách nhiệm giải trình (`Owner`) và cơ chế kiểm soát tự động có ngưỡng, người ký, bằng chứng để chặn lỗi ngay từ cổng trao đổi dữ liệu.

### NguyenHoangGiaAn-2A202603799

- **Phần tôi đã đóng góp:** Chuẩn hóa bảng dữ kiện `D1-D7` và thuật ngữ 4 vai trò cho nhóm; hoàn thiện và rà soát Câu 5-6 Phần A, Thẻ kiểm soát 2, kiểm chéo 4 tiêu chí cho cả 3 thẻ kiểm soát trong `REPORT.md`, và hoàn thiện cột *Bảng doanh thu theo kênh* trong `ban-do-vai-tro.md`.
- **Điều tôi học được:** Dữ liệu sai hiếm khi chỉ do lỗi kỹ thuật mà thường bắt nguồn từ việc thiếu một quyết định quản trị rõ ràng gắn với đúng một chức danh chịu trách nhiệm giải trình (`Owner`) và cơ chế kiểm soát tự động có ngưỡng, người ký, bằng chứng.

### TuHuyBao-2A202604021

- **Phần tôi đã đóng góp:** Phân tích và chuẩn hóa Câu 7 Phần A (3 loại chi phí sự cố kèm khoảng ước đoán và giả định) và Thẻ kiểm soát 3 trong `REPORT.md`; hoàn thiện cột *Bảng dữ liệu chuyến đi* trong `ban-do-vai-tro.md` đối chiếu Luật Dữ liệu `60/2024` và Luật BVDLCN `91/2025`; rà soát nguyên tắc không lộ dữ liệu cá nhân thật và đối chiếu bài nộp với thang chấm `Rubric.md`.
- **Điều tôi học được:** Việc lượng hóa rủi ro thành 3 loại chi phí kèm giả định minh bạch và phân biệt rõ vai trò pháp lý (Bên kiểm soát, Bên thứ ba, Chủ thể dữ liệu) giúp thuyết phục lãnh đạo phê duyệt kiểm soát dữ liệu dễ hơn nhiều so với việc chỉ báo lỗi kỹ thuật.
