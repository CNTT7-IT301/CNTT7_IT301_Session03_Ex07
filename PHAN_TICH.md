# Phân tích lỗi: số dư tiết kiệm online

Bản tham khảo có sử dụng AI.

## 1. Chạy tay balance_after(10000000, 6, 3)

Mã gốc gọi lần lượt các tầng 3 → 2 → 1. Bảng ghi kết quả theo thứ tự các tầng trả về.

| Tầng (`years`) | Giá trị trả về | Số tiền dùng để tính lãi |
|---:|---:|---:|
| 1 | 10.600.000đ | 10.000.000đ |
| 2 | 11.200.000đ | 10.000.000đ |
| 3 | 11.800.000đ | 10.000.000đ |

Mỗi tầng cộng cùng một khoản lãi 600.000đ vì biểu thức `principal * rate // 100` luôn dùng tiền gốc. Năm 1 vẫn đúng vì tiền gốc chính là số dư đầu năm 1. Từ năm 2, số dư đầu năm đã bao gồm lãi của năm trước.

## 2. Phần ghép đúng

Gọi `previous = balance_after(principal, rate, years - 1)` để lấy số dư đầu năm. Số dư cuối năm là `previous + previous * rate // 100`.

| Năm | Số dư đầu năm | Lãi 6% của năm | Số dư cuối năm |
|---:|---:|---:|---:|
| 1 | 10.000.000đ | 600.000đ | 10.600.000đ |
| 2 | 10.600.000đ | 636.000đ | 11.236.000đ |
| 3 | 11.236.000đ | 674.160đ | 11.910.160đ |

## 3. years = 0 và cơ sở đúng

Với đầu vào `balance_after(10000000, 6, 0)`, mã gốc gọi tiếp `balance_after(10000000, 6, -1)`, rồi đến năm `-2`, `-3` và tiếp tục cho tới khi Python báo `RecursionError`. Giá trị `years` giảm dần nên từ 0 sẽ không bao giờ chạm cơ sở cũ `years == 1`. Cơ sở đúng là `if years == 0: return principal` vì tại năm 0 chưa có kỳ nào sinh lãi.

## 4. Chạy tay history(10000000, 6, 2)

| Tầng (`years`) | Diễn biến trong mã gốc | Kết quả |
|---:|---|---|
| 0 | Tạo danh sách chứa tiền gửi ban đầu. | Trả về `[10000000]`. |
| 1 | `append(10600000)` sửa danh sách thành `[10000000, 10600000]`. Lệnh `return` lấy giá trị của chính phép `append`. | Trả về `None`. |
| 2 | Tầng này nhận `None` từ tầng 1 rồi tìm phương thức `.append` trên giá trị đó. | Phát sinh `AttributeError` trước khi tính số dư năm 2. |

## 5. Lịch sử sau khi sửa và số lời gọi

Ở năm 0, `history` trả về `[principal]`. Ở năm sau, hàm lấy danh sách từ lời gọi năm trước, đọc số dư đầu năm ở phần tử cuối, tính lãi rồi thêm số dư mới bằng `append`. Sau đó hàm trả về chính danh sách vừa cập nhật.

Với `n` năm, cách này thực hiện `n` lần gọi đệ quy của `history` (`n + 1` lượt chạy hàm nếu tính cả lần gọi ban đầu) và tính lãi đúng `n` lần. Số lần gọi `balance_after` bằng 0.

Nếu tính lại bằng `balance_after` tại mỗi năm `k` từ 1 đến `n`, riêng phép tính ở năm `k` sẽ chạy `balance_after` tổng cộng `k + 1` lần, kể cả tầng năm 0. Cộng dồn là `2 + 3 + … + (n + 1) = n(n + 3)/2` lượt chạy `balance_after`, ngoài `n + 1` lượt chạy `history`. Thời gian khi đó tăng theo `O(n²)`. Dùng số dư cuối danh sách giữ thời gian ở `O(n)`.

## 6. Làm tròn từng năm và làm tròn ở cuối

Ngân hàng chỉ nhập phần lãi nguyên đồng vào số dư khi kết thúc mỗi năm. Nếu giữ phần lẻ đến năm cuối, phần lẻ của năm trước cũng tham gia tính lãi năm sau.

| Số tiền | Lãi suất | Số năm | Làm tròn từng năm | Làm tròn ở cuối |
|---:|---:|---:|---:|---:|
| 999đ | 7%/năm | 2 | 1.142đ | 1.143đ |

Năm 1 nhận `999 * 7 // 100 = 69` đồng lãi, đưa số dư lên 1.068đ. Năm 2 nhận `1068 * 7 // 100 = 74` đồng lãi, đưa số dư lên 1.142đ. Nếu chỉ làm tròn ở cuối thì `999 * 107**2 // 100**2 = 1143`, cao hơn 1đ.
