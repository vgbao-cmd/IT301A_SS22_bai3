# Phân tích và thiết kế: lọc sản phẩm theo giá Nguyễn Kim

## 1. Input / Output

| Chức năng | Dữ liệu nhập (kiểu) | Kết quả in ra khi hợp lệ | Thông báo trong các bẫy |
|---|---|---|---|
| 1. Xem danh mục | Lựa chọn `1` (chuỗi) | In từng dòng theo giá rồi mã, ví dụ `1. NK1007 \| Nồi chiên không dầu \| 2.490.000đ`, cuối danh sách in `Có 8 sản phẩm` với dữ liệu mẫu. | Danh mục rỗng chỉ in `Có 0 sản phẩm`; không đổi thứ tự danh mục. |
| 2 → 1. Trong khoảng | Hai chuỗi giá `từ`, `đến` | In sản phẩm có `từ ≤ giá ≤ đến`. Khoảng từ 3.990.000 đến 8.990.000 trả 5 sản phẩm, tính cả hai nhóm đúng bằng mốc. | Khoảng ngược báo `Lỗi: Khoảng giá không hợp lệ: 9.000.000đ - 3.000.000đ` với dữ liệu mẫu. Khoảng không khớp in `Có 0 sản phẩm`. |
| 2 → 2. Dưới mức giá | Một chuỗi mức giá | Chỉ in sản phẩm có giá **nhỏ hơn** mức nhập. Ví dụ dưới 3.990.000 chỉ có `NK1007`. | Không lấy sản phẩm bằng mức nhập; không có kết quả thì in `Có 0 sản phẩm`. |
| 2 → 3. Từ mức giá trở lên | Một chuỗi mức giá | In sản phẩm có giá **lớn hơn hoặc bằng** mức nhập, theo thứ tự danh mục. | Mức cao hơn mọi giá cho kết quả rỗng. |
| 2 → 4. Quay lại | Lựa chọn `4` (chuỗi) | Trở về menu chính, không truy vấn. | Lựa chọn menu phụ sai báo `Lỗi: Lựa chọn lọc phải từ 1 đến 4`. |
| 3. Gợi ý theo ngân sách | Một chuỗi ngân sách | In `Vừa túi tiền nhất: …` và `Rẻ nhất vượt ngân sách: …` theo dạng `mã \| tên \| giá`. | Ngân sách thấp hơn mọi giá: dòng đầu `không có`. Ngân sách bằng hoặc cao hơn giá lớn nhất: dòng thứ hai `không có`. Danh mục rỗng: cả hai đều `không có`. |
| 4. Thêm sản phẩm | Giá, mã `NK` và 4 chữ số, tên 1–40 ký tự (chuỗi) | `Đã thêm NK1009 ở vị trí 4` khi chèn `NK1009` giá 3.990.000 sau `NK1002` và `NK1005`. | Mã sai: `Lỗi: Mã sản phẩm phải có dạng NK và 4 chữ số`. Mã trùng: `Lỗi: Mã sản phẩm đã có: <mã>`. Tên rỗng hoặc quá dài: `Lỗi: Tên sản phẩm phải có từ 1 đến 40 ký tự`. Không đổi danh mục hay tập mã khi có lỗi. |
| 5. Thoát | Lựa chọn `5` (chuỗi) | `Danh mục có <n> sản phẩm. Tạm biệt!` rồi kết thúc. | Sản phẩm thêm không thành công không được tính. |

Giá và ngân sách đều qua `check_price()`, nhận chuỗi số có dấu chấm như `3.990.000`; nếu không hợp lệ, CLI in `Lỗi: Giá phải là số nguyên từ 0 đến 200000000`. Lựa chọn menu chính ngoài `1`–`5` báo `Lựa chọn không hợp lệ, vui lòng nhập số từ 1 đến 5.`.

## 2. Luồng chương trình và menu phụ

1. Tạo `catalog` theo thứ tự `(giá, mã)` bằng `make_catalog()`, rồi tạo tập `codes` chứa các mã đang có.
2. In menu chính. Chọn `1` thì in toàn bộ danh mục. Chọn `2` thì in menu phụ và đọc một lựa chọn: `1` gọi `in_range()`, `2` gọi `below()`, `3` gọi `at_least()`, `4` quay lại ngay. Các kết quả lọc đều được in bằng `show_rows()` kèm số lượng rồi trở về menu chính.
3. Chọn `3` thì kiểm tra ngân sách, gọi `suggest()` và in hai gợi ý. Truy vấn không duyệt từng sản phẩm; vòng lặp ở phần hiển thị chỉ dùng để in các dòng đã tìm được.
4. Chọn `4` thì đọc giá, mã và tên. Chuẩn hóa mã thành chữ hoa, cắt khoảng trắng hai đầu tên, kiểm tra dữ liệu và mã trùng. Tìm vị trí theo `(giá, mã)`, chèn vào list và thêm mã vào set. Hàm trả chỉ số từ 0, CLI cộng 1 khi in.
5. Chọn `5` để thoát. Khi gặp `ValueError`, CLI thêm tiền tố `Lỗi: ` và trở về menu chính; hàm nghiệp vụ không gọi `input()` hoặc `print()`.

## 3. Mốc tìm cho bisect; bảng vị trí trên dữ liệu mẫu

Python so tuple từ trái sang phải. Với cùng giá `p`, `(p,)` là tiền tố ngắn hơn của `(p, mã, tên)` nên đứng **trước mọi sản phẩm** giá `p`. Các bộ có giá nhỏ hơn `p` vẫn ở bên trái. Vì vậy `bisect_left(catalog, (p,))` cho vị trí đầu tiên có giá từ `p` trở lên, hoặc `len(catalog)` nếu không có.

| Truy vấn | Mốc và thao tác |
|---|---|
| Trong đoạn `[low, high]` | `left = bisect_left(catalog, (low,))`, `right = bisect_left(catalog, (high + 1,))`; lấy `catalog[left:right]`. |
| Dưới mức `p` | Mốc `(p,)`; lấy phần trước chỉ số tìm được. |
| Từ mức `p` trở lên | Mốc `(p,)`; lấy từ chỉ số tìm được đến hết. |
| Gợi ý ngân sách `b` | Mốc `(b + 1,)` cho chỉ số `i` của sản phẩm đầu tiên vượt ngân sách. Lấy `catalog[i - 1]` nếu `i > 0` và `catalog[i]` nếu `i < len(catalog)`. Khi cùng giá, gợi ý bên trái lấy mã cuối trong nhóm, bên phải lấy mã đầu theo thứ tự danh mục. |
| Chèn sản phẩm mới | Mốc `(giá, mã)` để tìm đúng vị trí trong nhóm cùng giá. Mã không trùng nên không cần dùng tên trong khóa chèn. |

| Mốc `p` (đồng) | Chỉ số của `bisect_left(catalog, (p,))` (từ 0) | Sản phẩm tại chỉ số đó |
|---:|---:|---|
| 3.990.000 | 1 | `NK1002`, giá 3.990.000 |
| 4.000.000 | 3 | `NK1001`, giá 6.490.000 |
| 8.990.000 | 4 | `NK1004`, giá 8.990.000 |
| 9.000.000 | 6 | `NK1003`, giá 12.990.000 |

Với ngân sách 8.990.000, mốc `(8990001,)` cho `i = 6`: bên trái là `NK1008`, bên phải là `NK1003`. Nếu `i = 0`, không tra `catalog[-1]`; nếu `i = len(catalog)`, không tra quá cuối danh sách. Danh mục rỗng thỏa cả hai trường hợp nên trả `(None, None)`.

## 4. Mốc "giá đến + 1"

Lát cắt không lấy phần tử tại chỉ số cuối. Vì giá là số nguyên, giá `≤ high` tương đương giá `< high + 1`. Tìm mốc `(high + 1,)` cho chỉ số đầu tiên sau toàn bộ nhóm giá `high`. Ví dụ với khoảng 3.990.000–8.990.000, hai chỉ số là `1` và `6`, nên lấy `catalog[1:6]` được 5 sản phẩm.

`bisect_right(catalog, (high,))` chỉ đi sau phần tử **bằng tuple mốc**, không đi sau phần tử có **giá** bằng mốc. Không có sản phẩm nào bằng `(high,)`: `(high, mã, tên)` dài hơn và lớn hơn mốc. Với `high = 8990000`, `bisect_right` vẫn trả `4`, làm mất cả `NK1004` và `NK1008`. Nếu `high` là giá hợp lệ tối đa, cộng 1 vẫn đúng vì đây chỉ là mốc tìm nội bộ, không phải giá nhập hay giá lưu.

## 5. Big-O

- Với `n` sản phẩm, mỗi lần tìm mốc tốn `O(log n)` thời gian và `O(1)` bộ nhớ phụ. Tìm hai mốc vẫn là `O(log n)`.
- **Lọc giá:** Nếu trả `r` sản phẩm, lát cắt tốn `O(r)` thời gian và bộ nhớ cho list mới, nên tổng thời gian là `O(log n + r)`. CLI cũng tốn `O(r)` để in kết quả. Đây không phải là duyệt cả danh mục để tìm mốc.
- **Gợi ý:** Một lần tìm mốc và tối đa hai lần đọc theo chỉ số, nên `O(log n)` thời gian và `O(1)` bộ nhớ phụ.
- **Thêm sản phẩm:** Kiểm tra mã trong set trung bình `O(1)`, tìm vị trí `O(log n)`, nhưng `list.insert()` có thể phải dời `O(n)` phần tử. Tổng thời gian xấu nhất theo số phần tử cần dời là `O(n)`; tập mã dùng `O(n)` bộ nhớ để phục vụ các lượt thêm.

**Kết quả kiểm tra trên máy này:** `kiem_tra.py` đạt 3/4 mục; chỉ mục hiệu năng vượt 2 giây. Đo riêng cùng khối lượng công việc (2.000 lượt lọc và 20.000 lượt gợi ý trên 100.000 sản phẩm) mất khoảng 7,6 giây. Chỉ 2.000 lát cắt đã sao chép tổng cộng 66.772.593 tham chiếu sản phẩm; một phép đo chỉ tạo các lát cắt, với mốc đã tính sẵn, mất khoảng 6,9 giây. Chi phí chính là tạo list kết quả, không phải tìm mốc. Nếu chỉ cần số lượng thì có thể lấy `right - left` mà không chép; cách đó không thay thế được `in_range()` vì hàm phải trả list mới.
