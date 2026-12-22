Đo	Trước khi sửa	Sau khi sửa
Bề rộng main	960 px	351 px
Bề rộng khung đặt lịch tính đến viền	1012 px	351 px
Mép phải khung đặt lịch (lề trái + bề rộng) so với 390 px	1012 px (tràn 622 px)	370,5 px 
Có phải kéo ngang mới đọc hết trang	Có	Không
font-size của h1 (Trung bình / Lớn)	30 px / 30 px	30 px / 37,5 px

1.Vì sao khung đặt lịch rộng 100% mà vẫn tràn? Do mặc định box-sizing: content-box, width: 100% chưa gồm đệm (24px × 2) và viền (2px × 2), nên bề rộng thực tế bị cộng thêm 52px và tràn khỏi phần tử cha.

2.Vì sao đệm, viền giữ px vẫn ổn khi chữ lớn? Vì đệm và viền chỉ tạo khoảng cách và đường khung; khi chữ lớn theo rem, khung vẫn tự giãn chiều cao theo chữ, còn đệm và viền không bị phình to làm chật màn hình nhỏ.