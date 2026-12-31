# Kiểm tra khi thay đổi schema

[English](./database-migration.en.md)

Sao chép phiếu cho mỗi lần thử. Ghi phiên bản, môi trường, ngày và người kiểm tra. Chỉ đánh dấu sau khi lưu bằng chứng.

- [ ] Ghi kích thước bảng, lưu lượng ghi, phiên bản database và các ứng dụng đọc bảng.
- [ ] Thử thay đổi trên bản sao đại diện. Đo thời gian chờ lock và thời gian giữ lock riêng biệt.
- [ ] Kiểm tra cả phiên bản ứng dụng cũ và mới đọc được schema mở rộng trước khi chuyển ghi.
- [ ] Chia backfill thành lô có checkpoint. Thử dừng và tiếp tục giữa một lô, kiểm tra bản ghi trùng và bị bỏ qua.
- [ ] Đặt giới hạn cho độ trễ replica và thời gian chờ lock. Chỉ rõ ai được dừng backfill khi vượt giới hạn.
- [ ] Đối chiếu tổng số dòng, giá trị null và bất biến nghiệp vụ. Chỉ bỏ cột cũ khi mọi ứng dụng đã ngừng dùng và đã diễn tập khôi phục.

## Kết quả

- Bằng chứng ___
- Rủi ro còn lại ___
- Việc tiếp theo ___ · Người phụ trách ___ · Hạn ___
