# 01 — Storage Pages (`8KB`) & B+Tree Index

## 1. Dữ liệu thật sự được lưu theo Page, không phải từng Row rời

Trong PostgreSQL, đơn vị I/O cơ bản giữa RAM và đĩa là **Page** mặc định **`8KB`**.
- Mỗi Heap Page chứa header, mảng con trỏ **Item Identifier (Line Pointer)** từ đầu trang xuống, và nội dung **Tuple (row)** từ cuối trang ngược lên.
- Đọc 1 dòng `100 bytes` từ đĩa thực chất kéo cả **1 Page `8KB`** vào `shared_buffers`. Vì vậy bảng có nhiều cột thừa làm giảm số dòng trên mỗi page và tăng trực tiếp áp lực RAM/I/O.

## 2. Cơ chế B+Tree Index & bẫy `UUIDv4`

```mermaid
flowchart TD
    R["Root Page"] --> I1["Internal Page (keys 1..500)"]
    R --> I2["Internal Page (keys 501..1000)"]
    I1 --> L1["Leaf Page (sorted tuples → TID)"]
    I1 --> L2["Leaf Page (sorted tuples → TID)"]
    L1 <-->|"Linked list"| L2
```

- **Tại sao `UUIDv4` làm giảm hiệu năng ghi ở bảng lớn?**
  - `UUIDv4` ngẫu nhiên gần như hoàn toàn → mỗi lệnh `INSERT` rơi vào một **Leaf Page ngẫu nhiên** thay vì trang cuối cùng.
  - Khi tập working set của index vượt RAM, mỗi `INSERT` dễ gây **cache miss** (đọc đĩa ngẫu nhiên) và **Page Split** (tách trang nửa đầy `~50%`), khiến index phình gấp `1.5–2×` và tăng WAL write amplification.
- **Giải pháp thực tế:** ưu tiên khóa tăng dần theo thời gian như **`BIGINT` (`IDENTITY`)** cho nội bộ hoặc **`UUIDv7`** khi cần định danh phân tán không lộ thứ tự tuần tự thuần.

## 3. Covering Index (`INCLUDE`) & Index-Only Scan

Khi query chỉ cần vài cột phụ đi kèm điều kiện lọc, `INCLUDE` giúp lưu luôn dữ liệu đó ở Leaf Page để Database không phải nhảy ngược về Heap Page (**Heap Fetch**):

```sql
CREATE INDEX CONCURRENTLY idx_orders_user_created
ON orders (user_id, created_at DESC)
INCLUDE (status, total_amount);
```

*Lưu ý:* `Index-Only Scan` trên PostgreSQL vẫn phụ thuộc **Visibility Map** — nếu bảng thay đổi liên tục mà Autovacuum chạy không kịp, số `Heap Fetches` trong `EXPLAIN (ANALYZE, BUFFERS)` vẫn sẽ cao.

## 4. Checklist quyết định trên Production

1. Không tạo index theo cảm tính cho mọi cột `WHERE`; mỗi index làm chậm `INSERT/UPDATE/DELETE` và tốn RAM/WAL.
2. Kiểm tra kích thước bảng & index song song — nếu index lớn hơn bảng nhiều lần, rà lại trùng lặp tiền tố (`(a)` thừa khi đã có `(a, b)`).
3. Đo **write amplification** và **Heap Fetches** trước và sau khi thêm Covering Index.

---

> **Đi sâu hơn từ chủ đề này (TechCraft):** Bài này tóm tắt cấu trúc trang 8KB và B+Tree ở mức trực quan; phần chuyên sâu đi kỹ vào page split, write amplification, fillfactor và lựa chọn khóa chính thực tế.
> - **Đọc chuyên sâu:** [Database Internals (Dev Insider · mở miễn phí P01–P05)](https://www.patreon.com/collection/2115129?view=expanded&source=github)
> - **Học qua lộ trình video thực chiến:** [Database Internals (Udemy · xem trước P01 & P02)](https://dub.sh/database-udemy)
