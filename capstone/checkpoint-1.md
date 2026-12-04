# Checkpoint 1 · Data Governance Charter · Nhóm Zephyrus

> Phiếu tự kiểm trước khi nộp Checkpoint 1 (20% điểm khóa học). Mỗi dòng: đường dẫn tới bằng chứng trong fork của nhóm
> (fork Ngày 2, 3, 4 hoặc 5) và một câu nhóm tự đánh giá. Không còn ô trống trước khi chạy `python3 -m labkit --checkpoint-1`.

| Phần | Bằng chứng (đường dẫn) | Nhóm tự đánh giá (một câu) |
|---|---|---|
| Vai trò và RACI (Ngày 2) | Fork Ngày 2: `ngay-02/lab-hoi-dong.md` (mục "RACI 5 quyết định"); chép vào [capstone/van-hanh/charter-v0.md](van-hanh/charter-v0.md) mục Vai trò | Cả 5 quyết định có đúng một A là chức danh nghiệp vụ, nhưng RACI chưa có quyết định nào về dữ liệu tài xế. |
| Glossary và catalog (Ngày 3) | Fork Ngày 3: `capstone/catalog/README.md`, `capstone/thuat-ngu.md`; chép vào charter mục Glossary & catalog | Catalog có owner cho 11/11 bộ dữ liệu, nhưng số mô tả đã được steward duyệt thật là 0/11, nên baseline "đủ cả ba" thật là 0/11. |
| Quy tắc chất lượng, SLA, lineage cột (Ngày 4) | Fork Ngày 4: `capstone/chat-luong/quy-tac-cde.md`, `sla.csv`, `lineage-cot.md`, `hop-dong-chat-luong.md`; chép vào charter mục Lineage và chất lượng dữ liệu | 13 quy tắc phủ 10 CDE với SLA 12/24/48 giờ và ví dụ 1-10-100 từ sự cố HK02 thật trong dữ liệu. |
| Phân loại trường (Ngày 5) | ngay-05/phan-loai-truong.csv | 20 trường có lớp, loại dữ liệu cá nhân và điều khoản NĐ 356/2025; owner đã sửa để khớp RACI, catalog và owners.md. |
| Ma trận truy cập (Ngày 5) | ngay-05/ma-tran-truy-cap.csv | Mặc định từ chối, mọi dòng HAN_CHE có quyền đều có điều kiện ABAC, và nhóm bảo vệ được cả 10 quyết định trong `ngay-05/lab-5.md`. |
| Lịch lưu giữ (Ngày 5) | ngay-05/lich-luu-giu.csv | 10 tập có thời hạn, căn cứ, việc khi hết hạn và owner; tôn trọng lệnh giữ pháp lý, nhưng sàn TT 71/2024 mới đọc qua bài tóm tắt. |

## Soát chéo owner

Cùng một CDE phải có cùng owner ở mọi nơi. Ghi owner nhóm dùng cho ba CDE ở từng file.

| CDE | RACI (Ngày 2) | Catalog (Ngày 3) | owners.md (Ngày 4) | phan-loai-truong.csv (Ngày 5) | Khớp? |
|---|---|---|---|---|---|
| gia_cuoc_vnd | Trưởng khối Vận hành (A của "Đổi hệ số cước theo tuyến") | Trưởng khối Vận hành (bảng `chuyen_di`) | Trưởng khối Vận hành | Trưởng khối Vận hành | Có (Ngày 5 đã sửa từ "Giám đốc Vận hành") |
| trang_thai | Không có quyết định riêng | Trưởng khối Vận hành (bảng `chuyen_di`) | Trưởng khối Vận hành | Không thuộc 20 trường của Ngày 5 | Có ở hai file có ghi; RACI và phân loại không nhắc tới |
| tai_xe_id / hồ sơ tài xế | Không có quyết định riêng | Trưởng nhóm Quản lý tài xế (`tai_xe_ho_so`) | Trưởng khối Vận hành (`chuyen_di.tai_xe_id`) | Trưởng nhóm Quản lý tài xế (bảng `tai_xe`) | Một phần: khóa `tai_xe_id` trong bảng chuyến thuộc Trưởng khối Vận hành, hồ sơ tài xế thuộc Trưởng nhóm Quản lý tài xế; ranh giới này chưa được ghi thành quyết định trong RACI |

## Điểm yếu nhất nhóm tự thấy

Owner chỉ khớp giữa năm file sau khi nhóm sửa ở Ngày 5, và vẫn còn hai chỗ hở: RACI Ngày 2 không có quyết định nào về dữ liệu tài xế, và dữ liệu hành khách được ghi owner là Giám đốc Trải nghiệm khách hàng ở Ngày 5 trong khi RACI giao quyết định dùng số điện thoại hành khách cho Trưởng khối Vận hành. Ngoài ra, bộ nhận diện dữ liệu cá nhân bằng regex đạt 1.00 trên tập dev nhưng đã lọt 12 tên ở tập kiểm trước khi sửa, nên bản che chưa đủ tin cậy để giao ra ngoài mà không có người đọc lại.

**Cách sửa:**

1. Hội đồng Dữ liệu thêm vào RACI một quyết định về dữ liệu tài xế (ví dụ "Duyệt hoặc thu hồi hồ sơ tài xế"), A là Trưởng nhóm Quản lý tài xế, và ghi rõ ranh giới: khóa `tai_xe_id` trong bảng chuyến thuộc Trưởng khối Vận hành, hồ sơ tài xế thuộc Trưởng nhóm Quản lý tài xế.
2. Hội đồng Dữ liệu chốt một owner cho dữ liệu hành khách. Nếu giữ Trưởng khối Vận hành theo RACI thì sửa cột `owner` của 5 trường `hanh_khach` trong `ngay-05/phan-loai-truong.csv`; nếu giao Giám đốc Trải nghiệm khách hàng thì sửa chữ A của quyết định SMS trong RACI. Sau đó chạy lại bảng soát chéo owner.
3. Mọi bản che trước khi giao ra ngoài phải được steward đọc mẫu ít nhất 20 dòng; bộ nhận diện được thử trên một tập mới mỗi quý, không chỉ trên tập dev đã dùng để viết regex.
