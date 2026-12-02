# Phân tích và thiết kế: sổ quỹ Circle K

## 1. Input / Output

| Chức năng | Dữ liệu nhập (kiểu) | Kết quả in ra khi hợp lệ | Thông báo trong các bẫy |
|---|---|---|---|
| 1 (2 cách xem) | Menu phụ `sub_choice` (`str`: `"1"` hoặc `"2"`), số lượng `k` (`str` số nguyên dương khi chọn `2`) | - `1`: In toàn bộ giao dịch kèm `số dư <tiền>` sau mỗi dòng.<br>- `2`: In `k` giao dịch gần nhất (mới nhất đứng trước). | - `k` không phải số nguyên dương: `Lỗi: Số giao dịch phải là số nguyên dương`<br>- Menu phụ sai: `Lựa chọn không hợp lệ.` |
| 2 | Loại giao dịch `kind_text` (`str`: THU/CHI), số tiền `amount_text` (`str` số nguyên dương) | Thêm giao dịch vào cuối sổ, in: `Đã ghi <mã>. Số dư: <tiền>` | - Sai loại: `Lỗi: Loại giao dịch phải là THU hoặc CHI`<br>- Sai số tiền: `Lỗi: Số tiền phải là số nguyên dương`<br>- Chi vượt số dư: `Lỗi: Không đủ tiền trong quỹ: số dư <tiền>` |
| 3 (2 báo cáo) | Menu phụ `sub_choice` (`str`: `"1"` hoặc `"2"`) | - `1`: In tổng thu, tổng chi và số dư cuối.<br>- `2`: In tối đa 3 khoản chi lớn nhất (bằng nhau giữ thứ tự trong sổ). | - Chưa có khoản chi nào (ở mục `2`): `Chưa có khoản chi nào.`<br>- Menu phụ sai: `Lựa chọn không hợp lệ.` |
| 4 | Không cần nhập thêm (dùng sẵn `SIZES = (20000, 40000, 80000)`) | Bảng gồm `n`, thời gian tính `balance` (ms) và `sys.getsizeof(book)` (byte). | Không có bẫy nhập liệu. |
| Menu chính, menu phụ | Lựa chọn menu chính (`str`: `"1"`-`"5"`), lựa chọn menu phụ (`str`: `"1"`-`"2"`) | Điều hướng vào chức năng tương ứng; chọn `"5"` in `Chốt ca với số dư <tiền>. Tạm biệt!` và thoát. | - Menu chính sai: `Lựa chọn không hợp lệ, vui lòng nhập số từ 1 đến 5.`<br>- Menu phụ sai: `Lựa chọn không hợp lệ.` |

## 2. Luồng chương trình

```text
1. Khởi tạo book = make_book() (quỹ đầu ca OPENING = 2.000.000đ).
2. Lặp vô tận:
   - Hiển thị menu chính (1..5) và đọc lựa chọn choice.
   - Nếu choice == "1": gọi view_menu(book) để xem toàn bộ kèm số dư lũy kế hoặc xem k dòng cuối.
   - Nếu choice == "2": gọi add_menu(book), kiểm tra hợp lệ bằng add_tx() trong khối try-except để bắt ValueError.
   - Nếu choice == "3": gọi report_menu(book) để tính tổng thu/chi hoặc lọc top 3 khoản chi.
   - Nếu choice == "4": gọi benchmark_menu() đo thời gian balance() và bộ nhớ sys.getsizeof().
   - Nếu choice == "5": in thông báo chốt ca kèm số dư cuối và thoát vòng lặp.
   - Trường hợp khác: báo lỗi nhập sai và quay lại đầu vòng lặp.