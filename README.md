# TMS – Requirements Management

Bài thực hành số 5: Phân tích và quản lý yêu cầu. Dữ liệu kế thừa từ Bài 1–4, chủ đề hệ thống quản lý đào tạo (TMS).

## Phạm vi

Quản lý kế hoạch đào tạo, đăng ký học phần và kết quả học tập; theo dõi yêu cầu, ưu tiên và truy vết. Đây là mô hình quản lý yêu cầu, chưa phải phần mềm TMS triển khai thực tế.

## Stakeholder

| ID | Đại diện | Kỹ thuật thu thập |
|---|---|---|
| STK-01 | Sinh viên đại diện | Khảo sát + phỏng vấn |
| STK-02 | Trưởng phòng đào tạo | Phỏng vấn + workshop |
| STK-03 | Giảng viên đại diện | Phỏng vấn + quan sát |
| STK-04 | Tech Lead | Workshop kỹ thuật |
| STK-05 | Quản trị hệ thống | Phỏng vấn + phân tích tài liệu |
| STK-06 | Phòng pháp chế | Phân tích tài liệu + phỏng vấn |
| STK-07 | Product Owner (PO) | Workshop + thử nguyên mẫu |
| STK-08 | Ban giám hiệu | Phỏng vấn định hướng |

## Quy trình quản lý

- NEED → FEAT → UC / SUPL.
- Mỗi yêu cầu là một Issue, có ID ổn định và nhãn loại, ưu tiên MoSCoW.
- Các liên kết trong Issues và bảng bên dưới bảo đảm truy vết hai chiều.
- Trạng thái nguồn Đề xuất/Cần xác minh được giữ trong mô tả. Chưa xác nhận với stakeholder thực tế.
- Theo dõi thay đổi bằng comment và lịch sử Issue; khi thay đổi cần rà ảnh hưởng tới các yêu cầu liên quan.
- Project: To do (chờ phân tích), In progress (đang xử lý), Done (đã kiểm tra/xác nhận). Không coi yêu cầu đã hoàn thành chỉ vì đã nhập vào GitHub.
- AI hỗ trợ chuyển dữ liệu đã phân tích sang Issues; người học kiểm tra nội dung và mối liên kết.

## Danh mục và ma trận truy vết

| ID | Loại | Ưu tiên | Yêu cầu | Nguồn trực tiếp |
|---|---|---|---|---|
| [N01](https://github.com/dtc245200335-lab/TMS-Requirements-Management/issues/1) | NEED | Must | Sinh viên cần xem thời khóa biểu cá nhân theo tuần. | - |
| [N02](https://github.com/dtc245200335-lab/TMS-Requirements-Management/issues/2) | NEED | Must | Phòng đào tạo cần tiết kiệm 80% thời gian xử lý đăng ký thủ công. | - |
| [N03](https://github.com/dtc245200335-lab/TMS-Requirements-Management/issues/3) | NEED | Must | Người dùng cần hệ thống phản hồi nhanh khi đăng ký đông. | - |
| [N04](https://github.com/dtc245200335-lab/TMS-Requirements-Management/issues/4) | NEED | Must | Đội vận hành cần lưu dữ liệu trên PostgreSQL. | - |
| [N05](https://github.com/dtc245200335-lab/TMS-Requirements-Management/issues/5) | NEED | Must | Giảng viên cần nhập điểm và xuất bảng điểm môn học. | - |
| [N06](https://github.com/dtc245200335-lab/TMS-Requirements-Management/issues/6) | NEED | Must | Nhà trường cần thực hiện đúng quy chế đào tạo tín chỉ áp dụng. | - |
| [N07](https://github.com/dtc245200335-lab/TMS-Requirements-Management/issues/7) | NEED | Must | Người dùng cần hệ thống sẵn sàng trong giờ hành chính. | - |
| [N08](https://github.com/dtc245200335-lab/TMS-Requirements-Management/issues/8) | NEED | Must | Sinh viên năm nhất cần tự đăng ký dễ dàng. | - |
| [N09](https://github.com/dtc245200335-lab/TMS-Requirements-Management/issues/9) | NEED | Should | Ban giám hiệu cần nâng tỉ lệ đăng ký trực tuyến đến 90% trong 2 năm. | - |
| [N10](https://github.com/dtc245200335-lab/TMS-Requirements-Management/issues/10) | NEED | Must | Sinh viên cần được xác nhận khi đăng ký thành công. | - |
| [N11](https://github.com/dtc245200335-lab/TMS-Requirements-Management/issues/11) | NEED | Must | Phòng đào tạo cần lập kế hoạch lớp, lịch và công bố thông tin mỗi kỳ. | - |
| [N12](https://github.com/dtc245200335-lab/TMS-Requirements-Management/issues/12) | NEED | Must | Sinh viên và phòng đào tạo cần xử lý lớp đầy/trùng lịch hoặc sai điều kiện đăng ký. | - |
| [N13](https://github.com/dtc245200335-lab/TMS-Requirements-Management/issues/13) | NEED | Must | Quản trị và pháp chế cần bảo vệ dữ liệu cá nhân, điểm và lưu dấu thay đổi. | - |
| [F01](https://github.com/dtc245200335-lab/TMS-Requirements-Management/issues/14) | FEAT | Must | Lập và công bố kế hoạch đào tạo | [N11](https://github.com/dtc245200335-lab/TMS-Requirements-Management/issues/11) |
| [F02](https://github.com/dtc245200335-lab/TMS-Requirements-Management/issues/15) | FEAT | Must | Xem lịch học cá nhân | [N01](https://github.com/dtc245200335-lab/TMS-Requirements-Management/issues/1) |
| [F03](https://github.com/dtc245200335-lab/TMS-Requirements-Management/issues/16) | FEAT | Must | Đăng ký học phần trực tuyến | [N02](https://github.com/dtc245200335-lab/TMS-Requirements-Management/issues/2), [N08](https://github.com/dtc245200335-lab/TMS-Requirements-Management/issues/8), [N09](https://github.com/dtc245200335-lab/TMS-Requirements-Management/issues/9), [N12](https://github.com/dtc245200335-lab/TMS-Requirements-Management/issues/12) |
| [F04](https://github.com/dtc245200335-lab/TMS-Requirements-Management/issues/17) | FEAT | Must | Kiểm tra quy tắc đăng ký | [N02](https://github.com/dtc245200335-lab/TMS-Requirements-Management/issues/2), [N06](https://github.com/dtc245200335-lab/TMS-Requirements-Management/issues/6), [N12](https://github.com/dtc245200335-lab/TMS-Requirements-Management/issues/12) |
| [F05](https://github.com/dtc245200335-lab/TMS-Requirements-Management/issues/18) | FEAT | Must | Quản lý điểm và bảng điểm | [N05](https://github.com/dtc245200335-lab/TMS-Requirements-Management/issues/5), [N06](https://github.com/dtc245200335-lab/TMS-Requirements-Management/issues/6) |
| [F06](https://github.com/dtc245200335-lab/TMS-Requirements-Management/issues/19) | FEAT | Must | Thông báo xác nhận đăng ký | [N10](https://github.com/dtc245200335-lab/TMS-Requirements-Management/issues/10) |
| [F07](https://github.com/dtc245200335-lab/TMS-Requirements-Management/issues/20) | FEAT | Should | Báo cáo mức sử dụng và hiệu quả | [N02](https://github.com/dtc245200335-lab/TMS-Requirements-Management/issues/2), [N09](https://github.com/dtc245200335-lab/TMS-Requirements-Management/issues/9) |
| [F08](https://github.com/dtc245200335-lab/TMS-Requirements-Management/issues/21) | FEAT | Must | Hiệu năng phục vụ đồng thời | [N03](https://github.com/dtc245200335-lab/TMS-Requirements-Management/issues/3) |
| [F09](https://github.com/dtc245200335-lab/TMS-Requirements-Management/issues/22) | FEAT | Must | Hạ tầng dữ liệu và độ sẵn sàng | [N04](https://github.com/dtc245200335-lab/TMS-Requirements-Management/issues/4), [N07](https://github.com/dtc245200335-lab/TMS-Requirements-Management/issues/7), [N13](https://github.com/dtc245200335-lab/TMS-Requirements-Management/issues/13) |
| [F10](https://github.com/dtc245200335-lab/TMS-Requirements-Management/issues/23) | FEAT | Must | Khả dụng cho người dùng mới | [N08](https://github.com/dtc245200335-lab/TMS-Requirements-Management/issues/8) |
| [F11](https://github.com/dtc245200335-lab/TMS-Requirements-Management/issues/24) | FEAT | Must | An toàn và kiểm toán dữ liệu | [N06](https://github.com/dtc245200335-lab/TMS-Requirements-Management/issues/6), [N13](https://github.com/dtc245200335-lab/TMS-Requirements-Management/issues/13) |
| [UC01](https://github.com/dtc245200335-lab/TMS-Requirements-Management/issues/25) | UC | Must | Lập kế hoạch lớp học phần | [F01](https://github.com/dtc245200335-lab/TMS-Requirements-Management/issues/14) |
| [UC02](https://github.com/dtc245200335-lab/TMS-Requirements-Management/issues/26) | UC | Must | Duyệt và công bố kế hoạch | [F01](https://github.com/dtc245200335-lab/TMS-Requirements-Management/issues/14) |
| [UC03](https://github.com/dtc245200335-lab/TMS-Requirements-Management/issues/27) | UC | Must | Xem thời khóa biểu tuần | [F02](https://github.com/dtc245200335-lab/TMS-Requirements-Management/issues/15), [F10](https://github.com/dtc245200335-lab/TMS-Requirements-Management/issues/23) |
| [UC04](https://github.com/dtc245200335-lab/TMS-Requirements-Management/issues/28) | UC | Must | Đăng ký học phần | [F03](https://github.com/dtc245200335-lab/TMS-Requirements-Management/issues/16), [F04](https://github.com/dtc245200335-lab/TMS-Requirements-Management/issues/17), [F10](https://github.com/dtc245200335-lab/TMS-Requirements-Management/issues/23) |
| [UC05](https://github.com/dtc245200335-lab/TMS-Requirements-Management/issues/29) | UC | Must | Cấu hình điều kiện đăng ký | [F04](https://github.com/dtc245200335-lab/TMS-Requirements-Management/issues/17), [F01](https://github.com/dtc245200335-lab/TMS-Requirements-Management/issues/14) |
| [UC06](https://github.com/dtc245200335-lab/TMS-Requirements-Management/issues/30) | UC | Must | Nhập và gửi điểm | [F05](https://github.com/dtc245200335-lab/TMS-Requirements-Management/issues/18), [F11](https://github.com/dtc245200335-lab/TMS-Requirements-Management/issues/24) |
| [UC07](https://github.com/dtc245200335-lab/TMS-Requirements-Management/issues/31) | UC | Must | Duyệt và công bố điểm | [F05](https://github.com/dtc245200335-lab/TMS-Requirements-Management/issues/18), [F11](https://github.com/dtc245200335-lab/TMS-Requirements-Management/issues/24) |
| [UC08](https://github.com/dtc245200335-lab/TMS-Requirements-Management/issues/32) | UC | Must | Xuất bảng điểm môn học | [F05](https://github.com/dtc245200335-lab/TMS-Requirements-Management/issues/18) |
| [UC09](https://github.com/dtc245200335-lab/TMS-Requirements-Management/issues/33) | UC | Must | Nhận xác nhận đăng ký | [F06](https://github.com/dtc245200335-lab/TMS-Requirements-Management/issues/19), [F03](https://github.com/dtc245200335-lab/TMS-Requirements-Management/issues/16) |
| [UC10](https://github.com/dtc245200335-lab/TMS-Requirements-Management/issues/34) | UC | Should | Xem báo cáo đăng ký | [F07](https://github.com/dtc245200335-lab/TMS-Requirements-Management/issues/20) |
| [UC11](https://github.com/dtc245200335-lab/TMS-Requirements-Management/issues/35) | UC | Must | Đăng nhập và phân quyền | [F11](https://github.com/dtc245200335-lab/TMS-Requirements-Management/issues/24) |
| [UC12](https://github.com/dtc245200335-lab/TMS-Requirements-Management/issues/36) | UC | Must | Theo dõi vận hành và phục hồi | [F09](https://github.com/dtc245200335-lab/TMS-Requirements-Management/issues/22), [F11](https://github.com/dtc245200335-lab/TMS-Requirements-Management/issues/24) |
| [S01](https://github.com/dtc245200335-lab/TMS-Requirements-Management/issues/37) | SUPL | Must | Thời gian phản hồi | [F08](https://github.com/dtc245200335-lab/TMS-Requirements-Management/issues/21), [F03](https://github.com/dtc245200335-lab/TMS-Requirements-Management/issues/16), [F02](https://github.com/dtc245200335-lab/TMS-Requirements-Management/issues/15) |
| [S02](https://github.com/dtc245200335-lab/TMS-Requirements-Management/issues/38) | SUPL | Must | CSDL PostgreSQL | [F09](https://github.com/dtc245200335-lab/TMS-Requirements-Management/issues/22) |
| [S03](https://github.com/dtc245200335-lab/TMS-Requirements-Management/issues/39) | SUPL | Must | Uptime giờ hành chính | [F09](https://github.com/dtc245200335-lab/TMS-Requirements-Management/issues/22) |
| [S04](https://github.com/dtc245200335-lab/TMS-Requirements-Management/issues/40) | SUPL | Must | Khả dụng khi đăng ký | [F10](https://github.com/dtc245200335-lab/TMS-Requirements-Management/issues/23), [F03](https://github.com/dtc245200335-lab/TMS-Requirements-Management/issues/16) |
| [S05](https://github.com/dtc245200335-lab/TMS-Requirements-Management/issues/41) | SUPL | Must | Tuân thủ quy chế tín chỉ | [F04](https://github.com/dtc245200335-lab/TMS-Requirements-Management/issues/17), [F05](https://github.com/dtc245200335-lab/TMS-Requirements-Management/issues/18), [F11](https://github.com/dtc245200335-lab/TMS-Requirements-Management/issues/24) |
| [S06](https://github.com/dtc245200335-lab/TMS-Requirements-Management/issues/42) | SUPL | Must | Phân quyền truy cập | [F11](https://github.com/dtc245200335-lab/TMS-Requirements-Management/issues/24), [F05](https://github.com/dtc245200335-lab/TMS-Requirements-Management/issues/18), [F03](https://github.com/dtc245200335-lab/TMS-Requirements-Management/issues/16) |
| [S07](https://github.com/dtc245200335-lab/TMS-Requirements-Management/issues/43) | SUPL | Must | Toàn vẹn giao dịch đăng ký | [F03](https://github.com/dtc245200335-lab/TMS-Requirements-Management/issues/16), [F04](https://github.com/dtc245200335-lab/TMS-Requirements-Management/issues/17), [F09](https://github.com/dtc245200335-lab/TMS-Requirements-Management/issues/22) |
| [S08](https://github.com/dtc245200335-lab/TMS-Requirements-Management/issues/44) | SUPL | Must | Ghi nhận thay đổi | [F11](https://github.com/dtc245200335-lab/TMS-Requirements-Management/issues/24), [F05](https://github.com/dtc245200335-lab/TMS-Requirements-Management/issues/18), [F03](https://github.com/dtc245200335-lab/TMS-Requirements-Management/issues/16) |
| [S09](https://github.com/dtc245200335-lab/TMS-Requirements-Management/issues/45) | SUPL | Must | Sao lưu và phục hồi | [F09](https://github.com/dtc245200335-lab/TMS-Requirements-Management/issues/22) |
| [S10](https://github.com/dtc245200335-lab/TMS-Requirements-Management/issues/46) | SUPL | Must | Xác nhận email đáng tin cậy | [F06](https://github.com/dtc245200335-lab/TMS-Requirements-Management/issues/19) |
| [S11](https://github.com/dtc245200335-lab/TMS-Requirements-Management/issues/47) | SUPL | Should | Chỉ tiêu hiệu quả nghiệp vụ | [F07](https://github.com/dtc245200335-lab/TMS-Requirements-Management/issues/20), [F03](https://github.com/dtc245200335-lab/TMS-Requirements-Management/issues/16) |
