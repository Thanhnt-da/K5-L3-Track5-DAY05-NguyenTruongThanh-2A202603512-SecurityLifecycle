# TEAM · Track 5 · Day 05

- **Tên nhóm** Zephyrus (một thành viên, làm một mình)
- **Lớp** E305
- **Nhóm chấm chéo Checkpoint 1 của chúng tôi** Không áp dụng: trợ giảng đã bỏ phần chấm chéo cho lab này

## Thành viên

Ghi phần việc ở Lab 5 và Checkpoint 1 vào cột Phân công.

| STT | Tên GitHub | Họ và tên | MSSV | Phân công |
|---:|---|---|---|---|
| 1 | @Thanhnt-da | Nguyễn Trường Thành | 2A202603512 | Toàn bộ: ba chu trình, Lab 5 (bốn chặng) và Checkpoint 1 |

## Vai trong ba chu trình và Lab 5

Vai đổi sau mỗi chu trình: **Người gõ** (sửa file CSV, JSON), **Người đọc** (đọc to yêu cầu, giữ giờ, đối chiếu luật trên slide), **Người chạy** (chạy script, ghi kết quả vào `ngay-05/lab-5.md`).

| Phần | Người gõ | Người đọc | Người chạy |
|---|---|---|---|
| Chu trình 1 · phân loại | @Thanhnt-da | @Thanhnt-da | @Thanhnt-da |
| Chu trình 2 · truy cập | @Thanhnt-da | @Thanhnt-da | @Thanhnt-da |
| Chu trình 3 · bảo vệ và vòng đời | @Thanhnt-da | @Thanhnt-da | @Thanhnt-da |
| Lab 5 | @Thanhnt-da | @Thanhnt-da | @Thanhnt-da |

## INDIVIDUAL

Mỗi bạn sao chép mục dưới đây và ghi một việc cụ thể mình đã làm cùng một điều mình học được.

### @Thanhnt-da

- **Việc đã làm (làm một mình, có Claude hỗ trợ):**
  - Phân loại 20 trường CaseCo vào 4 lớp, gắn loại dữ liệu cá nhân và điều khoản NĐ 356/2025.
  - Viết ma trận truy cập 4 vai trò × 4 lớp: mặc định từ chối, dữ liệu Hạn chế cần `co_ticket` và `trong_ca`; bảo vệ kết quả 10 yêu cầu (6 cấp, 4 từ chối).
  - Xây 8 bộ nhận diện PII (F1 dev từ 0.25 lên 1.00) và chính sách che theo người nhận: token cho SDT và biển số, thay nhãn cho phần còn lại.
  - Lập lịch lưu giữ 10 tập theo sàn luật (NĐ 174/2016, NĐ 158/2024, TT 71/2024, NĐ 53/2022) và lệnh giữ pháp lý.
  - Ghép Charter Checkpoint 1 từ RACI Ngày 2, catalog Ngày 3, chất lượng Ngày 4, và thống nhất owner giữa năm file.
- **Điều học được:**
  - Ma trận theo lớp không chặn được từng trường: mở lớp Hạn chế cho chat thì cũng mở căn cước tài xế; danh sách mục đích được phép mới tách được hai trường đó.
  - F1 1.00 trên tập dev không có nghĩa là an toàn: tập kiểm vẫn lọt 12 tên. Bản đã che vẫn là dữ liệu cá nhân đã giả danh, phải có người đọc lại trước khi giao đi.
  - Token chỉ an toàn khi người giữ khóa tách khỏi người nhận dữ liệu.
