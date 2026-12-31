# 04 — Isolation Levels & Cơ Chế Lock

## 1. Bảng so sánh nhanh trong PostgreSQL

| Mức Isolation | Dirty Read | Non-Repeatable Read | Phantom Read | Lost Update / Write Skew | Ghi chú thực tế |
|---|:---:|:---:|:---:|:---:|---|
| **`READ COMMITTED`** *(mặc định PG)* | Không | **Có thể** | **Có thể** | **Có thể** | Mỗi câu SQL thấy một snapshot mới của các tx đã commit trước lúc câu đó chạy |
| **`REPEATABLE READ`** | Không | Không | Không *(trong PG)* | Chặn Lost Update, **vẫn lọt Write Skew** | Snapshot cố định từ câu lệnh đầu tiên; nổ lỗi `40001` khi đụng cập nhật cùng row |
| **`SERIALIZABLE`** | Không | Không | Không | Không | Dùng SSI (*Serializable Snapshot Isolation*), bắt buộc app có logic retry `40001` |

## 2. Hai lỗi kinh điển hay bị bỏ sót trong Review PR

### Lost Update (Read → Tính trong App → Write)
Hai request cùng đọc `balance = 100`, cả hai đều trừ `30` trong code ứng dụng rồi ghi đè `balance = 70` — mất hẳn một lần trừ tiền!
- **Sửa gọn, đúng bản chất:**
  - Dùng **atomic conditional update** trong SQL (`UPDATE wallets SET balance = balance - $1 WHERE id = $2 AND balance >= $1 RETURNING balance`).
  - Hoặc khóa bi quan `SELECT ... FOR UPDATE` / kiểm tra lạc quan `WHERE version = $expected_version`.

### Write Skew (lọt cả qua `REPEATABLE READ`!)
Ví dụ kinh điển: quy định luôn phải có **ít nhất 1 bác sĩ trực**. Đang có 2 bác sĩ trực (`A` và `B`). Hai transaction `REPEATABLE READ` cùng `SELECT count(*) WHERE on_call = true` → đều thấy `2` → `A` cập nhật dòng `A` thành `false`, `B` cập nhật dòng `B` thành `false` → cả hai đều `COMMIT` thành công và **không còn ai trực**.
- Vì hai transaction sửa **2 dòng khác nhau**, `REPEATABLE READ` không phát hiện xung đột.
- **Cách chặn:** `SERIALIZABLE` (kèm retry `40001`), khóa cùng 1 dòng cha dùng chung (`FOR UPDATE` trên bảng `shift`), hoặc constraint ở tầng DB nếu biểu diễn được.

## 3. Cạm bẫy Lock Queue khi chạy DDL

```mermaid
flowchart LR
    Q1["SELECT dài (giữ ACCESS SHARE)"] --> DDL["ALTER TABLE (chờ ACCESS EXCLUSIVE)"]
    DDL --> Q2["Mọi SELECT/INSERT mới (BỊ XẾP HÀNG SAU DDL)"]
```

Ngay cả khi lệnh `ALTER TABLE` chỉ chạy `10ms`, nếu nó xếp hàng sau một câu `SELECT` báo cáo dài `5 phút`, **toàn bộ request đọc/ghi mới đến sau nó đều bị đóng băng** gây sập API!
- Luôn đặt `SET lock_timeout = '2s'` trước mọi lệnh DDL trên Production để nó tự hủy an toàn thay vì chặn dây chuyền.

## 4. Nguyên tắc chọn Lock

- **Ưu tiên constraint / atomic SQL** cho quy tắc toàn vẹn dữ liệu đơn giản (`UNIQUE`, `CHECK`, `UPDATE ... WHERE qty >= 1`).
- **Optimistic Lock (`version`):** tốt khi xung đột thấp, đọc nhiều ghi ít (cập nhật hồ sơ, chỉnh sửa bài viết).
- **Pessimistic Lock (`FOR UPDATE`):** phù hợp khi xung đột cao trên phạm vi nhỏ và cần quyết định ngay trong 1 transaction ngắn.

---

> **Đi sâu hơn từ chủ đề này (TechCraft):** Bảng trên hệ thống hóa các anomaly chính; bản chuyên sâu phân tích chi tiết lock mode, deadlock graph, serialization failure và mẫu xử lý cạnh tranh dữ liệu an toàn.
> - **Đọc chuyên sâu:** [Database Internals (Dev Insider · mở miễn phí P01–P05)](https://www.patreon.com/collection/2115129)
> - **Xem giáo trình và học phí:** [Payment System (Udemy)](https://dub.sh/payment-udemy) · [Database Internals (Udemy · xem trước P01 & P02)](https://dub.sh/database-udemy)
> - **Tài liệu liên quan trên GitHub:** [Production Incident Playbook 06 (Deadlock & Hot Row)](https://github.com/techcraft-official/production-incident-handbook/blob/main/playbooks/06-deadlock-hot-row-contention.md)
