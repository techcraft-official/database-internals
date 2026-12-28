# 05 — Query Planner & Cách Đọc `EXPLAIN (ANALYZE, BUFFERS)`

> Quy tắc an toàn: `EXPLAIN ANALYZE` **thực thi thật** câu lệnh. Với `UPDATE`/`DELETE` trên Production, chỉ dùng `EXPLAIN` thuần hoặc bọc trong `BEGIN; ... ROLLBACK;` trên staging/bản sao — **đừng** chạy thử bừa trên bảng nóng!

## 1. Bốn con số quan trọng nhất khi đọc Execution Plan

1. **Estimated `rows` vs `actual rows`:** lệch gấp `10×–1000×` là dấu hiệu `ANALYZE` statistics đã cũ hoặc dữ liệu bị **skew** (lệch phân bố mạnh).
2. **`Buffers: shared hit=... read=...`:**
   - `hit`: đọc được từ `shared_buffers` (RAM).
   - `read`: phải đọc từ OS cache hoặc đĩa thật (điểm gây chậm I/O!).
3. **`Rows Removed by Filter`:** nếu index chỉ thu hẹp được `500.000` dòng rồi Filter vứt bỏ `499.980` dòng để giữ `20`, index hiện tại chưa đủ chọn lọc hoặc sai thứ tự cột.
4. **Số `loops` ở nhánh trong của `Nested Loop`:** thời gian `actual time` ghi cho **1 lần lặp** — nhớ nhân với `loops`!

## 2. Vì sao đã tạo Index nhưng Planner vẫn chọn `Seq Scan`?

1. **Bảng còn nhỏ hoặc câu query trả phần lớn dòng trong bảng:** đọc tuần tự thẳng trên Heap nhanh hơn nhảy qua lại giữa B+Tree và Heap (random I/O).
2. **Hàm bọc cột làm mất tính SARGable:** `WHERE LOWER(email) = ...` hoặc `WHERE DATE(created_at) = '2026-12-28'` không dùng được index thường trên `email` hay `created_at` → sửa thành **range predicate** (`created_at >= ... AND created_at < ...`) hoặc **Expression Index**.
3. **Sai thứ tự cột trong Composite Index (Leftmost Prefix):** index `(status, created_at)` phục vụ tốt `WHERE status = ...` và `WHERE status = ... AND created_at > ...`, nhưng **kém** cho query chỉ lọc `created_at` (trừ trường hợp bitmap/skip đặc thù tùy phiên bản).
4. **Implicit Type Cast:** cột `phone` kiểu `VARCHAR`, app truyền số nguyên `0901234567` → DB ép kiểu từng dòng để so sánh và bỏ qua index!

## 3. Ba chiến lược Scan & ba chiến lược JOIN thường gặp

| Cơ chế | Khi nào hiệu quả | Dấu hiệu cần chú ý |
|---|---|---|
| **Seq Scan** | Bảng nhỏ, hoặc cần đọc tỷ lệ lớn (`> 15–20%`) bảng | Bảng lớn mà vẫn Seq Scan với filter cực hẹp |
| **Index / Index-Only Scan** | Trả ít dòng, selectivity cao | `Heap Fetches` cao do Autovacuum trễ |
| **Bitmap Index Scan** | Kết hợp nhiều điều kiện index / lượng dòng trung bình | Tránh random Heap read lặp lại cùng page |
| **Nested Loop** | Nhánh ngoài rất ít dòng + nhánh trong có index | `loops` lớn bất thường vì ước lượng sai cardinality |
| **Hash Join** | Ghép 2 tập trung bình–lớn theo dấu `=` | `Batches > 1` (tràn `work_mem` xuống đĩa temp!) |
| **Merge Join** | Cả hai phía đã được sắp xếp sẵn theo khóa join | Tốn chi phí `Sort` nặng nếu thiếu index |

## 4. Cạm bẫy Cardinality trong `JOIN`

Performance và correctness gặp nhau ở **cardinality**. Một join thiếu tính duy nhất (`1:N` vô tình nhân thành `N×M`) vừa làm chậm query vừa nhân đôi tổng tiền trong báo cáo `SUM(...)`! Luôn đối chiếu số dòng **trước và sau mỗi node `JOIN`**.

---

> **Đi sâu hơn từ chủ đề này (TechCraft):** Bài này dừng ở cách đọc nhanh kế hoạch thực thi; chuỗi chuyên sâu đi vào cardinality skew, join spill, chi phí thực tế từng node và quy trình tối ưu truy vấn có số đo.
> - **Đọc chuyên sâu:** [Database Optimization (Dev Insider · mở miễn phí P01–P05, trọn bộ P1–P41)](https://www.patreon.com/collection/2555584?view=expanded&source=github)
> - **Học qua lộ trình video thực chiến:** [Database Internals (Udemy · xem trước P01 & P02)](https://dub.sh/database-udemy)
> - **Tài liệu liên quan trên GitHub:** [`engineering-cheatsheets/sql-antipatterns-sargable.md`](https://github.com/techcraft-official/engineering-cheatsheets/blob/main/cheatsheets/sql-antipatterns-sargable.md)
