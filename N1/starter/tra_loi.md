
1. Số dòng (đo theo tọa độ `y` trong DevTools):
   - Danh sách điều hướng (.site-nav li):
     - 390 px: 2 dòng (3 liên kết dòng đầu + 1 liên kết dòng sau)
     - 1280 px: 1 dòng (`y: 62.395835876464844`)
   - Danh sách nhãn (.variety-list li):
     - 390 px: 2 dòng 
     - 1280 px: 1dòng 
2. Vì sao danh sách nhãn lúc đầu làm trang cuộn ngang:
   - Ban đầu `.variety-list` bật `display: flex` nhưng chưa có `flex-wrap: wrap` (mặc định là `nowrap`) và các nhãn có thêm lề phải/lề dưới riêng, nên tám nhãn bị ép nằm trên cùng một hàng vượt quá bề rộng màn hình 390 px và làm trang bị cuộn ngang.