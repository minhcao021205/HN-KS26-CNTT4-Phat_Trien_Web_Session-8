# Trả lời bài N2

Đo trên thẻ “Cơm cá kho tộ” ở chế độ thiết bị 390 px, Cỡ chữ Trung bình:

| Đo trên thẻ | Số đo |
|---|---:|
| Bề rộng tính đến viền | 320 px |
| Bề rộng vùng nội dung | 273 px |
| Lề trái, lề phải | 35 px mỗi bên |
| Chiều cao tính đến viền | 176 px |
| Bề rộng thẻ tính đến viền khi Cỡ chữ Lớn (tải lại trang) | 400 px |

**Nếu bỏ quy tắc `box-sizing: border-box`, thẻ rộng bao nhiêu và vì sao?**

Thẻ rộng 367 px, vì khi dùng `content-box` (mặc định), `width: 320px` chỉ tính vùng nội dung. Trình duyệt cộng thêm 40 px đệm hai bên và 7 px viền (6 px bên trái, 1 px bên phải): 320 + 40 + 7 = 367 px.

**Vì sao ở Cỡ chữ Lớn thẻ rộng hơn khung 390 px?**

Vì chiều rộng được đặt là `20rem`. Khi cỡ chữ gốc tăng từ 16 px lên 20 px, `1rem` thành 20 px nên `20rem` thành 400 px. Với `box-sizing: border-box`, 400 px là chiều rộng tính cả đệm và viền, vẫn lớn hơn khung 390 px.
