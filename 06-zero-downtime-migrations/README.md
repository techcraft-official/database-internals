# 06 — Zero-Downtime Database Migrations

> Nguyên tắc cốt lõi: **Code và Schema không bao giờ chuyển phiên bản cùng một mili giây.** Trong quá trình rolling deploy, code cũ và code mới luôn chạy song song với cùng một Database.

## 1. Quy trình chuẩn 4 pha: `Expand → Backfill → Validate → Contract`

```mermaid
flowchart LR
    E["1. Expand<br/>(Thêm cột nullable / bảng mới / Dual Write)"] --> B["2. Backfill<br/>(Cập nhật theo lô nhỏ có sleep)"]
    B --> V["3. Validate<br/>(Đổi read + ADD CONSTRAINT NOT VALID → VALIDATE)"]
    V --> C["4. Contract<br/>(Deploy gỡ code cũ → Xóa cột cũ sau)"]
```

## 2. Những thao tác nguy hiểm và cách thay thế an toàn trên PostgreSQL

| Thao tác dễ gây sập | Rủi ro | Cách làm an toàn |
|---|---|---|
| `CREATE INDEX idx ON tbl (col)` | Giữ `SHARE` lock — chặn toàn bộ `INSERT/UPDATE/DELETE` | **`CREATE INDEX CONCURRENTLY`** *(chạy ngoài transaction block, kiểm tra index không bị `INVALID` sau khi lỗi)* |
| `ALTER TABLE ... ADD CONSTRAINT ... CHECK/FK` | Quét toàn bảng trong khi giữ khóa nặng | **`ADD CONSTRAINT ... NOT VALID`** (khóa cực ngắn), sau đó chạy **`VALIDATE CONSTRAINT`** (không chặn đọc/ghi thường) |
| `ALTER TABLE ... SET NOT NULL` trên bảng lớn | Quét toàn bảng giữ `ACCESS EXCLUSIVE` | Thêm `CHECK (col IS NOT NULL) NOT VALID` → `VALIDATE CONSTRAINT` → rồi `SET NOT NULL` *(PG 12+ bỏ qua full scan!)* |
| Đổi tên hoặc xóa cột đang dùng trong 1 PR | Pod cũ còn chạy lập tức nổ `column does not exist` | Thêm cột mới + dual-write → deploy code đọc cột mới → gỡ tham chiếu cột cũ → xóa cột cũ ở release sau |
| Backfill 20 triệu dòng trong 1 câu `UPDATE` | Phình Dead Tuples, nghẽn WAL, replica lag vọt cao | Chạy script chia lô `1.000–5.000` rows, theo dõi replication lag và tự dừng nếu lag vượt ngưỡng |

## 3. Luôn đặt `lock_timeout` & `statement_timeout` cho Migration

```sql
SET lock_timeout = '2s';
SET statement_timeout = '30s';
```

Nếu không lấy được lock trong `2s`, migration sẽ **tự hủy an toàn và thử lại sau** thay vì xếp hàng chặn đứng toàn bộ API Production.

## 4. Checklist trước khi chạy Migration lên Production

- [ ] Đã kiểm tra kích thước bảng & ước lượng tốc độ ghi hiện tại?
- [ ] Lệnh migration có tương thích ngược với **phiên bản code đang chạy** (để rollback app không cần rollback DB)?
- [ ] Đã có `lock_timeout` và tách riêng lệnh `CONCURRENTLY` khỏi transaction block?
- [ ] Đã đo trước trên bản sao có số lượng dòng tương đương (không chỉ test trên DB trống `10` rows ở local)?
- [ ] Đã có kịch bản theo dõi replication lag & bảng `pg_stat_activity` trong lúc chạy?

---

> **Đi sâu hơn từ chủ đề này (TechCraft):** Quy trình trên là khung expand–contract rút gọn; bản đầy đủ đào sâu thiết kế schema tiến hóa, khóa bảng PostgreSQL, backfill theo lô và phương án rollback an toàn.
> - **Đọc chuyên sâu:** [Production Database Design (Dev Insider · trọn bộ P1–P35)](https://www.patreon.com/collection/2489303?view=expanded&source=github)
> - **Học qua lộ trình video thực chiến:** [Production Database Design (Udemy · xem trước P01 & P02)](https://dub.sh/db-design-udemy)
> - **Tài liệu liên quan trên GitHub:** [Playbook 03 — DB Migration & Lock Queue](https://github.com/techcraft-official/production-incident-handbook/blob/main/playbooks/03-zero-downtime-migration-lock.md)
