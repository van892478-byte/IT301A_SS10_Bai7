# Phân tích lỗi: hàng yêu cầu hỗ trợ dùng deque

## 1. Chạy tay kịch bản (mã hiện tại)

| Thao tác | waiting (trái → phải) | Trả về |
|---|---|---|
| `desk.add("YC01")` | `['YC01']` | - |
| `desk.add("YC02")` | `['YC01', 'YC02']` | - |
| `desk.add("YC03")` | `['YC01', 'YC02', 'YC03']` | - |
| `desk.add_urgent("GAP1")` | `['YC01', 'YC02', 'YC03', 'GAP1']` | - |
| `desk.serve()` (lần 1) | `['YC01', 'YC02', 'YC03']` | `'GAP1'` |
| `desk.serve()` (lần 2) | `['YC01', 'YC02']` | `'YC03'` |
| `desk.serve()` (lần 3) | `['YC01']` | `'YC02'` |
| `desk.add("YC04")` | `['YC01', 'YC04']` | - |
| `desk.serve()` (lần 4) | `['YC01']` | `'YC04'` |
| `desk.serve()` (lần 5) | `[]` | `'YC01'` |
| `desk.serve()` (lần 6) | `[]` | `IndexError: pop from an empty deque` |

ADT đang hoạt động: **Stack (ngăn xếp — LIFO: vào sau, ra trước)** vì cả `add` lẫn `add_urgent` đều `append` vào bên phải và `serve` dùng `pop()` lấy ra cũng từ bên phải.

## 2. Vì sao GAP1 vẫn ra đầu tiên

- Ở mã hiện tại, `GAP1` chỉ ra đầu tiên một cách ngẫu nhiên vì `add_urgent("GAP1")` được gọi **cuối cùng** ngay trước khi `serve()`, nên `GAP1` nằm ở đỉnh (bên phải) của stack và bị `pop()` lấy ra trước.
- Nếu ngay sau `add_urgent("GAP1")` có thêm một yêu cầu thường (ví dụ `add("YC04")`), `YC04` sẽ được `append` vào sau `GAP1` (`['YC01', 'YC02', 'YC03', 'GAP1', 'YC04']`). Khi gọi `serve()`, `YC04` bị lấy ra trước còn `GAP1` vẫn phải chờ.

## 3. Sửa serve, add_urgent; hai yêu cầu gấp

- Sửa `add_urgent(code)` thành `self.waiting.appendleft(code)` (thêm lên đầu hàng bên trái) và `serve()` thành `self.waiting.popleft()` (lấy từ đầu hàng bên trái).
- Khi gọi lần lượt `add_urgent("G1")` rồi `add_urgent("G2")`:
  - Sau `G1`: `G1` ở đầu bên trái.
  - Sau `G2`: `G2` được `appendleft` lên trước `G1` (`['G2', 'G1', ...]`).
  - Khi gọi `serve()`, **`G2` được phục vụ trước**, sau đó mới tới `G1`.
- Điều này **đúng với đặc tả**: *"yêu cầu gấp lên đầu hàng (nhiều yêu cầu gấp thì cái đến sau đứng trước)"*.

## 4. Hàng rỗng

- Trong `serve()`, kiểm tra `if not self.waiting: return None` trước khi gọi `popleft()`.
- **Không nên** ghi `None` vào `self.recent`, vì `recent` chỉ lưu mã các yêu cầu thật sự đã được phục vụ. Nếu ghi `None` vào sẽ làm mất slot và đẩy các mã hợp lệ cũ ra khỏi danh sách 3 yêu cầu gần nhất.

## 5. recent với maxlen

- `self.recent = deque(maxlen=3)` dùng `appendleft(code)` nên mã mới nhất nằm bên trái, mã cũ nhất nằm bên phải. Khi đã đủ 3 mã mà thêm mã mới vào bên trái, **mã cũ nhất ở bên phải tự động bị bỏ**.
- Nếu đổi sang dùng `self.recent.append(code)` (mã mới nhất nằm bên phải, mã cũ nhất bên trái bị bỏ khi đầy), thì trong `recent_list()` phải đảo ngược để giữ thứ tự mới nhất trước: `return list(reversed(self.recent))`.

## 6. Bộ dữ liệu thử

| Chuỗi thao tác | Kết quả mong đợi | Sau khi sửa |
|---|---|---|
| Hàng rỗng: `d = SupportDesk()`, `d.serve()`, `d.recent_list()` | `serve()` trả `None`, `recent_list()` trả `[]` | Đúng (`None`, `[]`) |
| Chỉ có yêu cầu gấp: `add_urgent("G1")`, `add_urgent("G2")`, `serve()` 2 lần | `['G2', 'G1']`, `recent_list()` là `['G1', 'G2']` | Đúng (`['G2', 'G1']`, `['G1', 'G2']`) |
| Phục vụ 5 lượt: thêm `A..E`, `serve()` 5 lần, xem `recent_list()` | Phục vụ `['A', 'B', 'C', 'D', 'E']`, gần nhất `['E', 'D', 'C']` | Đúng (`['E', 'D', 'C']`) |
| Xen kẽ: `add("A")`, `add("B")`, `serve()`, `add_urgent("G1")`, `serve()`, `add("C")`, `serve()`, `serve()`, `serve()` | Phục vụ lần lượt `'A'`, `'G1'`, `'B'`, `'C'`, `None`; gần nhất `['C', 'B', 'G1']` | Đúng (`['A', 'G1', 'B', 'C', None]`, `['C', 'B', 'G1']`) |

## 7. Độ phức tạp (Big-O) sau khi sửa

- `add(code)`: `O(1)` (`deque.append` ở đầu phải).
- `add_urgent(code)`: `O(1)` (`deque.appendleft` ở đầu trái).
- `serve()`: `O(1)` (kiểm tra rỗng + `deque.popleft` + `deque.appendleft`).
- `recent_list()`: `O(1)` (sao chép tối đa `maxlen = 3` phần tử sang `list`; tổng quát với giới hạn $k$ là $O(k)$).
