# 02 — MVCC, Dead Tuples & Autovacuum

## 1. Vì sao PostgreSQL không ghi đè tại chỗ khi chạy `UPDATE` / `DELETE`?

PostgreSQL dùng **MVCC (Multi-Version Concurrency Control)** để **người đọc không chặn người ghi và người ghi không chặn người đọc**.
- Mỗi row (tuple) mang các trường ẩn quan trọng: **`xmin`** (ID transaction tạo ra phiên bản đó) và **`xmax`** (ID transaction đánh dấu xóa/thay thế nó).
- Khi chạy `UPDATE`, PostgreSQL đánh dấu `xmax` ở tuple cũ và tạo ra **1 tuple mới hoàn toàn** ở vị trí khác (kèm cập nhật index nếu không thỏa **HOT update**).
- Khi chạy `DELETE`, dữ liệu **chưa biến mất khỏi đĩa ngay** — nó chỉ được đánh dấu hết hiệu lực với các transaction bắt đầu sau khi `COMMIT`.

```mermaid
flowchart LR
    T1["UPDATE order SET status='paid'"] --> OLD["Tuple cũ (xmin=101, xmax=105) → Dead Tuple"]
    T1 --> NEW["Tuple mới (xmin=105, xmax=0) → Live Tuple"]
    OLD -->|"Autovacuum dọn"| FREE["Free Space Map (tái sử dụng nội bộ)"]
```

## 2. Nghịch lý: Xóa `50%` bảng nhưng dung lượng đĩa không giảm

- **`VACUUM` thường (và Autovacuum)** **không** trả lại dung lượng trống ở giữa file cho Hệ điều hành. Nó chỉ đánh dấu không gian đó vào **Free Space Map (FSM)** để các lệnh `INSERT/UPDATE` tương lai tái sử dụng lại, đồng thời cập nhật Visibility Map và chống **Transaction ID Wraparound**.
- Vì vậy `df -h` hoặc `pg_total_relation_size` gần như đứng yên sau khi xóa hàng loạt.
- *Lưu ý:* **`VACUUM FULL`** thực sự thu gọn file và trả dung lượng cho OS, **nhưng** chiếm khóa **`ACCESS EXCLUSIVE`** (khóa đứng cả đọc lẫn ghi) và cần khoảng trống đĩa tạm tương đương bảng. Trên Production có traffic liên tục, hãy cân nhắc **`pg_repack`** (thu gọn online) hoặc thiết kế **Partitioning** (`DROP TABLE` partition cũ trả đĩa tức thì!).

## 3. Ba nguyên nhân khiến Dead Tuples tích tụ mất kiểm soát

1. **Transaction mở quá lâu (`idle in transaction`):** giữ snapshot cũ khiến Autovacuum **không được phép** dọn các tuple chết phát sinh sau mốc đó.
2. **Replication slot bị bỏ quên:** replica ngừng nhận WAL hoặc bị xóa nhưng slot còn giữ lại.
3. **Ngưỡng mặc định của Autovacuum quá chậm với bảng hàng trăm triệu dòng:** mặc định `scale_factor = 0.2` nghĩa là bảng `100 triệu` dòng phải tích tụ tới `20 triệu` tuple chết mới kích hoạt dọn!

## 4. Hướng xử lý Production

- Với bảng lớn ghi nhiều, hạ riêng ngưỡng Autovacuum theo bảng (ví dụ `autovacuum_vacuum_scale_factor = 0.01` hoặc đặt `autovacuum_vacuum_threshold` phù hợp).
- Đặt `idle_in_transaction_session_timeout` để tránh một kết nối treo khóa chân dọn rác toàn database.
- Với dữ liệu lịch sử cần xóa theo tháng (logs, events, audit), chuyển sang **Range Partitioning** theo thời gian để `DROP` thay vì `DELETE`.

---

> **Đi sâu hơn từ chủ đề này (TechCraft):** Sơ đồ trên giúp nắm nhanh nguyên lý MVCC; bản đầy đủ phân tích sâu tuple visibility, HOT update, transaction ID wraparound và tinh chỉnh autovacuum trên workload lớn.
> - **Đọc chuyên sâu:** [Database Internals (Dev Insider · mở miễn phí P01–P05)](https://www.patreon.com/collection/2115129?view=expanded&source=github)
> - **Học qua lộ trình video thực chiến:** [Database Internals (Udemy · xem trước P01 & P02)](https://dub.sh/database-udemy)
