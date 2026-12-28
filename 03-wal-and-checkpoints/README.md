# 03 — Write-Ahead Log (WAL) & Checkpoint Spikes

## 1. Tại sao `COMMIT` không cần ghi thẳng vào file bảng `orders`?

Nếu mỗi lần `COMMIT` phải nhảy tới hàng chục vị trí ngẫu nhiên trên file Heap và Index để `fsync`, throughput ghi của ổ đĩa sẽ sụp đổ.
- Nguyên tắc **Write-Ahead Logging (WAL):** mọi thay đổi lên page đều được **ghi nối tiếp (append-only, tuần tự)** vào file WAL **trước** khi page bẩn (*dirty page*) trong `shared_buffers` được đẩy xuống file dữ liệu chính.
- Khi server sập nguồn giữa chừng, PostgreSQL đọc lại WAL từ **mốc Checkpoint gần nhất** để **Redo** toàn bộ transaction đã `COMMIT` (bảo đảm chữ **D — Durability** trong ACID).

```mermaid
sequenceDiagram
    participant App
    participant RAM as Shared Buffers
    participant WAL as WAL Log (Disk)
    participant Data as Heap/Index (Disk)
    App->>RAM: Sửa page (dirty)
    App->>WAL: Append bản ghi thay đổi
    WAL-->>App: fsync xong → COMMIT OK
    Note over RAM,Data: Định kỳ Background Writer & Checkpoint đẩy dirty pages xuống Data
```

## 2. Vì sao Disk I/O thỉnh thoảng dựng đứng theo chu kỳ?

- Khi **Checkpoint** chạy (do hết `checkpoint_timeout` hoặc chạm `max_wal_size`), database phải xả toàn bộ dirty pages từ RAM xuống đĩa dữ liệu trước khi thu hồi/xoay vòng WAL cũ.
- Nếu `max_wal_size` đặt quá nhỏ hoặc `checkpoint_completion_target` quá thấp, checkpoint xảy ra liên tục và **dồn I/O thành gai nhọn**, khiến cả câu `SELECT` lẫn `UPDATE` bình thường đồng loạt bị chậm do nghẽn đĩa (`iowait`).

## 3. Full Page Writes (FPW) & Trade-off của `synchronous_commit`

- **Full Page Writes:** lần đầu tiên một page `8KB` bị sửa sau mỗi checkpoint, PostgreSQL ghi **cả page `8KB`** vào WAL để tránh lỗi *torn page* (ghi dở khi mất điện). Đó là lý do sau checkpoint, lưu lượng ghi WAL tăng vọt nếu traffic chạm ngẫu nhiên vào nhiều page khác nhau (lại thêm một lý do `UUIDv4` đắt đỏ!).
- **`synchronous_commit`:**
  - `on` *(mặc định an toàn)*: chờ WAL `fsync` xuống đĩa cục bộ mới trả `COMMIT OK`. Bắt buộc cho tiền, đơn hàng, trạng thái giao dịch.
  - `off` *(cân nhắc kỹ)*: trả `OK` trước khi `fsync`, tăng throughput ghi đáng kể nhưng có thể **mất vài trăm mili giây dữ liệu cuối cùng** nếu process/máy crash. Chỉ chấp nhận cho dữ liệu tái tạo được hoặc metric/log không trọng yếu.

## 4. Checklist theo dõi Checkpoint & WAL

1. Kiểm tra log/metric checkpoint: phân biệt rõ checkpoint theo **time** (*timed*, lành mạnh) với checkpoint theo **size** (*requested*, dấu hiệu `max_wal_size` đang quá chật).
2. Giãn đều ghi checkpoint với `checkpoint_completion_target = 0.9`.
3. Khi chạy **backfill hàng chục triệu dòng**, luôn chia lô nhỏ (ví dụ `1.000–5.000` row/batch) để không làm ngập WAL và đẩy **Read Replica Lag** tăng vọt.

---

> **Đi sâu hơn từ chủ đề này (TechCraft):** Đây là khung luồng ghi tuần tự WAL và checkpoint; nội dung chuyên sâu mổ xẻ full-page writes, crash recovery, checkpoint tuning và ảnh hưởng tới I/O Production.
> - **Đọc chuyên sâu:** [Database Internals (Dev Insider · mở miễn phí P01–P05)](https://www.patreon.com/collection/2115129?view=expanded&source=github)
> - **Học qua lộ trình video thực chiến:** [Database Internals (Udemy · xem trước P01 & P02)](https://dub.sh/database-udemy)
