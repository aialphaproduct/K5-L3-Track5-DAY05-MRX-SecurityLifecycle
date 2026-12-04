# TEAM · Track 5 · Day 05

- **Tên nhóm** MRX
- **Lớp** K5-L3 · AI20K Track 5
- **Nhóm chấm chéo Checkpoint 1 của chúng tôi** Chưa có

## Thành viên

| STT | Tên GitHub | Họ và tên | MSSV | Phân công Lab 5 | Phân công Checkpoint 1 |
|---:|---|---|---|---|---|
| 1 | @aialphaproduct |Lưu Thanh Mỹ |2A202603532| A · Bộ nhận diện (nhan-dien.json) và chính sách che (chinh-sach-che.json). Đóng issue #6, #7, #8, #9 qua PR #1, #2, #3, #15. F1 trên tập dev đạt 0.97, 0 báo nhầm. | Chưa chốt |
| 2 | @hann1holic | Lê Huy Anh | 2A202603786| B · Ma trận truy cập và Chặng 3 (commits 48b55e7, b9323dd), siết quyền tối thiểu theo issue #10 (PR #13), điền TEAM.md theo issue #12 (PR #14). | Chưa chốt |
| 3 | @dungtran16042003-afk |Nguyễn Tấn Dũng | 2A202603734| C · Phân loại 20 trường và lịch lưu giữ 10 tập (commit 513cb3c), Chặng 4 (commit 1e1b769), xuất bản chat đã che và tổng hợp Chặng 1–2 (commit 34015b0, PR #5), review PR #15. | Chưa chốt |

Phân công và vai ở trên khớp với các commit, issue và pull request thật của từng thành viên trong repo.

## Vai trong ba chu trình và Lab 5

**Người gõ** sửa tệp, **Người đọc** đọc yêu cầu và đối chiếu hướng dẫn, **Người chạy** chạy script và ghi kết quả. Nhóm đổi vai sau mỗi chu trình.

| Phần | Người gõ | Người đọc | Người chạy |
|---|---|---|---|
| Chu trình 1 · nhận diện và che | A (@aialphaproduct) — nhan-dien.json, chinh-sach-che.json | C — đối chiếu hướng dẫn, ghi Chặng 1–2 | A — quet_pii.py, xuất chat_kiem_da_che.csv |
| Chu trình 2 · truy cập | B — ma-tran-truy-cap.csv | A — đối chiếu 10 yêu cầu Y01–Y10 | B — kiem_truy_cap.py |
| Chu trình 3 · lưu giữ | C — phan-loai-truong.csv, lich-luu-giu.csv | B — đối chiếu căn cứ pháp lý | C — kiem_luu_giu.py |
| Lab 5 (tổng hợp) | C — lab-5.md Chặng 1–2 | B — kiểm lại số liệu cuối | A — chạy lại toàn bộ script trước khi nộp |

## INDIVIDUAL

### @aialphaproduct

- **Việc đã làm** Thêm bộ nhận diện cho 5 loại mới (CCCD, STK, THE, BIEN_SO, HO_TEN) trong PR #1; viết chính sách che cho 5 loại đó trong PR #2; cải tiến regex nâng F1 từ 0.71 lên 0.93 trong PR #3. Sau đó đóng trọn 4 issue #6, #7, #8, #9 trong PR #15: thêm dạng số điện thoại 3-3-4/gạch/`+84`, thẻ Visa/Mastercard, biển số seri 2 chữ, CCCD có dấu cách, chặn từ xưng hô nuốt tên; đổi CCCD, STK, HO_TEN, BIEN_SO từ `token`/`giu` sang `thay:<NHÃN>`. F1 trên tập dev đạt 0.97, precision 1.00, 7 loại nhóm làm đều 1.00.
- **Điều học được** Dãy số có thể khớp nhiều loại dữ liệu. Ngữ cảnh, quy tắc loại trừ và biến thể không dấu giúp giảm nhầm giữa số điện thoại, số tài khoản, số hóa đơn. Toán tử che phải chọn theo người nhận: thay nhãn cho bản chia sẻ nội bộ, che 4 số cuối khi cần gọi lại.

### @hann1holic

- **Việc đã làm** Điền ma trận truy cập cho 4 vai trò × 4 lớp (commit 48b55e7), chạy kiểm tra 10 yêu cầu Y01–Y10 và ghi kết quả Chặng 3 (commit b9323dd). Mở PR #13 siết quyền theo issue #10: bỏ quyền `DAY_DU` của marketing trên lớp MAT, thêm điều kiện cho nhà khoa học dữ liệu. Mở PR #14 điền TEAM.md theo issue #12.
- **Điều học được** Một quyền cấp theo lớp có thể mở rộng đến cả các trường không cần cho công việc. Giới hạn dữ liệu ở dạng thay nhãn và ràng buộc theo điều kiện (`co_ticket`, `trong_ca`) giúp thu hẹp quyền về đúng tối thiểu.

### @dungtran16042003-afk

- **Việc đã làm** Phân loại 20 trường và lập lịch lưu giữ cho 10 tập dữ liệu (commit 513cb3c). Chạy kiểm tra lịch, ghi kết quả và trả lời 4 câu hỏi Chặng 4 (commit 1e1b769). Xuất bản chat đã che, điền Chặng 1–2 của lab-5.md và mở PR #5 (đã merge). Review PR #15: chỉ ra `lab-5.md` mâu thuẫn code, kiểm lại sau commit 354af78 và approve.
- **Điều học được** Khi dữ liệu hết hạn, cần kiểm tra lệnh giữ pháp lý trước khi thực hiện hành động trong lịch lưu giữ. File báo cáo phải cập nhật theo cùng commit với cấu hình, nếu không sẽ mô tả bản cũ.
