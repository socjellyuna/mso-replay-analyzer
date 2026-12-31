# mso-replay-analyzer
Minesweeper Expert replay screenshot analyzer — local image processing and mine probability calculations.

**Website:** [Replay Board Recognizer](https://socjellyuna.github.io/mso-replay-analyzer/)  
**Phiên bản hiện tại:** V12

## Lịch sử phiên bản (Changelog)

| Phiên bản | Nội dung cập nhật |
| --- | --- |
| **V12** | Dán ảnh trực tiếp bằng `Ctrl + V` trên laptop; thêm nút **Dán ảnh** trên điện thoại. Tự nhận dạng và tính xác suất sau khi dán. Có chế độ dán thủ công khi trình duyệt không cho đọc clipboard. |
| **V11** | Tối ưu tự dò khung bàn Expert trên điện thoại và ảnh có lề trắng hoặc được cắt/thu nhỏ; giữ nguyên bộ tính xác suất. |
| **V10** | Hỗ trợ nhận dạng ô đóng và cờ có highlight xanh trong cả Light Mode và Dark Mode. Phát hành website qua GitHub Pages. |
| **V9** | Bổ sung/cải thiện nhận dạng số 7 và 8 ở cả hai giao diện sáng và tối, sử dụng các ảnh mẫu thực tế. |
| **V8** | Bổ sung nhận dạng giao diện Light Mode, cải thiện nhận dạng ô đóng, số và cờ trong ảnh sáng và ảnh từ điện thoại. |
| **V7** | Hỗ trợ No Flag (NF): ưu tiên ô an toàn, coi ô 100% là mìn đã xác định trong tính toán, cho phép đánh giá nước đi mà không cần cắm hết cờ. |
| **V6** | Tự động nhận diện khung lưới bàn chơi 30 × 16 từ ảnh; giữ tùy chọn căn lưới 2 điểm khi cần. |
| **V5** | Cải thiện hiển thị bản đồ xác suất với viền mờ cho các ô có xác suất trung gian; bổ sung đánh giá nước đi khi phải đoán (Decision Engine/Safest Move). |
| **V4** | Làm nổi bật các ô cờ (F), ô an toàn 0% và ô chắc chắn có mìn 100%; dùng viền sáng phân biệt, ẩn chữ 100 trên ô đỏ. |
| **V3** | Thêm bộ tính xác suất mìn và hiển thị kết quả trên ma trận Expert; hỗ trợ xử lý các ô chưa xác định trước khi tính. |
| **V2** | Tinh gọn giao diện nhận dạng, lược bỏ thông tin phụ không cần thiết để dễ quan sát bàn chơi. |
| **V1** | Bản cơ sở nhận dạng ảnh replay Expert 30 × 16 (480 ô, 99 mìn), gồm ô đóng, cờ và số; cho phép sửa ô thủ công và xuất JSON. |

> V1–V8 được tổng hợp lại theo các mốc phát triển và trao đổi trước khi dự án được đưa lên GitHub; ranh giới giữa một số bản thử nghiệm cũ có thể chưa hoàn toàn chính xác. V9–V12 có bản mã nguồn lưu lại để đối chiếu.

## Cách sử dụng

- **Laptop:** Chụp hoặc sao chép ảnh bàn chơi, mở website và nhấn `Ctrl + V` (hoặc `⌘ + V` trên Mac).
- **Điện thoại:** Sao chép ảnh, mở website, bấm **Dán ảnh**. Nếu cần, chạm giữ vùng dán và chọn **Dán**.
- Có thể chọn ảnh từ thiết bị bằng nút **Chọn ảnh replay**. Nếu tự dò khung không thành công, dùng **Căn lưới 2 điểm**.
- Kiểm tra các ô `?` trước khi tính xác suất. Công cụ giả định các cờ đã đặt là đúng; kết quả phụ thuộc vào độ chính xác của ảnh và dữ liệu nhận dạng.
- Ảnh được xử lý trong trình duyệt; không cần tải ảnh lên máy chủ. Công cụ dành cho phân tích replay và luyện tập.
