# Lab 5 · Ai được xem, ở dạng nào, trong bao lâu · Nhóm Zephyrus

> Điền trong giờ. Mỗi ô dấu ba chấm phải được thay bằng nội dung thật trước khi chạy `python3 -m labkit`.
> Ghi đúng kết quả máy in ra; không chạy lại cho tới khi đẹp.

## Chặng 1 · Nhận diện dữ liệu cá nhân trong chat (tập dev)

| Lần chạy | Bộ nhận diện đã có | Precision | Recall | F1 | Báo nhầm đáng chú ý nhất |
|---|---|---:|---:|---:|---|
| Khởi đầu | EMAIL, SDT đơn giản | 1.00 | 0.14 | 0.25 | Không có báo nhầm; vấn đề là bỏ sót 72/84 (SDT có dấu chấm, dấu cách, +84; chưa có CCCD, BIEN_SO, STK, THE, HO_TEN, DIA_CHI) |
| Sau khi sửa | EMAIL, SDT (3 dạng viết + +84), CCCD, BIEN_SO, STK, THE, HO_TEN, DIA_CHI | 1.00 | 1.00 | 1.00 | Không có báo nhầm trên tập dev; mã khiếu nại 12 số, mã giao dịch 16 số, hotline 1900 6868 đều bị loại đúng |

- Bộ nhận diện nào khó nhất, vì sao: HO_TEN. Tên người không có định dạng cố định, regex chỉ dựa được vào từ đứng trước (`Khách`, `tài xế`, `chị`, `Anh`, `tên trên thẻ`, `chủ tài khoản`). Tên không có từ báo trước sẽ bị bỏ sót, và tập kiểm đã chứng minh điều đó (mẫu "tôi là <họ tên>", xem dòng nguồn bên dưới). Công cụ thật như Presidio dùng thêm mô hình ngôn ngữ cho loại này.
- Một báo nhầm nhóm cố ý chấp nhận (và vì sao chấp nhận được): Một số tài khoản 10 chữ số bắt đầu bằng 03, 05, 07, 08 hoặc 09, viết không kèm "STK" hay "tài khoản", sẽ bị nhận là SDT. Nhóm chấp nhận vì giá trị đó vẫn bị che; sai nhãn loại rẻ hơn nhiều so với để lọt một số tài khoản ra ngoài (bỏ sót đắt hơn báo nhầm khi che trước lúc chuyển dữ liệu đi).
- Nguồn của các mẫu regex (`Nhóm` hoặc tên công cụ AI và phần nhóm sửa): Claude (Anthropic) soạn toàn bộ 8 bộ nhận diện dựa trên tập dev. **Công khai:** khi đọc bản che của tập kiểm ở Chặng 2, nhóm thấy 12 tin dạng "tôi là <họ tên>" bị lọt tên (mẫu này không có trong tập dev); nhóm đã thêm ngữ cảnh `tôi là` vào HO_TEN **sau khi xem tập kiểm**, nên kết quả HO_TEN trên tập kiểm có thể cao hơn thực tế. Tập dev không đổi (F1 1.00 trước và sau khi thêm).

## Chặng 2 · Che theo người nhận

Người nhận bản che `ket-qua/chat_kiem_da_che.csv`: nhà khoa học dữ liệu phân tích khiếu nại.

| Loại | Toán tử trong `chinh-sach-che.json` | Người nhận bản đã che | Vì sao chọn toán tử này |
|---|---|---|---|
| SDT | `token` | Nhà khoa học dữ liệu | Cần nối chat với chuyến và đếm khiếu nại theo khách; token tất định giữ được phép nối mà không lộ số |
| CCCD | `thay:<CCCD>` | Nhà khoa học dữ liệu | Phân tích khiếu nại không cần số căn cước; nhãn vẫn cho biết "ở đây có một số căn cước" để đọc hiểu câu |
| STK | `thay:<STK>` | Nhà khoa học dữ liệu | Không có nhu cầu nối hay đếm theo tài khoản ngân hàng; dữ liệu nhạy cảm nên không giữ gì |
| THE | `thay:<THE>` | Nhà khoa học dữ liệu | Không cần số thẻ; giữ 4 số cuối (`che:4`) chỉ có ích cho tổng đài viên đối chiếu với khách, không phải người phân tích |
| HO_TEN | `thay:<HO_TEN>` | Nhà khoa học dữ liệu | Khách đã được nối qua token SDT nên tên không thêm giá trị phân tích; giữ tên làm bản che nhận ra được người |

- Nhà khoa học dữ liệu cần nối chat với chuyến theo khách mà không thấy số điện thoại. Toán tử nào làm được, và vì sao `thay` không làm được: `token`. HMAC-SHA256 có khóa cho cùng một số (sau chuẩn hóa, +84 thành 0) ra cùng một mã `TK_SDT_` kèm 10 ký tự hex, nên nối và đếm theo khách được. `thay` biến mọi số thành cùng một nhãn `<SDT>`, không còn phân biệt được khách này với khách khác, nên không nối được.
- Ai giữ khóa `CASECO_KHOA_TOKEN` (không phải người nhận dữ liệu), và nhân viên tổng đài được thấy số thật trong trường hợp nào: Khóa nằm trong kho bí mật do Giám đốc An ninh thông tin quản lý, không nằm trong repo và không giao cho nhà khoa học dữ liệu; nếu người nhận giữ khóa, họ tự tính token cho một số điện thoại đoán trước và đảo ngược được. Trong lab, nhóm tạo khóa ngẫu nhiên chỉ cho một lần chạy, không ghi ra file. Tổng đài viên mặc định chỉ thấy số đã che (ma trận: MAT là `CHE`, cần ticket và trong ca); cuộc gọi đi qua tổng đài (click-to-call) nên không cần số thật. Chỉ thấy số thật khi có ngoại lệ, ví dụ khách báo đổi số cần xác minh, có ticket, trong ca, trưởng ca duyệt và có ghi log truy cập.
- Bản `ket-qua/chat_kiem_da_che.csv` có được dán vào trợ lý AI công cộng không? Trả lời theo lớp dữ liệu của bản đã che: Không. Bản che vẫn là dữ liệu cá nhân đã giả danh: token ổn định nối được các bản ghi của cùng một người, và người giữ khóa đảo ngược được, nên bản che vẫn ít nhất là lớp MAT, không phải CONG_KHAI. Bản gốc `noi_dung_chat` là HAN_CHE và bộ nhận diện bằng regex vẫn có thể bỏ sót (tập kiểm đã lọt 12 tên trước khi sửa). Dữ liệu lớp MAT không được đưa ra hệ thống bên ngoài công ty như trợ lý AI công cộng.

## Chặng 3 · Ma trận truy cập trên 10 yêu cầu

| Yêu cầu | Kết quả máy in | Nhóm có đồng ý không | Nếu không, nhóm sửa gì trong ma trận |
|---|---|---|---|
| Y01 | CẤP: `ho_ten` và `so_dien_thoai` (MAT) ở dạng **CHE** | Đồng ý | Không sửa. Gọi lại khách chỉ cần số đã che để xác nhận; cuộc gọi đi qua tổng đài |
| Y02 | TỪ CHỐI: `tai_xe.so_cccd` (HAN_CHE), mục đích `goi_lai_khach` không nằm trong danh sách cho phép | Đồng ý | Không sửa. Gọi lại khách không cần căn cước tài xế; danh sách mục đích hẹp của HAN_CHE chặn đúng trường này |
| Y03 | CẤP: `diem_don_vi_do_kinh_do` (HAN_CHE) ở dạng **TONG_HOP**, `gia_cuoc_vnd` (NOI_BO) **DAY_DU** | Đồng ý | Không sửa. Mô hình giá cần vùng và khung giờ, không cần tọa độ từng người |
| Y04 | CẤP: `so_dien_thoai` (MAT) ở dạng **TOKEN**, `lich_su_chuyen` (HAN_CHE) **TONG_HOP** | Đồng ý, có lưu ý | Không sửa. Lưu ý: TONG_HOP chỉ cho số gộp theo khách đã token hóa, không cho từng chuyến; nếu cần từng dòng thì phải chứng minh cách chống nhận diện lại từ GPS trước khi nâng lên TOKEN |
| Y05 | CẤP: `email` (MAT) ở dạng **TOKEN**, `dong_y_tiep_thi` (NOI_BO) **DAY_DU** | Đồng ý, có lưu ý | Không sửa ma trận. Bộ lọc "chỉ khách đã đồng ý tiếp thị" là bảo mật theo hàng, ma trận theo lớp không diễn đạt được; phải đặt ở nền tảng dữ liệu hoặc hệ thống gửi email |
| Y06 | TỪ CHỐI: `diem_don_vi_do_kinh_do` (HAN_CHE) là **KHONG** cho marketing | Đồng ý | Không sửa. Vị trí là dữ liệu nhạy cảm (NĐ 356/2025 Đ4); dùng để nhắm khuyến mãi là mục đích mới khách chưa đồng ý. Nếu cần lập kế hoạch theo khu vực thì là mục đích khác, ở dạng TONG_HOP |
| Y07 | CẤP: `anh_cccd` và `so_cccd` (HAN_CHE) ở dạng **DAY_DU** (có ticket, trong ca) | Đồng ý | Không sửa. Duyệt hồ sơ phải so ảnh và số căn cước thật; che thì không duyệt được |
| Y08 | TỪ CHỐI: `khai_bao_suc_khoe` (HAN_CHE), thiếu điều kiện `co_ticket`, `trong_ca` | Đồng ý | Không sửa quyền. Xếp ca chỉ cần biết "đủ điều kiện lái hôm nay: có/không"; đề xuất thêm trường suy diễn `du_dieu_kien_lai` xếp lớp NOI_BO thay vì mở dữ liệu sức khỏe |
| Y09 | TỪ CHỐI: `ho_tro.noi_dung_chat` (HAN_CHE), thiếu điều kiện `trong_ca` | Đồng ý | Không sửa. Tra cứu chat ngoài ca, dù có ticket, là dấu hiệu nghi ngờ truy cập trái phép; ticket chuyển cho người đang trực |
| Y10 | CẤP: `doanh_thu_theo_kenh_tuan` (NOI_BO) ở dạng **DAY_DU** | Đồng ý | Không sửa. Số tổng hợp theo kênh, không gắn với cá nhân |

- Một chỗ cần tách nhiệm vụ (segregation of duties) trong CaseCo: Người duyệt hồ sơ tài xế (Vận hành tài xế) không được đồng thời là người sửa số tài khoản ngân hàng nhận thu nhập của tài xế; nếu một người làm cả hai, họ có thể duyệt một tài xế giả rồi chuyển thu nhập về tài khoản của mình. Tương tự, người giữ khóa token (An ninh thông tin) phải khác người nhận dữ liệu đã token hóa (Khoa học dữ liệu).

## Chặng 4 · Lịch lưu giữ

| Việc | Tổng số dòng (từ `kiem_luu_giu.py`) |
|---|---:|
| XOA | 138.405.000 |
| AN_DANH | 1.798.000 |
| LUU_TRU_LANH | 0 |
| GIỮ PHÁP LÝ | 1.989.000 |

- Ba tập có sàn luật vận tải (`chuyen_di`, `du_lieu_gsht`, `hinh_anh_lai_xe`): văn bản, điều, số tháng tối thiểu; và vì sao `diem_gps_tho` không theo sàn GSHT: `chuyen_di`: NĐ 158/2024/NĐ-CP Điều 18 khoản 2 điểm c, lưu dữ liệu hợp đồng điện tử tối thiểu 03 năm, nhóm đặt 36 tháng rồi ẩn danh. `du_lieu_gsht`: TT 71/2024/TT-BCA Điều 11 khoản 5, tối thiểu 01 năm, nhóm đặt 12 tháng. `hinh_anh_lai_xe`: cùng khoản, tối thiểu 03 tháng, nhóm đặt 3 tháng. (Số liệu TT 71/2024 nhóm mới đọc qua bài tóm tắt, chưa đối chiếu nguyên văn; NĐ 158/2024 đã được NĐ 218/2026 sửa đổi, cần xác nhận sàn 03 năm còn hiệu lực.) Ngoài ba tập vận tải, `log_dang_nhap` cũng có sàn: NĐ 53/2022/NĐ-CP Điều 27 khoản 3, nhật ký hệ thống phục vụ điều tra vi phạm an ninh mạng lưu tối thiểu 12 tháng, nhóm đặt 12 tháng. `diem_gps_tho` đến từ app tài xế, không phải thiết bị giám sát hành trình, nên không thuộc phạm vi TT 71/2024; hạn do công ty đặt theo mục đích tính cước và đối soát (12 tháng).
- Tập dữ liệu nhóm chưa chắc căn cứ pháp lý, và câu hỏi gửi Pháp chế: `log_dang_nhap`. Câu hỏi: "Sàn 12 tháng của NĐ 53/2022/NĐ-CP Điều 27 khoản 3 hướng dẫn Luật An ninh mạng 2018; Luật An ninh mạng 116/2025/QH15 có hiệu lực từ 01/7/2026. Nghị định 53/2022 còn áp dụng cho CaseCo không, hay đã có văn bản hướng dẫn mới với thời hạn khác?"
- Vì sao dữ liệu đang giữ pháp lý không được xóa dù đã hết hạn, và ai được gỡ lệnh giữ: Dữ liệu năm 2022 của `chat_ho_tro`, `ghi_am_tong_dai`, `du_lieu_gsht` là chứng cứ trong vụ kiện tai nạn tháng 8/2022 đang xét xử; xóa chứng cứ khi đang có tranh chấp là hủy chứng cứ, gây bất lợi pháp lý cho CaseCo. Lệnh giữ đứng trên lịch lưu giữ. Chỉ người ra lệnh giữ, Trưởng ban Pháp chế, được gỡ khi vụ kiện kết thúc; sau đó lịch bình thường chạy lại (như `anh_cccd_tai_xe` 2020, lệnh giữ thanh tra thuế hết hiệu lực 30/6/2025 nên nay bị xóa).
- Ai ký lệnh xóa, và bằng chứng xóa lưu ở đâu: Owner của từng tập (cột `owner` trong `lich-luu-giu.csv`, ví dụ Trưởng khối Tài chính cho chứng từ, Trưởng khối Vận hành cho chuyến đi) ký lệnh xóa, sau khi Pháp chế xác nhận không có lệnh giữ. Biên bản tiêu hủy (tập, năm, số dòng, phương pháp xóa, người ký, ngày) lưu trong nhật ký kiểm toán chỉ ghi thêm, do bộ phận Pháp chế quản lý; biên bản không chứa dữ liệu cá nhân đã xóa.

**Kết luận:** CaseCo trả lời câu hỏi "ai được xem, ở dạng nào, trong bao lâu" bằng ba lớp: phân loại 20 trường quyết định mức bảo vệ; ma trận truy cập mặc định từ chối và cấp quyền thấp nhất đủ làm việc (CHE cho tổng đài, TOKEN và TONG_HOP cho phân tích, DAY_DU chỉ khi duyệt hồ sơ, có ticket và trong ca); lịch lưu giữ theo sàn luật hoặc theo mục đích và luôn nhường lệnh giữ pháp lý. Điểm yếu lớn nhất là nhận diện PII bằng regex: đạt 1.00 trên tập dev nhưng vẫn lọt tên ở tập kiểm, nên bản che phải được người đọc kiểm tra và không bao giờ được coi là dữ liệu ẩn danh.
