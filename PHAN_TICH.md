# Phân tích lỗi: máy gom đơn đứng yên khi tra mã tuyến

## 1. Chạy tay find_route(routes, "TD-11"), giới hạn 5 vòng

Với `routes = ["BT-02", "Q1-01", "Q1-07", "Q3-02", "TD-05", "TD-11"]` (độ dài ban đầu `hi - lo + 1 = 6`):

| Vòng | lo | hi | mid | routes[mid] | Quyết định | Độ dài đoạn |
|---|---|---|---|---|---|---|
| 1 | 0 | 5 | 2 | `"Q1-07"` | `"Q1-07" < "TD-11"` → `lo = mid = 2` | `6 → 4` |
| 2 | 2 | 5 | 3 | `"Q3-02"` | `"Q3-02" < "TD-11"` → `lo = mid = 3` | `4 → 3` |
| 3 | 3 | 5 | 4 | `"TD-05"` | `"TD-05" < "TD-11"` → `lo = mid = 4` | `3 → 2` |
| 4 | 4 | 5 | 4 | `"TD-05"` | `"TD-05" < "TD-11"` → `lo = mid = 4` | `2 → 2` |
| 5 | 4 | 5 | 4 | `"TD-05"` | `"TD-05" < "TD-11"` → `lo = mid = 4` | `2 → 2` |

*(Ghi chú cột độ dài đoạn: `trước vòng → sau cập nhật`.)* Đến vòng 5 hàm bị chặn lại bởi giới hạn vòng lặp, `lo` và `hi` kẹt mãi ở `(4, 5)`.

## 2. Câu hỏi soát lỗi trả lời "không"

- **Câu hỏi soát lỗi số 3 (Lesson 03):** *"Đoạn có ngắn đi ít nhất một phần tử sau mỗi vòng không?"* → Trả lời **"không"**.
- **Từ vòng nào:** bắt đầu từ **vòng 4** (khi đoạn còn hai phần tử `lo = 4, hi = 5`). Vì chia lấy phần nguyên làm tròn xuống nên `mid = (4 + 5) // 2 = 4 == lo`.
- **Dòng lệnh gây ra:** **dòng 10** (`lo = mid`). Khi `"TD-05" < "TD-11"`, gán `lo = mid` tức gán lại `lo = 4`, khiến độ dài đoạn giữ nguyên bằng `2` thay vì giảm đi. Phải sửa thành `lo = mid + 1`.

## 3. Lỗi thứ hai (tra AA-00)

Nếu **chỉ** sửa dòng 10 thành `lo = mid + 1` và giữ nguyên dòng 12 (`hi = mid`), khi chạy `find_route(routes, "AA-00")` hàm **vẫn không dừng** (lặp vô hạn):

- **Vòng 1:** `lo = 0, hi = 5, mid = 2`, `routes[2] = "Q1-07" > "AA-00"` → `hi = 2` (độ dài `6 → 3`).
- **Vòng 2:** `lo = 0, hi = 2, mid = 1`, `routes[1] = "Q1-01" > "AA-00"` → `hi = 1` (độ dài `3 → 2`).
- **Vòng 3:** `lo = 0, hi = 1, mid = 0`, `routes[0] = "BT-02" > "AA-00"` → `hi = 0` (độ dài `2 → 1`).
- **Vòng 4:** `lo = 0, hi = 0, mid = 0`, `routes[0] = "BT-02" > "AA-00"` → `hi = 0` (độ dài `1 → 1`, đứng yên).
- **Vòng 5 trở đi:** trạng thái `(lo = 0, hi = 0, mid = 0)` lặp lại mãi mãi vì điều kiện `lo <= hi` (`0 <= 0`) vẫn đúng.

- **Dòng lỗi thứ hai:** **dòng 12** (`hi = mid`). Khi đoạn còn 1 phần tử (`lo == hi == mid`), `hi = mid` không loại bỏ được `mid`, làm chương trình treo. *(Tuyến `"Q2-04"` cũng bị kẹt tương tự ở `lo = 3, hi = 3` nếu chưa sửa dòng 12.)* Phải sửa thành `hi = mid - 1`.

## 4. Vì sao Q1-07, BT-02, Q1-01 không bị treo

Cả ba mã đều **có thật** trong `routes` và tình cờ trúng điều kiện `routes[mid] == route` trước khi rơi vào trạng thái kẹt:

- **`Q1-07` (vị trí `2`):** vòng 1 có `lo = 0, hi = 5, mid = 2`, khớp ngay `routes[2] == "Q1-07"` → `return 2`, chưa từng chạy nhánh `elif` hay `else`.
- **`BT-02` (vị trí `0`):** vòng 1 (`0..5, mid = 2`: `"Q1-07" > "BT-02"`) → `hi = 2`; vòng 2 (`0..2, mid = 1`: `"Q1-01" > "BT-02"`) → `hi = 1`; vòng 3 (`0..1, mid = 0`) khớp `routes[0] == "BT-02"` → `return 0`. Ở cả hai vòng trước đó, `mid` đều nhỏ hơn `hi` cũ nên `hi = mid` vẫn thu hẹp được đoạn.
- **`Q1-01` (vị trí `1`):** vòng 1 (`0..5, mid = 2`: `"Q1-07" > "Q1-01"`) → `hi = 2`; vòng 2 (`0..2, mid = 1`) khớp `routes[1] == "Q1-01"` → `return 1`.

## 5. Vì sao hàm sau khi sửa luôn dừng

Gọi độ dài đoạn đang xét là `L = hi - lo + 1`. Khi còn ở trong vòng lặp `while lo <= hi`, ta luôn có `L ≥ 1` và `lo ≤ mid ≤ hi`. Ở mỗi vòng **không** tìm thấy (`routes[mid] != route`):

- Nếu `routes[mid] < route`, hàm đặt `lo_mới = mid + 1`. Do `mid ≥ lo` nên `lo_mới ≥ lo + 1`, suy ra độ dài đoạn mới là `hi - lo_mới + 1 ≤ hi - lo = L - 1` (giảm ít nhất 1 phần tử).
- Ngược lại (`routes[mid] > route`), hàm đặt `hi_mới = mid - 1`. Do `mid ≤ hi` nên `hi_mới ≤ hi - 1`, suy ra độ dài đoạn mới là `hi_mới - lo + 1 ≤ hi - lo = L - 1` (giảm ít nhất 1 phần tử).

Ban đầu `L = len(routes)` là một số nguyên hữu hạn (`≥ 0`), và sau mỗi vòng chưa trả về kết quả thì `L` giảm nghiêm ngặt ít nhất 1 đơn vị. Vì vậy vòng lặp không thể chạy vô hạn: nó chắc chắn kết thúc khi gặp `routes[mid] == route` (trả `mid`) hoặc khi `L ≤ 0` tức `lo > hi` (trả `None`).

## 6. Số vòng nhiều nhất với 500 tuyến

Mỗi vòng chưa tìm thấy, tìm kiếm nhị phân bỏ phần tử giữa cùng khoảng một nửa đoạn còn lại. Trong trường hợp xấu nhất với `n = 500`, độ dài đoạn giảm tối đa theo chuỗi:

`500 → 250 → 125 → 62 → 31 → 15 → 7 → 3 → 1 → 0`

Tương ứng đúng **9 vòng lặp** (vì `2⁸ = 256 ≤ 500 < 512 = 2⁹`, nên số vòng nhiều nhất là `⌊log₂(500)⌋ + 1 = 8 + 1 = 9`).

## 7. Độ phức tạp

Gọi `n = len(routes)`:

- **Thời gian:**
  - Tốt nhất: `O(1)` (mã nằm ngay ở vị trí `mid` đầu tiên).
  - Trung bình và xấu nhất: `O(log n)` (mỗi vòng thu hẹp khoảng một nửa đoạn đang xét; tối đa `⌊log₂(n)⌋ + 1` vòng kể cả khi không tìm thấy).
- **Bộ nhớ phụ:** `O(1)` (chỉ dùng ba biến chỉ số `lo`, `hi`, `mid`, không tạo bản sao list và không dùng đệ quy).

## 8. Bộ dữ liệu thử

*(Với `routes = ["BT-02", "Q1-01", "Q1-07", "Q3-02", "TD-05", "TD-11"]`.)*

| Dữ liệu | Kết quả mong đợi | Kết quả sau khi sửa |
|---|---|---|
| 1. List rỗng: `find_route([], "Q1-01")` | `None` | `None` |
| 2. Một tuyến (nhỏ hơn): `find_route(["Q1-01"], "AA-00")` | `None` | `None` |
| 2. Một tuyến (lớn hơn): `find_route(["Q1-01"], "ZZ-99")` | `None` | `None` |
| 3. Hai tuyến (tuyến đầu): `find_route(["Q1-01", "Q1-07"], "Q1-01")` | `0` | `0` |
| 3. Hai tuyến (tuyến thứ hai): `find_route(["Q1-01", "Q1-07"], "Q1-07")` | `1` | `1` |
| 4. Tuyến đầu: `find_route(routes, "BT-02")` | `0` | `0` |
| 5. Tuyến cuối: `find_route(routes, "TD-11")` | `5` | `5` |
| 6. Mã không có (giữa): `find_route(routes, "Q2-04")` | `None` | `None` |
| 6. Mã không có (nhỏ hơn mọi mã): `find_route(routes, "AA-00")` | `None` | `None` |