| Đo trên thẻ "Cơm cá kho tộ" | Số đo |
| --- | --- |
| Bề rộng tính đến viền | 320 px |
| Bề rộng vùng nội dung | 273 px |
| Lề trái, lề phải | ... |
| Chiều cao tính đến viền | ... |
| Bề rộng thẻ tính đến viền khi Cỡ chữ Lớn (tải lại trang) | 400 px |

1. Nếu bỏ quy tắc box-sizing, thẻ rộng bao nhiêu và vì sao?
   Thẻ sẽ rộng 367 px. Khi bỏ box-sizing: border-box, trình duyệt dùng giá trị mặc định content-box, nên width: 20rem (320 px) chỉ tính riêng phần nội dung. Phần đệm và viền sẽ được cộng thêm ra ngoài: 320 + 20 + 20 + 6 + 1 = 367 px.

2. Vì sao ở Cỡ chữ Lớn thẻ rộng hơn khung 390 px?
   Vì .dish-card đặt bề rộng cố định width: 20rem , mà đơn vị rem phụ thuộc vào cỡ chữ gốc của trình duyệt html. Ở cỡ chữ Trung bình, `1rem = 16px` nên 20rem = 320px (vừa khung 390 px). Khi đổi sang Cỡ chữ Lớn, 1rem = 20px nên 20rem = 400px, lớn hơn khung điện thoại 390 px.