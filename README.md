# Database Internals (Tiếng Việt)

> Hiểu rõ cách dữ liệu thực sự nằm trên đĩa, đi qua bộ nhớ đệm, bị khóa bởi giao dịch đồng thời và được Query Planner lựa chọn thực thi — lấy PostgreSQL làm ví dụ minh họa chuẩn Production.

**Ví dụ thực tế** · Xóa nửa bảng mà ổ đĩa vẫn đầy? Một giao dịch còn giữ snapshot cũ có thể vẫn cần các phiên bản dòng đã xóa. Sau khi các snapshot đó kết thúc, VACUUM thường cho phép tái sử dụng chỗ trống trong bảng. Dung lượng tệp chưa chắc giảm.

**Example** · Deleted half a table with no drop in disk usage? An old snapshot may still need deleted row versions. Once those snapshots finish, VACUUM can normally reclaim space for reuse inside the table. The file may stay the same size.

[MVCC & Autovacuum](./02-mvcc-and-autovacuum/README.md) · [PostgreSQL · VACUUM](https://www.postgresql.org/docs/current/routine-vacuuming.html)

[Phân tích sự cố](https://techcraft-official.github.io/cases/postgresql-vacuum/vi/?utm_source=github&utm_medium=referral&utm_campaign=production-cases&utm_content=database-internals) · [Explore the case](https://techcraft-official.github.io/cases/postgresql-vacuum/en/?utm_source=github&utm_medium=referral&utm_campaign=production-cases&utm_content=database-internals)

[Mô phỏng · Index Scan](https://techcraft-official.github.io/playgrounds/index-scan/vi/?utm_source=github&utm_medium=referral&utm_campaign=engineering-lessons&utm_content=database-internals) · [Simulation · Index scan](https://techcraft-official.github.io/playgrounds/index-scan/en/?utm_source=github&utm_medium=referral&utm_campaign=engineering-lessons&utm_content=database-internals)

Triết lý biên tập của **TechCraft**: `Truth > Virality` · `Understanding > Memorization` · `Production > Theory`.

---

> **Vì sao xóa nửa bảng mà ổ đĩa vẫn đầy?**
> [Đọc ví dụ miễn phí](./02-mvcc-and-autovacuum/README.md)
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

## Tự kiểm chứng · Reproduce the result

Replica · Sau khi đồng bộ, phiên bản đọc được chuyển từ 1 sang 2. Đây là bài riêng về bản sao, khác với snapshot MVCC.

Replica · Observed version, 1 → 2 after replication. This is a separate exercise from MVCC.

[Chạy 6 lab bằng Python](https://github.com/techcraft-official/production-incident-handbook/tree/main/production-failure-labs) · [Run the six labs](https://github.com/techcraft-official/production-incident-handbook/blob/main/production-failure-labs/README.en.md)

Trong thư mục `production-failure-labs` · From the lab directory

```sh
python -X utf8 labs.py replica --lang vi
python -X utf8 labs.py replica --lang en
```

Kết quả mô phỏng · Simulated results, not production benchmarks.

## Học tiếp · Further study

Theo dấu một lần đọc từ truy vấn đến trang dữ liệu. *Trace a query all the way to a data page.*

- [Dev Insider · Database Internals (VI)](https://www.patreon.com/collection/2115129)
- [Udemy · Database Internals (VI)](https://dub.sh/database-udemy)

<details>
<summary>Khám phá tài liệu khác · More resources</summary>

- [Dev Insider · Đọc miễn phí bài đầu](https://www.patreon.com/posts/155821288?collection=2114789)
- [Dev Insider · Database Optimization](https://www.patreon.com/collection/2555584)
- [Dev Insider · Production Database Design (P1–P35)](https://www.patreon.com/collection/2489303)
- [Udemy · Production Database Design](https://dub.sh/db-design-udemy)
- [Udemy · Payment System · Thiết kế hệ thống thanh toán](https://dub.sh/payment-udemy)

</details>

- **Tài liệu liên quan trên GitHub:** [`backend-engineering-roadmap`](https://github.com/techcraft-official/backend-engineering-roadmap) · [`production-incident-handbook`](https://github.com/techcraft-official/production-incident-handbook)

Giấy phép: [MIT](./LICENSE)
