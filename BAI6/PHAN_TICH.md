# Phân tích và thiết kế: sổ quỹ Circle K

## 1. Input / Output

| Chức năng | Dữ liệu nhập (kiểu) | Kết quả in ra khi hợp lệ | Thông báo trong các bẫy |
|---|---|---|---|
| 1 (2 cách xem) | `choice`: `str` (`"1"` hoặc `"2"`); nếu `"2"` nhập thêm `k`: `str` (ép sang `int > 0`) | Cách `1`: từng dòng `GDxxx \| THU/CHI \| <tiền> \| số dư <tiền>`. Cách `2`: `k` dòng gần nhất dạng `GDxxx \| THU/CHI \| <tiền>` (mới nhất trước) | Bẫy 2 (`k` không phải số nguyên dương): `Lỗi: Số giao dịch phải là số nguyên dương`. Bẫy 3 (40.000 dòng): chạy `< 1s`. Bẫy 5 (menu phụ sai): `Lựa chọn không hợp lệ.` |
| 2 | `kind_text`: `str` (`"THU"`/`"CHI"`, không phân biệt hoa thường); `amount_text`: `str` (số nguyên dương) | Ghi vào cuối `book` với mã `GDxxx`, in `Đã ghi <mã>. Số dư: <tiền>` | Bẫy 1 (`CHI >` số dư): `Lỗi: Không đủ tiền trong quỹ: số dư <tiền>`, sổ giữ nguyên (`CHI ==` số dư được phép, về `0đ`). Bẫy 2: `Lỗi: Loại giao dịch phải là THU hoặc CHI` hoặc `Lỗi: Số tiền phải là số nguyên dương` |
| 3 (2 báo cáo) | `choice`: `str` (`"1"` hoặc `"2"`) | Báo cáo `1`: `Tổng thu: <tiền> \| Tổng chi: <tiền> \| Số dư: <tiền>`. Báo cáo `2`: tối đa 3 dòng `1. GDxxx \| CHI \| <tiền>` | Bẫy 4 (bằng nhau giữ thứ tự trong sổ; chưa có khoản chi nào): `Chưa có khoản chi nào.`. Bẫy 5 (menu phụ sai): `Lựa chọn không hợp lệ.` |
| 4 | Không có | Bảng gồm `n` (20.000, 40.000, 80.000), thời gian `balance` (ms) + hệ số tăng, `sys.getsizeof(book)` (byte) | — |
| Menu chính, menu phụ | `choice`: `str` (`"1"`..`"5"` ở menu chính; `"1"`..`"2"` ở menu phụ) | Menu chính `5`: `Chốt ca với số dư <tiền>. Tạm biệt!` và thoát chương trình | Bẫy 5: menu chính nhập sai in `Lựa chọn không hợp lệ, vui lòng nhập số từ 1 đến 5.` và hỏi lại; menu phụ nhập sai in `Lựa chọn không hợp lệ.` |

## 2. Luồng chương trình

```text
HÀM main():
    book ← make_book()
    LẶP VÔ HẠN:
        show_menu()
        choice ← input("Chọn chức năng (1-5): ").strip()
        NẾU choice == "1":      gọi view_menu(book)
        NGƯỢC LẠI NẾU "2":      gọi add_menu(book)
        NGƯỢC LẠI NẾU "3":      gọi report_menu(book)
        NGƯỢC LẠI NẾU "4":      gọi benchmark_menu()
        NGƯỢC LẠI NẾU "5":
            in "Chốt ca với số dư {money(balance(book))}. Tạm biệt!"
            DỪNG VÒNG LẶP
        NGƯỢC LẠI:
            in "Lựa chọn không hợp lệ, vui lòng nhập số từ 1 đến 5."
```

## 3. Hai cách tính số dư từng dòng

| Cách | Số phép cộng với n giao dịch | Big-O | Ước tính với 40.000 |
|---|---|---|---|
| Cộng lại từ đầu cho mỗi dòng | `1 + 2 + ... + n = n(n + 1) / 2` | `O(n²)` | ~800 triệu phép cộng (~22–25 giây, gây đứng màn hình) |
| Một lượt duyệt | `n` | `O(n)` | 40.000 phép cộng (~1–2 ms, hoàn thành ngay trong 1 giây) |

## 4. Số đo trên máy của bạn

Phiên bản Python, máy đo: Python 3.13.13 (Windows)

| n | Tính số dư (ms) | getsizeof list sổ (byte) |
|---|---|---|
| 20.000 | 0.64 | 173016 |
| 40.000 | 1.14 (x1.8) | 351064 |
| 80.000 | 2.42 (x2.1) | 711960 |

Nhận xét:
- Khi `n` tăng gấp đôi, thời gian tính `balance` tăng xấp xỉ **2 lần** (`x1.8` từ 20.000 lên 40.000 và `x2.1` từ 40.000 lên 80.000), đúng với độ phức tạp tuyến tính `O(n)`.
- `sys.getsizeof(book)` cũng tăng xấp xỉ **2 lần** (`351064 / 173016 ≈ 2.03`; `711960 / 351064 ≈ 2.03`) do mảng con trỏ bên trong `list` tăng tuyến tính theo `n`.
- `sys.getsizeof(book)` **không** tính kích thước của các list con `[mã, loại, số_tiền]` bên trong; nó chỉ đo bộ nhớ của riêng đối tượng `list` ngoài cùng (header và mảng các con trỏ tham chiếu tới từng phần tử).

- Khi `n` tăng gấp đôi, thời gian tính `balance` tăng xấp xỉ **2 lần** (`x1.8` từ 20.000 lên 40.000 và `x2.1` từ 40.000 lên 80.000), đúng với độ phức tạp tuyến tính `O(n)`.
- `sys.getsizeof(book)` cũng tăng xấp xỉ **2 lần** (`351064 / 173016 ≈ 2.03`; `711960 / 351064 ≈ 2.03`) do mảng con trỏ bên trong `list` tăng tuyến tính theo `n`.
- `sys.getsizeof(book)` **không** tính kích thước của các list con `[mã, loại, số_tiền]` bên trong; nó chỉ đo bộ nhớ của riêng đối tượng `list` ngoài cùng (header và mảng các con trỏ tham chiếu tới từng phần tử).