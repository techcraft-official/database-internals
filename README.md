# Database Internals (Tiếng Việt)

> Hiểu rõ cách dữ liệu thực sự nằm trên đĩa, đi qua bộ nhớ đệm, bị khóa bởi giao dịch đồng thời và được Query Planner lựa chọn thực thi — lấy PostgreSQL làm ví dụ minh họa chuẩn Production.

**Ví dụ thực tế** · Truy vấn chỉ trả 4 dòng nhưng đọc hàng nghìn trang dữ liệu. Xem `EXPLAIN (ANALYZE, BUFFERS)` trên bản thử nghiệm để đối chiếu số dòng trả về với số block đã đọc.

**Example** · A query returns four rows after scanning thousands of pages. On a test database, compare row counts and block reads with `EXPLAIN (ANALYZE, BUFFERS)`.

[Thử mô phỏng](https://techcraft-official.github.io/playgrounds/index-scan/vi/?utm_source=github&utm_medium=referral&utm_campaign=engineering-lessons&utm_content=database-internals) · [Try the simulation](https://techcraft-official.github.io/playgrounds/index-scan/en/?utm_source=github&utm_medium=referral&utm_campaign=engineering-lessons&utm_content=database-internals)

Triết lý biên tập của **TechCraft**: `Truth > Virality` · `Understanding > Memorization` · `Production > Theory`.

---

> **Vì sao xóa nửa bảng mà ổ đĩa vẫn đầy?**
> [Đọc ví dụ miễn phí](./02-mvcc-and-autovacuum/README.md) · [Học tiếp với Database Internals trên Dev Insider](https://www.patreon.com/collection/2115129)
>
> [Bài tập trên TechCraft Hub · Buffer pool hết chỗ khi trang chưa ghi xong](https://techcraft-official.github.io/awesome-engineering/repo/bustub/vi/?utm_source=github&utm_medium=referral&utm_campaign=engineering-lessons)
>
> [English · What if the buffer pool fills before writes finish?](https://techcraft-official.github.io/awesome-engineering/repo/bustub/en/?utm_source=github&utm_medium=referral&utm_campaign=engineering-lessons)

## Mẫu thực hành miễn phí · Free templates

- [Kiểm tra khi thay đổi schema](./templates/database-migration.md) · [Database migration checklist](./templates/database-migration.en.md)

## Đường đi của một lệnh ghi (`INSERT` / `UPDATE`)

```mermaid
flowchart LR
    C["Client / App"] --> E["Executor & Planner"]
    E --> BP["Shared Buffers (RAM)"]
    E --> WALB["WAL Buffer (RAM)"]
    WALB -->|"fsync khi COMMIT"| WALD["WAL Segments (Disk - tuần tự)"]
    BP -->|"Checkpoint / BgWriter"| HEAP["Heap Pages 8KB & Index (Disk - ngẫu nhiên)"]
```

Mục tiêu cốt lõi của thiết kế này là biến lệnh ghi ngẫu nhiên đắt đỏ vào Heap/Index thành lệnh ghi **tuần tự** cực nhanh vào **WAL** trước khi trả `COMMIT OK`.

---

## Danh mục `6` chuyên đề cốt lõi

| # | Chuyên đề | Câu hỏi Production cốt lõi |
|---:|---|---|
| **01** | [Storage Pages & B+Tree Index](./01-storage-pages-and-btree/README.md) | Vì sao `UUIDv4` làm index phình và ghi chậm hơn `UUIDv7`? |
| **02** | [MVCC & Autovacuum](./02-mvcc-and-autovacuum/README.md) | Đã xóa `50%` dữ liệu bảng lớn nhưng sao ổ cứng vẫn không giảm? |
| **03** | [WAL & Checkpoints](./03-wal-and-checkpoints/README.md) | Vì sao I/O đĩa dựng đứng theo chu kỳ đều đặn dù traffic phẳng? |
| **04** | [Isolation Levels & Locks](./04-isolation-levels-and-locks/README.md) | `READ COMMITTED` để lọt Lost Update và Write Skew như thế nào? |
| **05** | [Query Planner & EXPLAIN](./05-query-planner-and-explain/README.md) | Tạo đủ Composite Index rồi sao PostgreSQL vẫn chạy `Seq Scan`? |
| **06** | [Zero-Downtime Migrations](./06-zero-downtime-migrations/README.md) | Chạy `ALTER TABLE` hoặc `CREATE INDEX` thế nào để không treo API? |

---

## Liên kết đào sâu từ TechCraft

> *6 chuyên đề trên là khung cơ chế lõi của PostgreSQL. Để đào sâu hơn vào bố cục page/tuple, HOT update, benchmark `EXPLAIN` và thực hành xử lý workload thật:*

- **TechCraft Dev Insider (Patreon):** [Đọc miễn phí bài đầu](https://www.patreon.com/posts/155821288?collection=2114789) · [Database Internals](https://www.patreon.com/collection/2115129) · [Database Optimization](https://www.patreon.com/collection/2555584) · [Production Database Design (P1–P35)](https://www.patreon.com/collection/2489303)
- **Khóa học video trên Udemy:** [Database Internals](https://dub.sh/database-udemy) · [Production Database Design](https://dub.sh/db-design-udemy) · [Payment System · Thiết kế hệ thống thanh toán](https://dub.sh/payment-udemy)
- **Tài liệu liên quan trên GitHub:** [`backend-engineering-roadmap`](https://github.com/techcraft-official/backend-engineering-roadmap) · [`production-incident-handbook`](https://github.com/techcraft-official/production-incident-handbook)

Giấy phép: [MIT](./LICENSE)
