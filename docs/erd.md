# OfficeHub — ERD v0.1

Quy ước: bảng số nhiều, snake_case; FK `<entity>_id`; thời gian trong ngày lưu theo phút (`INT`);
mọi bảng có `created_at`, `updated_at` (lược bớt trên sơ đồ cho gọn).

```mermaid
erDiagram
    departments ||--o{ employees : has
    positions   ||--o{ employees : holds
    employees   ||--o| users : "logs in as"
    employees   ||--o{ attendance_logs : punches
    employees   ||--o{ attendance_daily : "summarized into"
    employees   ||--o{ leave_requests : submits
    users       |o--o{ leave_requests : approves
    leave_requests |o--o{ attendance_logs : "manual fix"
    employees   ||--o| leave_balances : has
    employees   ||--o{ leave_accruals : accrues

    departments {
        int id PK
        string name
    }
    positions {
        int id PK
        string name
    }
    employees {
        int id PK
        string code UK
        string full_name
        int department_id FK
        int position_id FK
        date hired_on
        date left_on "NULL = dang lam viec"
    }
    users {
        int id PK
        int employee_id FK,UK
        string email UK
        string password_hash
        enum role "admin|manager|employee"
    }
    attendance_logs {
        bigint id PK
        int employee_id FK
        timestamp punched_at
        enum source "device|import|manual"
        int request_id FK "NULL tru dong manual"
    }
    attendance_daily {
        int employee_id PK,FK
        date work_date PK
        timestamp checkin_at
        timestamp checkout_at
        int work_minutes
        int leave_minutes
        int credited_minutes "min(work+leave, 480)"
        enum status "OK|MISSING|LEAVE|ABSENT"
    }
    leave_requests {
        int id PK
        int employee_id FK
        enum type "paid_leave|unpaid_leave|late_early|explanation"
        timestamp from_at
        timestamp to_at
        int minutes
        enum status "pending|approved|rejected|cancelled"
        int approved_by FK
        timestamp approved_at
        string reason
    }
    leave_balances {
        int employee_id PK,FK
        int balance_minutes "<= 5760 (12 ngay)"
    }
    leave_accruals {
        int id PK
        int employee_id FK
        string month "YYYY-MM"
        enum type "ACCRUED|PAID_OUT"
        int minutes
        timestamp notified_at
    }
    holidays {
        date date PK
        string name
    }
```

## Ghi chú thiết kế

| Quyết định | Lý do |
|------------|-------|
| `users` tách khỏi `employees` (1–0..1) | Có tài khoản không phải nhân viên (admin hệ thống) và nhân viên chưa có tài khoản |
| `attendance_logs` lưu mỗi lần chấm 1 dòng, không phân biệt vào/ra | Job lấy sớm nhất = checkin, muộn nhất = checkout |
| Sửa giờ sau giải trình = thêm dòng `manual`, không sửa log gốc | Giữ nguyên dữ liệu máy, truy được ai sửa theo đơn nào |
| `attendance_daily` là bảng tổng hợp (phi chuẩn hóa có chủ đích) | Báo cáo không phải tính lại từ log; đồng bộ bằng job idempotent + tính lại khi duyệt đơn |
| Lưu phút (`INT`), quy ra công chỉ khi hiển thị | Tránh sai số làm tròn khi cộng cả tháng |
| `leave_balances` + `leave_accruals` | Số dư đọc nhanh; lịch sử để chống cộng trùng, đối soát, xuất quy tiền cho kế toán. Cập nhật cả hai trong 1 transaction |
| Hủy đơn = đổi `status`, không xóa | Giữ lịch sử, hoàn phép đúng |

Index: xem mục 7.1 trong [`spec.md`](spec.md).
