# Lab 5 · Ai được xem, ở dạng nào, trong bao lâu · Nhóm …

> Điền trong giờ. Mỗi ô "…" phải được thay bằng nội dung thật trước khi chạy `python3 -m labkit`.
> Ghi đúng kết quả máy in ra; không chạy lại cho tới khi đẹp.

## Chặng 1 · Nhận diện dữ liệu cá nhân trong chat (tập dev)

| Lần chạy | Bộ nhận diện đã có | Precision | Recall | F1 | Báo nhầm đáng chú ý nhất |
|---|---|---:|---:|---:|---|
| Khởi đầu | EMAIL, SDT đơn giản | … | … | … | … |
| Sau khi sửa | … | … | … | … | … |

- Bộ nhận diện nào khó nhất, vì sao: …
- Một báo nhầm nhóm cố ý chấp nhận (và vì sao chấp nhận được): …
- Nguồn của các mẫu regex (`Nhóm` hoặc tên công cụ AI và phần nhóm sửa): …

## Chặng 2 · Che theo người nhận

| Loại | Toán tử trong `chinh-sach-che.json` | Người nhận bản đã che | Vì sao chọn toán tử này |
|---|---|---|---|
| SDT | … | … | … |
| CCCD | … | … | … |
| STK | … | … | … |
| THE | … | … | … |
| HO_TEN | … | … | … |

- Nhà khoa học dữ liệu cần nối chat với chuyến theo khách mà không thấy số điện thoại. Toán tử nào làm được, và vì sao `thay` không làm được: …
- Ai giữ khóa `CASECO_KHOA_TOKEN` (không phải người nhận dữ liệu), và nhân viên tổng đài được thấy số thật trong trường hợp nào: …
- Bản `ket-qua/chat_kiem_da_che.csv` có được dán vào trợ lý AI công cộng không? Trả lời theo lớp dữ liệu của bản đã che: …

## Chặng 3 · Ma trận truy cập trên 10 yêu cầu

| Yêu cầu | Kết quả máy in | Nhóm có đồng ý không | Nếu không, nhóm sửa gì trong ma trận |
|---|---|---|---|
| Y01 | CẤP | Đồng ý. Tổng đài cần tên và số điện thoại để gọi lại, có ticket và đang trong ca. | Giữ ma trận. |
| Y02 | TỪ CHỐI | Đồng ý. Gọi lại hành khách không cần số CCCD tài xế. | Giữ ma trận. |
| Y03 | CẤP MỘT PHẦN | Đồng ý. Có thể dùng giá cước tổng hợp. Tọa độ đón chính xác thuộc lớp Hạn chế. | Giữ ma trận. |
| Y04 | CẤP | Đồng ý với quyền TOKEN. Khi triển khai, hai tập phải dùng cùng mã thay thế ổn định cho khóa khách hàng để nối được. | Giữ ma trận. |
| Y05 | CẤP | Đồng ý với mục đích gửi khuyến mãi nếu quy trình gửi lọc những khách đã đồng ý tiếp thị. Ma trận kiểm quyền đọc email và cờ đồng ý. | Giữ ma trận. Kiểm tra cờ ở bước gửi. |
| Y06 | TỪ CHỐI | Đồng ý. Gửi khuyến mãi không cần tọa độ đón chính xác. | Giữ ma trận. |
| Y07 | CẤP | Đồng ý. Nhân viên vận hành cần đối chiếu ảnh và số CCCD để duyệt hồ sơ tài xế, có ticket và đang trong ca. | Giữ ma trận. |
| Y08 | TỪ CHỐI | Đồng ý. Yêu cầu ngoài ca, thiếu ticket và mục đích xếp ca nằm ngoài quyền đọc dữ liệu Hạn chế. | Giữ ma trận. |
| Y09 | TỪ CHỐI | Đồng ý. Có ticket nhưng yêu cầu được gửi ngoài ca. | Giữ ma trận. |
| Y10 | CẤP | Đồng ý. Phân tích kênh chỉ cần doanh thu tổng hợp theo tuần. | Giữ ma trận. |

- Một chỗ cần tách nhiệm vụ (segregation of duties) trong CaseCo: Nhân viên vận hành xử lý ticket và kiểm tra hồ sơ tài xế. Chủ sở hữu dữ liệu hoặc người được ủy quyền phê duyệt quyền truy cập hồ sơ Hạn chế. Nhân viên xử lý ticket không tự duyệt quyền cho mình.

## Chặng 4 · Lịch lưu giữ

| Việc | Tổng số dòng (từ `kiem_luu_giu.py`) |
|---|---:|
| XOA | … |
| AN_DANH | … |
| LUU_TRU_LANH | … |
| GIỮ PHÁP LÝ | … |

- Ba tập có sàn luật vận tải (`chuyen_di`, `du_lieu_gsht`, `hinh_anh_lai_xe`): văn bản, điều, số tháng tối thiểu; và vì sao `diem_gps_tho` không theo sàn GSHT: …
- Tập dữ liệu nhóm chưa chắc căn cứ pháp lý, và câu hỏi gửi Pháp chế: …
- Vì sao dữ liệu đang giữ pháp lý không được xóa dù đã hết hạn, và ai được gỡ lệnh giữ: …
- Ai ký lệnh xóa, và bằng chứng xóa lưu ở đâu: …

**Kết luận:** …
