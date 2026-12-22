# Phân tích lỗi: gộp lịch chuyến hai nơi xuất phát

## 1. Chạy tay mã hiện tại

Đầu vào:
- `left = ["05:30", "07:00", "09:15", "13:00"]` (độ dài 4)
- `right = ["06:00", "07:00", "10:30", "22:00"]` (độ dài 4)

| Vòng | i | j | Cặp so sánh | Nhánh | result sau vòng |
|---:|---:|---:|---|---|---|
| 1 | 0 | 0 | `left[0]="05:30" <= right[0]="06:00"` (Đúng) | `if` (`i -> 1`) | `['05:30']` |
| 2 | 1 | 0 | `left[1]="07:00" <= right[0]="06:00"` (Sai) | `else` (`i -> 2`, `j` vẫn `0`) | `['05:30', '06:00']` |
| 3 | 2 | 0 | `left[2]="09:15" <= right[0]="06:00"` (Sai) | `else` (`i -> 3`, `j` vẫn `0`) | `['05:30', '06:00', '06:00']` |
| 4 | 3 | 0 | `left[3]="13:00" <= right[0]="06:00"` (Sai) | `else` (`i -> 4`, `j` vẫn `0`) | `['05:30', '06:00', '06:00', '06:00']` |

Sau vòng 4, `i = 4` nên điều kiện `i < len(left)` sai và vòng `while` dừng.

Phần nối đuôi: chỉ có `result.extend(left[4:])` (tức `[]`, không thêm gì). Toàn bộ `right[0:]` bị bỏ qua nên hàm trả về `['05:30', '06:00', '06:00', '06:00']`.

## 2. Lỗi làm 06:00 lặp ba lần

- **Dòng 13** trong nhánh `else`: viết nhầm `i += 1` thay vì `j += 1`.
- Khi lấy `right[0]` (`"06:00"`), chỉ số `j` không tăng mà đứng yên ở `0`, còn `i` lại bị tăng lên ở các vòng 2, 3, 4. Hậu quả là `"06:00"` bị chép lặp lại 3 lần liên tiếp, đồng thời các chuyến `"07:00"`, `"09:15"`, `"13:00"` của Bến xe Miền Đông bị nhảy qua và mất luôn.
- Lỗi này trái với **Bước 4 (B4)** của giải thuật: *"dời dấu của list vừa lấy sang phải một vị trí"* (vừa lấy bên `right` thì chỉ được tăng `j`).

## 3. Lỗi làm mất chuyến 22:00

- Sau **dòng 14** (`result.extend(left[i:])`), mã **thiếu lệnh `result.extend(right[j:])`**.
- Sau khi vòng `while` kết thúc, chắc chắn có một list đã hết và list còn lại vẫn có thể còn ít nhất 1 phần tử; không thể biết trước bên nào hết trước vì phụ thuộc chuyến muộn nhất nằm ở nơi nào.
- Ở kịch bản này, chuyến muộn nhất là `"22:00"` thuộc `right` (Quận 1), nên sau khi `left` lấy xong `"13:00"` (`i == 4`), `right` vẫn còn `"22:00"` (`j == 3`). Chỉ nối `left[i:]` sẽ bỏ sót toàn bộ phần chưa lấy của `right`, trái với **Bước 5 (B5)** của giải thuật.

## 4. Vì sao lỗi lọt qua kiểm thử

- **Khi list của Quận 1 rỗng (`right == []`)**: điều kiện `while i < len(left) and j < len(right)` sai ngay từ đầu nên vòng `while` không chạy lượt nào (không đụng lỗi `i += 1` ở nhánh `else`). Sau đó `result.extend(left[0:])` chép đủ mọi chuyến của Miền Đông, còn `right` vốn không có phần tử nào nên thiếu `result.extend(right[j:])` cũng không gây sai khác.
- **Trường hợp mọi chuyến của Quận 1 muộn hơn mọi chuyến của Miền Đông** (ví dụ `left = ["05:30", "07:00"]`, `right = ["10:00", "22:00"]`):
  - Mọi lượt `while` đều thỏa `left[i] <= right[j]` nên chỉ vào nhánh `if` (`i` tăng từ `0` lên `2`, `j` vẫn `0`), lỗi ở nhánh `else` không lộ.
  - Tuy nhiên khi `left` hết trước, do thiếu `result.extend(right[j:])`, mã hiện tại chỉ trả về `['05:30', '07:00']` — mất toàn bộ chuyến của Quận 1 (`['10:00', '22:00']`). Lỗi **thiếu nối đuôi `right[j:]`** bị lộ ngay.

## 5. Số phép so sánh sau khi sửa

Theo dõi từng lần so `left[i] <= right[j]` trên kịch bản sau khi sửa:
1. `05:30 <= 06:00` (Đúng) -> lấy `05:30` (`left`)
2. `07:00 <= 06:00` (Sai) -> lấy `06:00` (`right`)
3. `07:00 <= 07:00` (Đúng) -> lấy `07:00` (`left`)
4. `09:15 <= 07:00` (Sai) -> lấy `07:00` (`right`)
5. `09:15 <= 10:30` (Đúng) -> lấy `09:15` (`left`)
6. `13:00 <= 10:30` (Sai) -> lấy `10:30` (`right`)
7. `13:00 <= 22:00` (Đúng) -> lấy `13:00` (`left`), `left` hết -> nối `22:00`.

- Số phép so sánh thực hiện trên kịch bản là **7 phép**.
- Công thức số phép so sánh nhiều nhất với hai list khác rỗng dài `n` và `m`: **`n + m - 1`** (ở kịch bản `n = 4, m = 4`, đạt đúng `4 + 4 - 1 = 7`; nếu có một list rỗng thì là `0` phép).

## 6. Hai chuyến cùng giờ

- Với hai chuyến `"07:00"`, chuyến của **`left` (Bến xe Miền Đông)** đứng trước trong kết quả nhờ dấu **`<=`** ở điều kiện `if left[i] <= right[j]:` (khi hai giá trị bằng nhau, điều kiện đúng nên lấy phần tử bên trái trước).
- Nếu đổi thành dấu **`<`**: khi `left[i] == right[j]`, biểu thức `left[i] < right[j]` trả về `False` và rơi sang nhánh `else`, khiến chuyến của `right` (Quận 1) bị đưa lên trước `left` — trái đặc tả và làm **mất tính ổn định (stability)** khi dùng `merge` trong Merge sort.

## 7. Độ phức tạp

Gọi `n = len(left)` và `m = len(right)`:
- **Thời gian**: **`O(n + m)`** — mỗi bước trong `while` hoặc phần `extend` đưa đúng 1 phần tử vào `result`, tối đa `n + m - 1` phép so sánh.
- **Bộ nhớ phụ**: **`O(n + m)`** — cần cấp phát list mới `result` có kích thước `n + m` (và các lát cắt đuôi có tổng độ dài tối đa `n + m`), không sửa đổi hai list đầu vào.

## 8. Bộ dữ liệu thử

| Dữ liệu | Kết quả mong đợi | Kết quả sau khi sửa |
|---|---|---|
| `left=[]`, `right=['06:00', '08:00']` (một list rỗng) | `['06:00', '08:00']` | `['06:00', '08:00']` |
| `left=[]`, `right=[]` (cả hai rỗng) | `[]` | `[]` |
| `left=['05:00']`, `right=['06:00', '07:00', '08:00']` (bên phải còn nhiều phần tử khi bên trái hết) | `['05:00', '06:00', '07:00', '08:00']` | `['05:00', '06:00', '07:00', '08:00']` |
| `left=['07:00', '09:00']`, `right=['07:00', '07:00']` (có giờ trùng) | `['07:00', '07:00', '07:00', '09:00']` | `['07:00', '07:00', '07:00', '09:00']` |
