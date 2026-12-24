# Bài N4

## Kích thước thẻ số liệu

| Khung nhìn | Hàng | Bề rộng thẻ | Chiều cao thẻ |
|---|---|---:|---:|
| 390 px | Thẻ 1 và thẻ 2 cùng hàng | 171 px | 109.2 px |
| 390 px | Thẻ 3 xuống dòng riêng | 358 px | 86.8 px |
| 1280 px | Cả ba thẻ cùng hàng | 405.3 px | 86.8 px |

Hai thẻ cùng hàng cao bằng nhau vì `.stats` giữ giá trị mặc định `align-items: stretch`. Khi các thẻ có chiều cao tự nhiên khác nhau do độ dài chữ, flex container kéo các thẻ trong cùng một hàng tới chiều cao của thẻ cao nhất; không cần đặt thuộc tính `height` cho `.stat-card`.
