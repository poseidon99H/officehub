# OfficeHub — Spec v0.1

> Hệ thống quản lý nhân sự nội bộ: chấm công, nghỉ phép, báo cáo công.
> Xây lại từ kinh nghiệm dự án HRM cũ (FE Vue, phụ trách BE mảng chấm công),
> sửa những điểm đã gặp vấn đề.

- FE: Vue
- BE: _(chọn stack)_
- DB: quan hệ (MySQL/PostgreSQL)

---

## 1. Vấn đề thật đã gặp ở dự án cũ

| # | Vấn đề | Hậu quả | Hướng xử lý ở OfficeHub |
|---|--------|---------|-------------------------|
| P1 | Quy đổi phút → ngày công bị sai số | Tổng công tháng lệch so với đối soát tay | Lưu **phút nguyên** làm dữ liệu gốc; cộng phút cả tháng rồi mới chia 480 **một lần**; dùng `DECIMAL`, làm tròn 2 chữ số half-up |
| P2 | Tính công trực tiếp từ log chấm công thô mỗi lần xem/báo cáo | Chậm, tốn tài nguyên khi nhiều nhân viên × nhiều ngày | Job hằng ngày tổng hợp log → bảng `attendance_daily`; báo cáo chỉ đọc bảng tổng hợp |
| P3 | Quên checkout → 0 công, phải giải trình + kiểm soát xem camera | Sau khi duyệt, công ngày cũ cần được tính lại | Duyệt đơn giải trình → **tính lại đúng ngày đó** (không chờ job đêm) |
| P4 | Trừ nghỉ trưa (1h30) có thể bị trừ cứng | Làm nửa buổi bị trừ oan | Chỉ trừ **phần giao nhau** giữa [start, end] và khung nghỉ trưa |
| P5 | Đơn nghỉ phép trùng giờ thực tế đã làm | Có thể bị tính dư công | Trừ phần trùng; tổng phút công/ngày tối đa 480 |
| P6 | Đi muộn/về sớm có phép làm thay đổi khung giờ chuẩn | Logic khung giờ phức tạp | Khung giờ chuẩn của ngày = khung theo đơn đã duyệt (nếu có), vẫn phải đủ 8h |

---

## 2. Vai trò (3)

| Vai trò | Quyền chính |
|---------|-------------|
| **Admin** | Quản lý tài khoản, phân quyền, cấu hình hệ thống (giờ làm, nghỉ trưa, ngày lễ) |
| **Manager** | Quản lý nhân viên, phòng ban, chức vụ; duyệt đơn; xác minh giải trình (camera); xem/xuất báo cáo công; chốt công tháng |
| **Employee** | Xem công, phép còn lại của bản thân; gửi đơn (nghỉ phép, đi muộn/về sớm, giải trình) |

Manager đảm nhiệm cả nghiệp vụ nhân sự (không tách vai trò HR riêng).

---

## 3. Module

### 3.1 Auth & phân quyền
- Đăng nhập, `users.role` ∈ {admin, manager, employee}
- Employee chỉ thấy dữ liệu bản thân

### 3.2 Tổ chức
- Phòng ban (`departments`), chức vụ (`positions`), nhân viên (`employees`)
- Nhân viên thuộc 1 phòng ban, có 1 chức vụ, liên kết 1 tài khoản

### 3.3 Chấm công
- Nhận log chấm công thô (`attendance_logs`): import CSV / API giả lập máy chấm công
- Job tổng hợp hằng ngày → `attendance_daily`
- Xem lịch công tháng (tô màu: đủ công / thiếu công / nghỉ phép / thiếu dữ liệu)

### 3.4 Đơn từ
- Loại đơn: **nghỉ phép có lương**, **nghỉ không lương**, **đi muộn/về sớm**, **giải trình chấm công**
- Mỗi đơn có thời gian đăng ký (from – to), trạng thái: `pending → approved / rejected / cancelled`
- Luồng duyệt: Employee gửi → Manager duyệt (giải trình: Manager xác minh camera rồi duyệt)

### 3.5 Phép năm
- Cộng dồn phép hằng tháng, theo dõi số dư phép
- Gửi mail ngay khi số dư vừa chạm tối đa; ghi nhận ngày phép quy ra tiền

### 3.6 Báo cáo
- Báo cáo công tháng theo nhân viên / phòng ban
- Xuất Excel

### 3.7 Văn bản _(phase 2)_
- Lưu trữ, phân loại văn bản nội bộ — chỉ phác bảng ở ERD, chưa làm tuần đầu

---

## 4. Quy tắc nghiệp vụ

### 4.1 Giờ làm chuẩn
- Khung chuẩn: **08:00 – 17:30**, nghỉ trưa **1h30** (vd 12:00 – 13:30)
- 8h làm việc = **480 phút = 1 công**
- Các mốc giờ để trong cấu hình, không hard-code

### 4.2 Tính công 1 ngày

```
checkin  = lần chấm sớm nhất trong ngày
checkout = lần chấm muộn nhất trong ngày
nếu thiếu checkin hoặc checkout:
    công = 0, status = MISSING  → chờ đơn giải trình

(giờ_vào, giờ_ra) = khung theo đơn đi muộn/về sớm đã duyệt
                    nếu không có → 08:00, 17:30

start = max(checkin,  giờ_vào)      // đến sớm → tính từ giờ_vào
end   = min(checkout, giờ_ra)       // về muộn → tính đến giờ_ra

phút_làm  = (end - start) - giao_nhau([start, end], khung_nghỉ_trưa)
phút_phép = phút đơn nghỉ có lương đã duyệt, trừ phần trùng [start, end]
phút_công = min(phút_làm + phút_phép, 480)
```

- Đi muộn / về sớm **không có đơn** → bị trừ trực tiếp (do start muộn / end sớm)
- Có đơn đi muộn/về sớm → khung giờ dịch theo đơn, vẫn phải đủ 8h
- Lưu `phút_công` (số nguyên), **không** lưu số công dạng float

### 4.3 Quy đổi & làm tròn
- Công ngày (chỉ để hiển thị) = `phút_công / 480`
- Công tháng = `SUM(phút_công) / 480` — cộng phút trước, chia một lần
- Kiểu `DECIMAL(5,2)`, làm tròn half-up 2 chữ số

### 4.4 Phép năm
- Mỗi tháng **cộng dồn 1 ngày** phép (480 phút) vào **ngày trả lương** (ngày trả lương để trong cấu hình)
- Số dư tối đa **12 ngày** (5760 phút)
- Lần cộng làm số dư **vừa chạm 12 ngày** → **gửi mail ngay** cho nhân viên: phép đã đạt tối đa, nên đăng ký nghỉ; nếu kỳ lương sau số dư vẫn ở mức 12 thì ngày phép của kỳ đó sẽ được quy ra tiền
  - Lý do: báo trước một kỳ lương để nhân viên kịp dùng phép nếu không muốn quy tiền
- Đến ngày trả lương, nếu số dư **vẫn đang ở 12 ngày**:
  - Không cộng thêm vào số dư
  - Ngày phép của kỳ đó được **quy ra tiền**, cộng thêm vào lương kỳ đó (hệ thống ghi nhận để xuất cho kế toán, không tự tính lương)
- Số dư lẻ (vd 11.5 ngày): chỉ cộng phần còn thiếu để đủ 12 ngày (240 phút), phần còn lại (240 phút) quy ra tiền; lần cộng này cũng tính là "vừa chạm 12" → gửi mail
- Nhân viên dùng phép làm số dư xuống dưới 12, sau đó lại chạm 12 → gửi mail lại (mỗi lần chạm 12 là một lần thông báo)
- Trừ phép khi đơn được **duyệt**; hủy đơn đã duyệt → **hoàn** phép (không vượt quá 12 ngày)
- Nghỉ nửa ngày = 0.5 ngày phép (lưu theo phút: 240)
- Hết phép → chỉ được gửi đơn nghỉ không lương

### 4.5 Thiếu dữ liệu chấm công
- Không tính công cho đến khi đơn giải trình được duyệt
- Manager xác minh (camera) → cập nhật giờ checkout → hệ thống tính lại ngày đó

---

## 5. Job tổng hợp hằng ngày

**Mục đích:** tổng hợp log checkin/checkout thô thành 1 dòng/nhân viên/ngày, để màn hình và báo cáo không phải tính lại từ log.

- Chạy **00:30 giờ Việt Nam (UTC+7)** mỗi ngày, xử lý ngày hôm trước
- Với mỗi nhân viên: lấy checkin sớm nhất, checkout muộn nhất → áp quy tắc 4.2 → **upsert** `attendance_daily`
- Yêu cầu:
  - **Idempotent:** chạy lại nhiều lần cho cùng kết quả (upsert theo `employee_id + work_date`)
  - **Không chạy trùng:** có lock khi nhiều instance
  - **Đúng múi giờ:** "ngày làm việc" tính theo Asia/Ho_Chi_Minh, không theo UTC của server
  - **Tính lại theo yêu cầu:** hàm tính công dùng chung cho job và cho sự kiện duyệt đơn (giải trình, nghỉ phép, đi muộn/về sớm) của ngày đã qua
  - Ngày đã **chốt công** tháng thì không tính lại

### 5.1 Job cộng phép hằng tháng

- Chạy **00:15 vào ngày trả lương** hằng tháng (Asia/Ho_Chi_Minh; ngày trả lương lấy từ cấu hình)
- Với mỗi nhân viên đang làm việc (đã vào làm, chưa nghỉ việc):
  - Số dư = 12 ngày → ghi `leave_accruals` (type = PAID_OUT, 480 phút), không gửi mail
  - Số dư < 12 ngày → cộng `min(480, 5760 - số dư)`, ghi `leave_accruals` (type = ACCRUED); phần vượt (nếu có) ghi thêm PAID_OUT
  - Sau khi cộng, số dư = 12 ngày → đưa mail "phép đã đạt tối đa" vào hàng đợi, đánh dấu `notified_at` trên dòng ACCRUED đó
- Yêu cầu:
  - **Idempotent:** UNIQUE(`employee_id`, `month`, `type`) trong `leave_accruals` → chạy lại không cộng 2 lần, không quy tiền 2 lần
  - Cập nhật số dư và ghi `leave_accruals` trong **cùng một transaction**
  - Mail gửi qua **queue**, có retry; lưu `notified_at` để không gửi trùng; mail lỗi không làm hỏng việc cộng phép

---

## 6. Báo cáo công tháng

Mỗi nhân viên, mỗi tháng:

| Cột | Nguồn |
|-----|-------|
| Công đi làm | `SUM(attendance_daily.work_minutes) / 480` |
| Công được tính lương | `SUM(attendance_daily.credited_minutes) / 480` |
| Công chuẩn tháng | Số ngày làm việc trong tháng (trừ CN, ngày lễ) — không hard-code |
| Số ngày nghỉ có phép / không phép | `leave_requests` đã duyệt |
| Số ngày thiếu dữ liệu | `attendance_daily.status = MISSING` |
| Phép đã dùng / còn lại | `leave_balances` |
| Ngày phép quy ra tiền trong tháng | `leave_accruals` (type = PAID_OUT) |

- Xuất Excel đọc theo từng phần (chunk), không load toàn bộ vào RAM

---

## 7. Phác thảo dữ liệu (cho ERD)

- `departments` (id, name)
- `positions` (id, name)
- `employees` (id, code, full_name, department_id, position_id, hired_on, left_on) — `left_on` NULL = đang làm việc
- `users` (id, employee_id, email, password_hash, **role**)
- `attendance_logs` (id, employee_id, punched_at, source, request_id) — log thô; `source` ∈ {device, import, manual}; dòng `manual` trỏ tới đơn giải trình đã duyệt
- `attendance_daily` (employee_id, work_date, checkin_at, checkout_at, work_minutes, leave_minutes, credited_minutes, status) — UNIQUE(employee_id, work_date); `credited_minutes = min(work + leave, 480)`; `status` ∈ {OK, MISSING, LEAVE, ABSENT}
- `leave_requests` (id, employee_id, type, from_at, to_at, minutes, status, approved_by, reason)
- `leave_balances` (employee_id, balance_minutes) — tối đa 5760 (12 ngày)
- `leave_accruals` (id, employee_id, month, type: ACCRUED/PAID_OUT, minutes, notified_at) — UNIQUE(employee_id, month, type)
- `holidays` (date, name)
- `documents` _(phase 2)_

Sơ đồ chi tiết: [`docs/erd.md`](erd.md)

---

## 7.1 Index

| Bảng | Index | Phục vụ |
|------|-------|---------|
| `attendance_logs` | UNIQUE(`employee_id`, `punched_at`) | Chống import trùng; tìm log theo nhân viên |
| `attendance_logs` | (`punched_at`) | Job tổng hợp theo ngày |
| `attendance_daily` | UNIQUE(`employee_id`, `work_date`) | Upsert của job; báo cáo theo nhân viên |
| `leave_requests` | (`employee_id`, `status`) | Đơn của tôi; tìm đơn đã duyệt khi tính công |
| `leave_requests` | (`status`, `created_at`) | Danh sách đơn chờ duyệt của Manager |
| `leave_accruals` | UNIQUE(`employee_id`, `month`, `type`) | Chống cộng / quy tiền trùng |

Nguyên tắc:
- Index theo query thật; UNIQUE / PK đã là index, không tạo lại
- Index kép: cột so sánh bằng trước, cột khoảng sau
- Query theo ngày viết dạng khoảng (`punched_at >= :d AND punched_at < :d + 1`), không bọc `DATE(punched_at)` — giữ `punched_at` một cột, không tách date/time
- `leave_accruals`, `holidays` nhỏ — không thêm index ngoài ràng buộc

---

## 8. Không làm (ngoài phạm vi v1)

- Tính lương, bảo hiểm, thuế (chỉ xuất số ngày phép quy tiền cho kế toán)
- Kết nối máy chấm công / camera thật (dùng import CSV hoặc API giả lập)
- OT, ca đêm, ca xoay
- App mobile, chấm công GPS / nhận diện khuôn mặt
- Nhiều công ty (multi-tenant)
- Luồng duyệt nhiều cấp tùy biến
