# Lab 5 · Ai được xem, ở dạng nào, trong bao lâu · Nhóm MRX

> Điền trong giờ. Mỗi ô "…" phải được thay bằng nội dung thật trước khi chạy `python3 -m labkit`.
> Ghi đúng kết quả máy in ra; không chạy lại cho tới khi đẹp.

## Chặng 1 · Nhận diện dữ liệu cá nhân trong chat (tập dev)

| Lần chạy | Bộ nhận diện đã có | Precision | Recall | F1 | Báo nhầm đáng chú ý nhất |
|---|---|---:|---:|---:|---|
| Khởi đầu | EMAIL, SDT đơn giản | 1.00 | 0.14 | 0.25 | Không có báo nhầm; vấn đề là bỏ sót 72/84. SDT chỉ bắt dãy 10 số liền, sót dạng `0819 227 661`, `0889.666.374`, `+84 81 910 2448` |
| Sau khi sửa | EMAIL, SDT (3 mẫu), CCCD, STK, THE, BIEN_SO, HO_TEN | 1.00 | 0.87 | 0.93 | Bản giữa chừng (PR #1, F1 0.71) báo nhầm số đơn khiếu nại `017030760046` là CCCD và mã giao dịch 16 số là STK. Đã sửa bằng `loai_tru` ("khiếu nại", "hồ sơ", "mã giao dịch"). Bản cuối không còn báo nhầm trên tập dev |

Bản cuối trên tập dev: F1 bằng 1.00 cho cả sáu loại bắt buộc (EMAIL, SDT, CCCD, STK, THE, BIEN_SO). Chỉ còn bỏ sót HO_TEN (6/20) và DIA_CHI (5/5, nhóm chưa làm). Hai loại này không tính điểm.

- Bộ nhận diện nào khó nhất, vì sao: HO_TEN. Regex chữ hoa đầu từ không phân biệt được tên người với tên đường ("Trần Hưng Đạo", "Hai Bà Trưng") hay chữ đầu câu, nên nhóm để `diem` 0.4 dưới ngưỡng và dựa vào ngữ cảnh ("khách", "anh", "chị", "chủ tài khoản"). Vẫn sót 6/20, recall 0.70. Trong sáu loại bắt buộc, SDT khó nhất: một số có bốn cách viết (liền, chấm, cách, +84) và dễ lẫn với hotline `1900 6868`, mã chuyến `CX48691`, số khiếu nại 12 số bắt đầu bằng 0.
- Một báo nhầm nhóm cố ý chấp nhận (và vì sao chấp nhận được): STK để `diem` 0.5, bằng ngưỡng. Vì vậy một dãy 10–16 số không có từ loại trừ vẫn bị báo là STK; thử `Số hợp đồng 1234567890123 đã ký xong.` thì máy che oan số hợp đồng. Nhóm chấp nhận vì để lọt một số tài khoản ngân hàng đắt hơn che oan một mã nội bộ, và các mã nội bộ hay gặp (mã giao dịch, khiếu nại, hồ sơ) đã nằm trong `loai_tru`.
- Nguồn của các mẫu regex (`Nhóm` hoặc tên công cụ AI và phần nhóm sửa): EMAIL và SDT gốc là bộ khởi đầu của đề. CCCD, STK, THE, BIEN_SO, HO_TEN do nhóm (thành viên A) viết qua PR #1, chỉnh tiếp ở PR #3. Gợi ý sửa SDT (chấm, cách, +84), BIEN_SO dạng `15F-187.83` và `loai_tru` cho CCCD/STK lấy từ review của Claude (trợ lý AI) trên PR #1. Nhóm kiểm lại trên tập dev trước khi giữ, không chỉnh theo tập kiểm.

## Chặng 2 · Che theo người nhận

| Loại | Toán tử trong `chinh-sach-che.json` | Người nhận bản đã che | Vì sao chọn toán tử này |
|---|---|---|---|
| SDT | `che:4` | Tổng đài viên xử lý ticket | Tổng đài chỉ cần đối chiếu bốn số cuối khi khách gọi vào (`******1191`). Không cần số đầy đủ, vì số thật chỉ mở khi khách có ticket (xem dưới) |
| CCCD | `token` | Tổng đài viên xử lý ticket | Tổng đài không cần số căn cước. Token cho biết hai tin nhắn nói về cùng một hồ sơ tài xế mà không lộ số. Nếu không cần gộp như vậy thì nên đổi sang `thay`, vì token tất định cho phép nối các tập |
| STK | `token` | Tổng đài viên xử lý ticket | Như CCCD: không lộ số tài khoản, nhưng vẫn thấy một STK nhận tiền cho nhiều tài xế (dấu hiệu gian lận). Token là dữ liệu đã giả danh, vẫn là dữ liệu cá nhân |
| THE | `che:4` | Tổng đài viên xử lý ticket | Khách hỏi "thẻ đuôi 4802 bị trừ hai lần", tổng đài cần đúng bốn số cuối để đối chiếu. Bốn số cuối không đủ để giao dịch |
| HO_TEN | `giu` | Tổng đài viên xử lý ticket | Lý do để nguyên: tổng đài phải gọi đúng tên khách và tài xế khi xử lý khiếu nại, và tên vốn hiện trên màn hình ticket của họ. Vì để nguyên nên bản che này vẫn là dữ liệu cá nhân lớp MAT, chỉ dùng nội bộ, không gửi ra ngoài. BIEN_SO cũng để `giu` với cùng lý do: khiếu nại "tài xế biển số 51G-940.64 đi sai đường" cần biển số để tìm chuyến; biển số gắn công khai trên xe (lớp NOI_BO) |

Đọc 10 dòng đầu `ket-qua/chat_kiem_da_che.csv`: không sót số điện thoại, căn cước, tài khoản hay số thẻ. Họ tên và biển số còn nguyên đúng theo chính sách `giu`. Bản này chạy với khóa ngẫu nhiên đặt trong biến môi trường, không ghi vào repo.

- Nhà khoa học dữ liệu cần nối chat với chuyến theo khách mà không thấy số điện thoại. Toán tử nào làm được, và vì sao `thay` không làm được: `token`. HMAC-SHA256 có khóa, sau khi chuẩn hóa (`+84 912 345 678` và `0912 345 678` ra cùng một token), nên cùng một khách cho cùng một mã trong chat và trong bảng chuyến, nối và đếm theo khách được mà không thấy số. `thay` biến mọi số thành cùng nhãn `<SDT>`, mất khả năng phân biệt khách nên không nối được. Bản giao cho nhà khoa học dữ liệu phải dùng chính sách riêng với SDT là `token`, không phải `che:4` của bản tổng đài. Hai nguồn phải dùng cùng khóa và cùng cách chuẩn hóa. Token tất định cũng cho phép nối mọi tập với nhau, nên chỉ token hóa trường thật sự cần nối (ở đây là SDT); các loại khác để `thay`.
- Ai giữ khóa `CASECO_KHOA_TOKEN` (không phải người nhận dữ liệu), và nhân viên tổng đài được thấy số thật trong trường hợp nào: khóa do Giám đốc An toàn thông tin (CISO) quản lý trong kho bí mật. Data Engineering chỉ gọi dịch vụ token hóa, không đọc được khóa. Nhà khoa học dữ liệu và tổng đài viên là người nhận nên không giữ khóa; người giữ khóa mà có token thì đảo ngược được bằng cách thử lại. Tổng đài viên làm việc trên bản che. Họ chỉ thấy số thật khi khách mở yêu cầu hỗ trợ (có ticket) và đang trong ca, đúng điều kiện `co_ticket;trong_ca` của lớp MAT trong ma trận. Số thật hiện qua che động trên màn hình, mỗi lần mở được ghi log.
- Bản `ket-qua/chat_kiem_da_che.csv` có được dán vào trợ lý AI công cộng không? Trả lời theo lớp dữ liệu của bản đã che: Không. Bản này còn họ tên và biển số (`giu`), và token CCCD/STK vẫn là dữ liệu đã giả danh, nên vẫn là dữ liệu cá nhân lớp MAT (như `ho_tro.noi_dung_chat`). Chỉ bản đã che thuộc lớp được phép mới được dán vào trợ lý AI, và MAT không thuộc lớp đó. Muốn dùng trợ lý AI, phải tạo bản riêng với HO_TEN, BIEN_SO, CCCD, STK là `thay` và SDT, THE là `thay` hoặc `xoa`, rồi phân loại lại bản đó trước khi dán.

## Chặng 3 · Ma trận truy cập trên 10 yêu cầu

| Yêu cầu | Kết quả máy in | Nhóm có đồng ý không | Nếu không, nhóm sửa gì trong ma trận |
|---|---|---|---|
| Y01 | CẤP | Đồng ý. Tổng đài cần tên và số điện thoại để gọi lại, có ticket và đang trong ca. | Giữ ma trận. |
| Y02 | TỪ CHỐI | Đồng ý. Gọi lại hành khách không cần số CCCD tài xế. | Giữ ma trận. |
| Y03 | CẤP MỘT PHẦN | Đồng ý. Có thể dùng giá cước tổng hợp. Tọa độ đón chính xác thuộc lớp Hạn chế. | Giữ ma trận. |
| Y04 | CẤP | Đồng ý. Yêu cầu nối bảng được gửi trong ca và chỉ nhận TOKEN. Hai tập phải dùng cùng mã thay thế ổn định cho khóa khách hàng để nối được. | Thêm điều kiện `trong_ca` cho quyền TOKEN ở lớp Hạn chế. |
| Y05 | CẤP | Đồng ý. Marketing nhận token email và đọc cờ đồng ý tiếp thị. Công cụ gửi dùng token để xác định địa chỉ và chỉ gửi cho khách đã đồng ý. | Đổi quyền lớp Mật của marketing sang TOKEN. |
| Y06 | TỪ CHỐI | Đồng ý. Gửi khuyến mãi không cần tọa độ đón chính xác. | Giữ ma trận. |
| Y07 | CẤP | Đồng ý. Nhân viên vận hành cần đối chiếu ảnh và số CCCD để duyệt hồ sơ tài xế, có ticket và đang trong ca. | Giữ ma trận. |
| Y08 | TỪ CHỐI | Đồng ý. Yêu cầu ngoài ca, thiếu ticket và mục đích xếp ca nằm ngoài quyền đọc dữ liệu Hạn chế. | Giữ ma trận. |
| Y09 | TỪ CHỐI | Đồng ý. Có ticket nhưng yêu cầu được gửi ngoài ca. | Giữ ma trận. |
| Y10 | CẤP | Đồng ý. Phân tích kênh chỉ cần doanh thu tổng hợp theo tuần. | Giữ ma trận. |

- Một chỗ cần tách nhiệm vụ (segregation of duties) trong CaseCo: Nhân viên vận hành xử lý ticket và kiểm tra hồ sơ tài xế. Chủ sở hữu dữ liệu hoặc người được ủy quyền phê duyệt quyền truy cập hồ sơ Hạn chế. Nhân viên xử lý ticket không tự duyệt quyền cho mình.

## Chặng 4 · Lịch lưu giữ

| Việc | Tổng số dòng (từ `kiem_luu_giu.py`) |
|---|---:|
| XOA | 136.464.000 |
| AN_DANH | 2.860.000 |
| LUU_TRU_LANH | 0 |
| GIỮ PHÁP LÝ | 1.989.000 |

Chạy `python scripts/kiem_luu_giu.py` ngày 2026-12-03. Còn hạn (GIỮ): 182.735.000 dòng. Nhóm không dùng `LUU_TRU_LANH`: kho lạnh chỉ đổi chỗ lưu, không giảm rủi ro, nên khi hết hạn nhóm chọn xóa hoặc ẩn danh.

- Ba tập có sàn luật vận tải (`chuyen_di`, `du_lieu_gsht`, `hinh_anh_lai_xe`): văn bản, điều, số tháng tối thiểu; và vì sao `diem_gps_tho` không theo sàn GSHT:
  - `chuyen_di`: Nghị định 158/2024/NĐ-CP Điều 18 khoản 2 điểm c, lưu dữ liệu hợp đồng vận tải điện tử tối thiểu 03 năm. Nhóm đặt 36 tháng, hết hạn thì ẩn danh.
  - `du_lieu_gsht`: Thông tư 71/2024/TT-BCA Điều 11 khoản 5, đơn vị kinh doanh vận tải lưu dữ liệu thiết bị giám sát hành trình tối thiểu 01 năm. Nhóm đặt 12 tháng.
  - `hinh_anh_lai_xe`: cùng Điều 11 khoản 5, dữ liệu thiết bị ghi nhận hình ảnh người lái xe tối thiểu 03 tháng. Nhóm đặt 3 tháng để giữ ảnh camera trong cabin ít nhất có thể.
  - `diem_gps_tho` đến từ app tài xế, không phải thiết bị GSHT, nên không thuộc Thông tư 71/2024. Nghĩa vụ lưu đi theo nguồn thu thập, không theo việc dữ liệu cũng là tọa độ. Nhóm đặt 12 tháng theo mục đích điều phối, tính cước và xử lý khiếu nại cước. Vị trí là dữ liệu nhạy cảm (Nghị định 356/2025/NĐ-CP Điều 4 khoản 1 điểm h), và quỹ đạo GPS 5 giây dễ bị nhận diện lại, nên hết hạn thì xóa, không ẩn danh.
- Tập dữ liệu nhóm chưa chắc căn cứ pháp lý, và câu hỏi gửi Pháp chế:
  - Năm tập không có sàn luật: `anh_cccd_tai_xe` 24 tháng, `anh_khuon_mat_tai_xe` 12, `chat_ho_tro` 24, `ghi_am_tong_dai` 12, `diem_gps_tho` 12. Câu hỏi: các thời hạn này có đủ cho thời hiệu khiếu nại, khởi kiện của khách và tài xế không, và đã công bố trong chính sách trước khi thu theo Luật 19/2023/QH15 Điều 16, 17, 20 chưa?
  - GPS app năm 2022 (6.200.000 dòng) và ảnh camera năm 2022 (55.000 dòng) đang bị XOA theo lịch, trong khi `du_lieu_gsht` cùng năm đang giữ vì vụ kiện tai nạn 8/2022. Câu hỏi: hai tập này có cần lệnh giữ pháp lý không?
  - `tai_xe.so_tai_khoan_ngan_hang` thuộc Nghị định 356/2025/NĐ-CP Điều 4 khoản 1 điểm k (nhạy cảm) hay Điều 3 khoản 11 (cơ bản)?
- Vì sao dữ liệu đang giữ pháp lý không được xóa dù đã hết hạn, và ai được gỡ lệnh giữ: dữ liệu đó là chứng cứ cho vụ kiện đang xét xử. Xóa chứng cứ khi đang tranh chấp làm công ty mất khả năng tự bảo vệ và có thể bị coi là cản trở tố tụng, nên lệnh giữ đứng trên lịch xóa. Chỉ người đặt lệnh được gỡ, và gỡ bằng cách ghi ngày `het_hieu_luc`. Lệnh giữ chat, ghi âm và GSHT năm 2022 do Trưởng ban Pháp chế đặt và gỡ khi vụ kiện kết thúc. Lệnh thanh tra thuế năm 2020 do Kế toán trưởng đặt, đã hết hiệu lực ngày 2025-06-30, nên ảnh căn cước năm 2020 quay lại lịch thường và bị xóa. Owner và custodian không tự gỡ lệnh giữ.
- Ai ký lệnh xóa, và bằng chứng xóa lưu ở đâu: owner của tập (chức danh trong `lich-luu-giu.csv`) ký lệnh, sau khi Pháp chế xác nhận không có lệnh giữ. Custodian (Data Engineering) chạy lệnh nhưng không quyết. Bằng chứng là biên bản xóa ghi tập, năm, số dòng, ngày chạy, người ký, người chạy và kết quả `kiem_luu_giu.py` đính kèm, lưu trong kho hồ sơ quản trị dữ liệu do Pháp chế quản lý. Bản sao lưu phải hết hạn theo cùng lịch. Riêng chứng từ kế toán: hội đồng tiêu hủy do Kế toán trưởng lập, có biên bản tiêu hủy.
- Nguồn căn cứ Chặng 4: Claude (trợ lý AI) tra văn bản gốc (Công báo Nghị định 356/2025/NĐ-CP; văn bản hợp nhất Nghị định 158/2024/NĐ-CP trên datafiles.chinhphu.vn; Thông tư 71/2024/TT-BCA; Nghị định 53/2022/NĐ-CP Điều 27 khoản 3 cho `log_dang_nhap`). Nhóm đã đối chiếu và chạy lại trên script.

**Kết luận:** Dữ liệu cá nhân của CaseCo chỉ an toàn khi trả lời được cả ba câu hỏi, không phải khi đã mã hóa hết. Ai được xem: 20 trường đã phân lớp, ma trận mặc định từ chối, có điều kiện ABAC (`co_ticket`, `trong_ca`) cho lớp Hạn chế; 10 yêu cầu ra 5 CẤP, 1 CẤP MỘT PHẦN, 4 TỪ CHỐI, và nhóm đồng ý cả 10. Ở dạng nào: bộ nhận diện đạt F1 0.93 trên tập dev (1.00 cho sáu loại bắt buộc, không báo nhầm). Chat được che theo người nhận trước khi chia sẻ; bản cho tổng đài vẫn là lớp MAT nên không dán vào trợ lý AI công cộng; token chỉ dùng khi cần nối bảng. Bao lâu: lịch lưu giữ xóa hoặc ẩn danh 139.324.000 dòng đã hết hạn, nhưng tôn trọng 1.989.000 dòng đang giữ pháp lý. Điểm yếu nhất: thời hạn của năm tập không có sàn luật vẫn chờ Pháp chế xác nhận, và lệnh giữ của vụ kiện 8/2022 có thể còn thiếu GPS app và camera.
