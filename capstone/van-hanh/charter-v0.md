# Charter quản trị dữ liệu CaseCo · v0 · Nhóm Zephyrus

> Charter này lớn dần qua 13 ngày. **Checkpoint 1 (Ngày 5)** chấm bốn mục: Vai trò (RACI Ngày 2), Glossary & catalog (Ngày 3), Lineage và chất lượng dữ liệu (Ngày 4), Phân loại, truy cập và vòng đời (Ngày 5). Chép ba mục đầu từ fork của các ngày trước. Các mục khác để nguyên dòng "Điền ở Ngày …".

## Phạm vi và mục tiêu

Điền ở Ngày 12.

## Vai trò

Chép từ fork Ngày 2 (`ngay-02/lab-hoi-dong.md`, mục "RACI 5 quyết định"). Mỗi quyết định có đúng một A, và A là chức danh.

| Quyết định | TGĐ | CT HĐ | TK VH | TK TC | MKT | Steward | DPO | DE |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| Đổi hệ số cước theo tuyến | I | C | A | C | R | C | | R |
| Đổi đơn vị tiền hoặc cách tổng hợp doanh thu theo kênh | I | C | C | A | C | C | | R |
| Dùng số điện thoại hành khách cho SMS khuyến mãi | I | C | A | | R | C | C | R |
| Chia sẻ dữ liệu chuyến đi cho đối tác bên ngoài | I | A | C | C | R | C | C | R |
| Mua công cụ catalog 2 tỷ đồng mỗi năm | A | C | C | C | | | | R |

TGĐ tổng giám đốc · CT HĐ chủ tịch hội đồng dữ liệu · TK VH, TK TC trưởng khối Vận hành, Tài chính · MKT trưởng Marketing · Steward steward của mảng · DPO cán bộ bảo vệ dữ liệu cá nhân · DE trưởng Data Engineering (custodian, không làm owner).

Owner theo mảng dữ liệu, thống nhất ở RACI, catalog Ngày 3, `owners.md` Ngày 4 và phân loại Ngày 5: dữ liệu chuyến đi là Trưởng khối Vận hành; dữ liệu thanh toán và doanh thu là Trưởng khối Tài chính; hồ sơ tài xế là Trưởng nhóm Quản lý tài xế.

## Glossary & catalog

- Ai sở hữu chương trình catalog (chức danh): Chủ tịch Hội đồng Dữ liệu.
- Baseline độ phủ "đủ cả ba" (owner, mô tả đã duyệt, dữ liệu cá nhân) trên các dòng catalog, ngày đo (lấy từ `python3 -m labkit`): `python3 -m labkit` ngày 2026-12-02 báo owner 11/11 · mô tả đã duyệt 11/11 · dữ liệu cá nhân 11/11 · đủ cả ba 11/11. Tuy nhiên nhãn `[AI, chưa duyệt]` đã bị gỡ khi chưa có người duyệt, nên số thật là mô tả đã duyệt 0/11, đủ cả ba 0/11.
- Mục tiêu sau 90 ngày (số, hạn và một chỉ số chất lượng đi kèm): đủ cả ba 11/11, mọi mô tả được steward của bộ dữ liệu đó duyệt thật, hạn 2027-03-02. Chỉ số chất lượng: mỗi tháng steward kiểm ngẫu nhiên 3 mô tả so với SQL, mục tiêu 0 mô tả sai.
- Quy tắc mô tả do AI viết: bản nháp AI mở đầu bằng `[AI, chưa duyệt]`. Chỉ steward của bộ dữ liệu đó được gỡ nhãn, sau khi kiểm mô tả với SQL hoặc hệ thống nguồn; commit gỡ nhãn ghi tên steward đã duyệt.
- Luồng duyệt thuật ngữ (ai đề xuất, ai duyệt, trạng thái nào): steward của mảng dữ liệu đề xuất (trạng thái Nháp). Thuật ngữ chỉ một khối dùng do trưởng khối đó duyệt; thuật ngữ nhiều khối dùng do Chủ tịch Hội đồng Dữ liệu duyệt (trạng thái Đã duyệt). Phiên bản bị thay chuyển sang Ngừng dùng.
- Nhịp rà lại catalog và glossary: hằng tháng steward kiểm ngẫu nhiên 3 mô tả; hằng quý các owner và Chủ tịch Hội đồng Dữ liệu rà toàn bộ catalog và glossary; mỗi khi một bước trong `du-lieu/sql/` hoặc hệ thống nguồn thay đổi, steward cập nhật dòng catalog và lineage trước khi thay đổi có hiệu lực.
- Chỉ số này có thể bị "làm đẹp" thế nào, và nhóm chặn bằng cách nào: (1) gỡ nhãn `[AI, chưa duyệt]` mà không duyệt (đã xảy ra ngày 2026-12-02): chặn bằng quy tắc chỉ steward gỡ nhãn và commit ghi tên người duyệt, cộng với kiểm ngẫu nhiên hằng tháng; nhãn bị gỡ mà không ghi người duyệt thì tính là chưa duyệt. (2) bỏ hoặc không thêm các dòng khó để thu nhỏ mẫu số: chặn bằng việc cố định tổng số dòng theo mọi bộ dữ liệu trong lineage (labkit đã bắt mỗi bộ dữ liệu trong sơ đồ lineage phải có một dòng catalog), và buổi rà hằng quý kiểm không thiếu bộ dữ liệu nào.

## Lineage và chất lượng dữ liệu

Chép từ fork Ngày 4; các đường dẫn `capstone/chat-luong/` và `capstone/skills/` nằm trong fork Ngày 4.

- **Owner chương trình chất lượng dữ liệu (chức danh):** Trưởng khối Tài chính (chịu trách nhiệm tổng thể chương trình chất lượng dữ liệu doanh thu, phối hợp cùng Trưởng khối Vận hành là owner các CDE bảng `chuyen_di` theo `capstone/skills/caseco-dq-rule/references/owners.md`).
- **CDE trọng yếu và số quy tắc của mỗi CDE:** Tổng cộng 13 quy tắc phủ đủ 6 chiều trong `capstone/chat-luong/quy-tac-cde.md` và `capstone/chat-luong/dq_rules.sql`: `chuyen_di.gia_cuoc_vnd` (2: DQ-R01, DQ-R02), `chuyen_di.trang_thai` (2: DQ-R03, DQ-R04), `chuyen_di.tai_xe_id` (2: DQ-R05, DQ-R06), `chuyen_di.kenh` (1: DQ-R07), `chuyen_di.chuyen_id` (1: DQ-R08), `chuyen_di.ghi_nhan_luc` (1: DQ-R09), `chuyen_di.ket_thuc_luc` (1: DQ-R10), `thanh_toan.don_vi` (1: DQ-R11), `thanh_toan.so_tien` (1: DQ-R12), `thanh_toan.chuyen_id` (1: DQ-R13).
- **Mức sự cố 1/2/3 và SLA khoanh vùng:** Theo `capstone/chat-luong/sla.csv` và bảng mức độ trong `caseco-dq-incident`: Mức 1 (lỗi tác động trực tiếp quyết định tiền hoặc con người như doanh thu báo cáo, thưởng tài xế) — SLA khoanh vùng **12 giờ**; Mức 2 (lỗi tác động dashboard và báo cáo làm lệch ít) — SLA **24 giờ**; Mức 3 (lỗi ở dòng/cột ít báo cáo dùng) — SLA **48 giờ**.
- **Quy tắc nào chặn pipeline, quy tắc nào chỉ cảnh báo, và vì sao:** 4 quy tắc **chặn** (`DQ-R01`, `DQ-R02`, `DQ-R11`, `DQ-R12`) vì sai đơn vị (`nghin_VND`), giá âm/giá 0 không có mã `FREE100` hay lệch tiền thu làm sai trực tiếp báo cáo doanh thu `doanh_thu_theo_kenh` và đối soát tài chính; 7 quy tắc **cách ly** (`DQ-R03`, `DQ-R05`, `DQ-R06`, `DQ-R07`, `DQ-R08`, `DQ-R10`, `DQ-R13`) để giữ dòng sạch chạy tiếp trong khi cô lập bản ghi lỗi cho owner xử lý; 2 quy tắc **cảnh báo** (`DQ-R04`, `DQ-R09`) vì độ trễ ghi nhận hoặc thiếu trường phụ có thể sửa bồi hoàn sau mà không cần làm dừng toàn bộ pipeline hằng ngày.
- **Lineage cột và thay đổi nguồn nguy hiểm nhất:** Chi tiết tại `capstone/chat-luong/lineage-cot.md`. Thay đổi nguồn nguy hiểm nhất là hệ thống thanh toán/đối tác đổi đơn vị `thanh_toan.so_tien` từ `VND` sang `nghin_VND` (vẫn là kiểu `INTEGER` nên kiểm schema vẫn xanh, chảy thẳng qua `02_stg_thanh_toan.sql` vào `doanh_thu_theo_kenh.doanh_thu_vnd`) và thay đổi cách ghi `chuyen_di.trang_thai` (đi qua cạnh INDIRECT `FILTER` ở `01_stg_chuyen_di.sql`, làm rơi chuyến khỏi doanh thu nhưng vẫn vào `04_dac_trung_tai_xe.sql`, gây lệch huấn luyện–lúc chạy).
- **Hợp đồng với bên cung cấp: số ngày báo trước khi đổi kiểu hoặc đơn vị:** Theo `capstone/chat-luong/hop-dong-chat-luong.md`, bên cung cấp phải báo trước ít nhất **7 ngày** trước khi thay đổi kiểu dữ liệu, đơn vị hoặc tập giá trị hợp lệ của 6 cột cam kết.
- **Chi phí một lỗi theo quy tắc 1-10-100 (phòng ngừa, sửa, để lọt):** Ví dụ lỗi đối tác `HK02` gửi `don_vi = 'nghin_VND'` ở tuần 48 (`DQ-1`): **mức 1 (phòng ngừa ~1 triệu VND)** — thiết lập quy tắc chặn `don_vi <> 'VND'` (`DQ-R11`) ngay cổng tiếp nhận trước `02_stg_thanh_toan.sql`; **mức 10 (sửa sau khi vào kho ~10 triệu VND)** — tốn công khoanh vùng, đối soát hồi tố 15 giao dịch với `HK02`, chạy lại pipeline và cập nhật báo cáo; **mức 100 (để lọt tới quyết định ~100 triệu VND)** — báo cáo doanh thu kênh đối tác bị hụt sai lệch, Giám đốc Kinh doanh cắt giảm ngân sách/ưu đãi nhầm kênh đối tác hoặc tranh chấp công nợ với `HK02`.
- **Kết quả do trợ lý AI nháp được duyệt thế nào (skill `caseco-dq-rule`, `caseco-dq-incident`):** Mọi quy tắc, ngưỡng và cách sửa do AI nháp đều phải gắn nhãn "đề xuất" và không mặc định ngưỡng 100%; Steward kiểm tra hình thức, SQL và ngoại lệ (`FREE100`, chuyến `huy`), còn Owner nghiệp vụ tương ứng trong `owners.md` là người duyệt cuối trước khi đưa vào `quy-tac-cde.md`, `dq_rules.sql`, `sla.csv` hoặc đóng sự cố trong `nhat-ky-su-co.md`.
- **Nhịp rà quy tắc và ngưỡng:** Rà định kỳ **hằng tháng** (và đột xuất sau mỗi sự cố Mức 1 hoặc khi đối tác báo thay đổi hợp đồng trước 7 ngày) bởi Steward dữ liệu và Owner nghiệp vụ để điều chỉnh ngưỡng, cập nhật danh sách mã khuyến mãi miễn phí hợp lệ và loại bỏ quy tắc gây báo động giả.

## Phân loại, truy cập và vòng đời

- **Bốn lớp dữ liệu của CaseCo và quy tắc xử lý tối thiểu của mỗi lớp (lưu, truyền, chia sẻ, dán vào công cụ AI):** `CONG_KHAI` (bảng giá công bố): không hạn chế, được dán vào công cụ AI. `NOI_BO` (giá cước, điểm đánh giá, doanh thu theo kênh): lưu trong hệ thống công ty, truyền qua TLS, chỉ chia sẻ trong công ty, chỉ dùng công cụ AI doanh nghiệp đã duyệt. `MAT` (họ tên, số điện thoại, email, biển số): mã hóa khi lưu và khi truyền, chia sẻ theo cần-biết ở dạng che hoặc token, ra ngoài công ty phải có hợp đồng xử lý dữ liệu, không dán vào công cụ AI công cộng. `HAN_CHE` (vị trí, lịch sử chuyến, căn cước, sinh trắc học, sức khỏe, tài khoản ngân hàng, nội dung chat): mã hóa khi lưu với khóa quản lý riêng, chỉ truy cập khi có ticket và trong ca, mọi lượt truy cập được ghi log, không chia sẻ ra ngoài nếu Hội đồng Dữ liệu chưa duyệt và chưa có căn cứ pháp lý, không bao giờ đưa vào công cụ AI.
- **Cách lớp nội bộ khớp với phân loại pháp lý (dữ liệu cá nhân cơ bản, nhạy cảm; dữ liệu quan trọng, cốt lõi):** Dữ liệu cá nhân cơ bản (NĐ 356/2025 Điều 3) xếp ít nhất `MAT`; dữ liệu cá nhân nhạy cảm (NĐ 356/2025 Điều 4: vị trí, sinh trắc học, sức khỏe, tài khoản ngân hàng) và giấy tờ định danh xếp `HAN_CHE`; dữ liệu không phải dữ liệu cá nhân xếp `NOI_BO` hoặc `CONG_KHAI`. Chưa trường nào được xếp dữ liệu quan trọng hay cốt lõi theo Luật Dữ liệu 2024; tập GPS và lịch sử chuyến ở quy mô toàn quốc có thể thuộc dữ liệu quan trọng, đã đưa vào câu hỏi gửi Pháp chế. Chi tiết 20 trường: [ngay-05/phan-loai-truong.csv](../../ngay-05/phan-loai-truong.csv).
- **Ai duyệt phân loại một trường mới, và trong bao lâu:** Steward của mảng đề xuất lớp và loại dữ liệu cá nhân kèm căn cứ; owner của mảng duyệt lớp; DPO duyệt loại dữ liệu cá nhân và căn cứ pháp lý. Hạn 5 ngày làm việc; trong lúc chờ, trường mới được xử lý như `HAN_CHE`.
- **Mô hình truy cập (RBAC, ABAC hay kết hợp) và một ví dụ điều kiện ABAC:** Kết hợp. RBAC cấp quyền theo vai trò × lớp, mặc định từ chối; ABAC thêm điều kiện `co_ticket`, `trong_ca` và mục đích được phép. Ví dụ: tổng đài viên đọc nội dung chat (`HAN_CHE`) ở dạng che chỉ khi có ticket, trong ca và mục đích là `tra_cuu_khieu_nai`, nên yêu cầu Y09 ngoài ca bị từ chối. Ma trận: [ngay-05/ma-tran-truy-cap.csv](../../ngay-05/ma-tran-truy-cap.csv); kết quả 10 yêu cầu: [ngay-05/lab-5.md](../../ngay-05/lab-5.md).
- **Ai duyệt cấp quyền vào dữ liệu Hạn chế, và nhịp rà quyền:** Owner của mảng dữ liệu duyệt, DPO đồng duyệt với dữ liệu cá nhân nhạy cảm; người duyệt không được là người xin quyền. Rà quyền hằng quý: owner xác nhận lại từng người còn quyền, quyền không được xác nhận bị thu hồi; thu hồi ngay khi nhân viên đổi vai trò hoặc nghỉ việc.
- **Kỹ thuật bảo vệ cho từng lớp khi lưu, khi hiển thị, khi đưa sang phân tích:** Khi lưu: mã hóa cho `MAT` và `HAN_CHE`. Khi hiển thị: che động (`CHE`, ví dụ `0912 *** *78`) cho tổng đài viên. Khi đưa sang phân tích: token HMAC có khóa cho định danh cần nối bảng (số điện thoại, biển số), tổng hợp (`TONG_HOP`) cho vị trí và lịch sử chuyến, thay bằng nhãn cho căn cước, số thẻ, tài khoản, họ tên. Bản sao cho bên ngoài và môi trường thử dùng che tĩnh theo [ngay-05/chinh-sach-che.json](../../ngay-05/chinh-sach-che.json). Dữ liệu đã token hóa vẫn là dữ liệu cá nhân đã giả danh.
- **Khóa token và khóa mã hóa do ai giữ, ở đâu:** Giám đốc An ninh thông tin giữ khóa token `CASECO_KHOA_TOKEN` và khóa mã hóa trong kho bí mật (dịch vụ quản lý khóa), không nằm trong repo, code hay bản giao cho người phân tích. Người nhận dữ liệu đã token hóa không bao giờ giữ khóa. Khóa được xoay vòng hằng năm và ngay khi nghi lộ.
- **Lịch lưu giữ, người ký lệnh xóa, cách lưu bằng chứng xóa, và ai được đặt hoặc gỡ lệnh giữ pháp lý:** Lịch 10 tập dữ liệu: [ngay-05/lich-luu-giu.csv](../../ngay-05/lich-luu-giu.csv), theo sàn luật (NĐ 174/2016 cho chứng từ, NĐ 158/2024 cho hợp đồng chuyến đi, TT 71/2024/TT-BCA cho dữ liệu giám sát hành trình và hình ảnh người lái, NĐ 53/2022/NĐ-CP Điều 27 khoản 3 cho nhật ký hệ thống) hoặc theo mục đích. Owner của từng tập ký lệnh xóa sau khi Pháp chế xác nhận không có lệnh giữ. Biên bản tiêu hủy (tập, năm, số dòng, phương pháp, người ký, ngày) lưu trong nhật ký kiểm toán chỉ ghi thêm do Pháp chế quản lý. Chỉ Trưởng ban Pháp chế được đặt hoặc gỡ lệnh giữ pháp lý; dữ liệu đang bị giữ không bị xóa dù đã hết hạn.
- **Một câu hỏi về căn cứ pháp lý đã gửi Pháp chế và đang chờ trả lời:** "Sàn 12 tháng cho `log_dang_nhap` theo NĐ 53/2022/NĐ-CP Điều 27 khoản 3 (hướng dẫn Luật An ninh mạng 2018) còn áp dụng không, khi Luật An ninh mạng 116/2025/QH15 đã có hiệu lực từ 01/7/2026?" Kèm theo: xác nhận nguyên văn TT 71/2024/TT-BCA Điều 11 khoản 5, và NĐ 218/2026 có đổi sàn 03 năm của NĐ 158/2024 Điều 18 không.

## Bảo vệ dữ liệu cá nhân

Điền ở Ngày 6.
