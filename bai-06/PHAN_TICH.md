# Phân tích lỗi: trung bình trượt lượt tìm kiếm

## 1. Chạy tay mã hiện tại (k = 3)

Với `counts = [40, 55, 70, 120, 90, 60, 30, 85]`, ban đầu `total = sum(counts[:3]) = 165` (tổng đúng cửa sổ `[40, 55, 70] = 165`):

| `i` | `counts[i]` | `total` sau vòng | Tổng đúng của cửa sổ |
|---|---|---|---|
| `3` | `120` | `285` | `245` (`55 + 70 + 120`) |
| `4` | `90` | `375` | `280` (`70 + 120 + 90`) |
| `5` | `60` | `435` | `270` (`120 + 90 + 60`) |
| `6` | `30` | `465` | `180` (`90 + 60 + 30`) |
| `7` | `85` | `550` | `175` (`60 + 30 + 85`) |

## 2. Lỗi làm tổng chỉ tăng

- **Dòng gây lỗi:** `total += counts[i]` trong `window_sums` chỉ cộng thêm giờ mới mà **không trừ giờ vừa ra khỏi cửa sổ** (`counts[i - k]`).
- **Trái với bước nào:** Trái với **Bước 3 (B3)** của giải thuật (*"còn giờ kế tiếp thì cộng giờ mới và trừ giờ vừa ra khỏi cửa sổ"*).
- **Ở vòng `i = 3` (`k = 3`):** Giờ đáng lẽ phải được trừ là `counts[3 - 3] = counts[0] = 40` (giờ thứ 0).

## 3. Vì sao k = 8 vẫn đúng

- Khi `k = 8 = len(counts)`, `range(8, 8)` rỗng nên vòng lặp `for` **không chạy lần nào**. Hàm chỉ trả về `[sum(counts[:8])] = [550]`, cho trung bình `550 / 8 = 68.75` (in `68.8`).
- **Bài học về chọn dữ liệu thử:** Nếu chỉ thử trường hợp biên `k = n` (chỉ có 1 cửa sổ duy nhất là cả dãy), vòng lặp trượt cửa sổ không được thực thi, nên lỗi cập nhật cửa sổ (`k < n`) bị che khuất hoàn toàn.

## 4. k lớn hơn số giờ

- **Với `k = 9`, mã hiện tại trả về gì và vì sao:** Mã hiện tại không kiểm tra `k > len(counts)`, nên tính `total = sum(counts[:9]) = 550`, `range(9, 8)` rỗng và trả về `[550]`. Sau đó `moving_average` chia `550 / 9 = 61.111...`, in `TB 9 giờ: 61.1`.
- **Theo đặc tả phải trả về gì:** Phải trả về `[]` (danh sách rỗng).
- **Vì sao `[]` hợp lý hơn báo lỗi:** Khi dữ liệu thu thập được ít hơn `k` giờ (chưa đủ dữ liệu cho một cửa sổ), đó là trạng thái thiếu dữ liệu bình thường của biểu đồ; trả về `[]` giúp `average_line` hiển thị `(không đủ dữ liệu)` thay vì ném ngoại lệ làm gián đoạn chương trình.

## 5. k = 0

- **Lỗi `ZeroDivisionError` phát sinh ở hàm nào:** Phát sinh tại hàm `moving_average(counts, k)` ở phép chia `total / k` (vì `window_sums(counts, 0)` không báo lỗi mà trả về `[0]`, sau đó `0 / 0` gây `ZeroDivisionError`).
- **Vì sao nên báo `ValueError` ngay trong `window_sums`:** Vì `k <= 0` là đầu vào sai ngay từ tầng tính tổng cửa sổ (không có cửa sổ kích thước `0` hoặc âm). Kiểm tra và báo `ValueError("k phải lớn hơn 0")` ngay trong `window_sums` giúp chặn lỗi tại nguồn và đưa ra thông báo nghiệp vụ rõ ràng cho mọi hàm gọi nó.

## 6. Chạy tay sau khi sửa (k = 3)

Với `total += counts[i] - counts[i - k]`:

- Cửa sổ 0 (`[40, 55, 70]`): `165`
- Cửa sổ 1 (`[55, 70, 120]`): `165 + 120 - 40 = 245`
- Cửa sổ 2 (`[70, 120, 90]`): `245 + 90 - 55 = 280`
- Cửa sổ 3 (`[120, 90, 60]`): `280 + 60 - 70 = 270`
- Cửa sổ 4 (`[90, 60, 30]`): `270 + 30 - 120 = 180`
- Cửa sổ 5 (`[60, 30, 85]`): `180 + 85 - 90 = 175`

Sáu tổng là: **`165, 245, 280, 270, 180, 175`**.

Trung bình cao nhất là **`93.3`** (`280 / 3`), tại **3 giờ có chỉ số `2, 3, 4`** (`70, 120, 90`).

## 7. Số phép tính và độ phức tạp

Với `n = 200.000` giờ và `k = 50.000`, có `200.000 - 50.000 + 1 = 150.001` cửa sổ:

- **Tính lại từ đầu (`sum(counts[i:i + k])`):** Mỗi cửa sổ cộng `50.000` phần tử (`49.999` phép cộng), nên `150.001` cửa sổ cần khoảng **`7,5 tỷ` phép cộng** (`150.001 × 49.999`). Độ phức tạp thời gian: **`O(n * k)`**.
- **Cửa sổ trượt:** Cửa sổ đầu tiên tốn khoảng `50.000` phép cộng; `150.000` bước trượt sau mỗi bước chỉ tốn `1` phép cộng + `1` phép trừ (`2` phép tính), tổng cộng khoảng **`350.000` phép tính**. Độ phức tạp thời gian: **`O(n)`**.

## 8. Bộ dữ liệu thử

Với `C = [40, 55, 70, 120, 90, 60, 30, 85]`:

| Dữ liệu | Kết quả mong đợi | Kết quả sau khi sửa |
|---|---|---|
| `window_sums(C, 1)` (`k = 1`) | `[40, 55, 70, 120, 90, 60, 30, 85]` | `[40, 55, 70, 120, 90, 60, 30, 85]` |
| `window_sums(C, 8)` (`k = n`) | `[550]` | `[550]` |
| `window_sums(C, 9)` (`k = n + 1`) | `[]` | `[]` |
| `window_sums([], 3)` (dãy rỗng) | `[]` | `[]` |
| `window_sums(C, 0)` (`k = 0`) | `ValueError("k phải lớn hơn 0")` | `ValueError("k phải lớn hơn 0")` |
