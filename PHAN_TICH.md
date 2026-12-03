# Phân tích và thiết kế: hàng chờ đơn ở bếp trung tâm

## 1. Input / Output

| Thao tác | Đầu vào | Trả về khi hợp lệ | Trả về trong các bẫy |
|---|---|---|---|
| `KitchenQueue(capacity)` | `capacity`: số nguyên dương | Tạo hàng với `_data` có đúng `capacity` ô `None` | `0`, số âm, số thực hoặc chuỗi -> `ValueError("Sức chứa phải là số nguyên dương")` |
| `enqueue(code)` | Mã đơn, không giới hạn kiểu dữ liệu | `True` và ghi `code` vào ô cuối hàng | Hàng đầy -> `False`, không ghi dữ liệu mới |
| `dequeue()` | Không có | Mã đơn đứng đầu, đồng thời xóa tham chiếu tại ô đó | Hàng rỗng -> `None` |
| `peek()` | Không có | Mã đơn đứng đầu, không xóa | Hàng rỗng -> `None` |
| `size()` | Không có | Số đơn hiện có | Không có |
| `is_full()` | Không có | `True` nếu `_size == _capacity` | Không có |
| `to_list()` | Không có | Danh sách đơn theo thứ tự từ đầu đến cuối | Hàng rỗng -> `[]` |

## 2. Thông tin cần lưu thêm; vùng lưu trữ qua từng bước của bẫy 2

| Bước | _data | Đầu hàng | Số đơn |
|---|---|---|---|
| Khởi tạo capacity 3 | `[None, None, None]` | 0 | 0 |
| Thêm A, B, C | `[A, B, C]` | 0 | 3 |
| Lấy A; sau đó lấy B | `[None, None, C]` | 2 | 1 |
| Thêm D | `[D, None, C]` | 2 | 2 |
| Thêm E | `[D, E, C]` | 2 | 3 |

## 3. Công thức ô ghi và ô đầu hàng

- Ô đứng đầu: `_head`.
- Vị trí ghi phần tử mới (ô cuối): `(_head + _size) % _capacity`.
- Sau khi lấy phần tử đầu: `_head = (_head + 1) % _capacity`.
- Sau khi thêm: `_size = _size + 1`.
- Sau khi lấy: `_size = _size - 1`.
- Khi `_size == 0`, `_head` vẫn chỉ tới ô kế tiếp hợp lệ; `peek()` và `dequeue()` đều trả `None`.
- Các phép tính dùng modulo `_capacity` để quay lại đầu mảng khi gặp ô cuối.

## 4. So với list và pop(0)

Hàng vòng dùng mảng cố định kích thước `capacity`, không dịch các phần tử còn lại. `enqueue()`, `dequeue()` và `peek()` đều đọc hoặc ghi đúng một ô theo `_head` và `_size`.

Với `list`, `pop(0)` phải dịch các phần tử phía sau về phía trước, nên tốn `O(n)` cho mỗi lần lấy đơn. Hàng vòng sử dụng index modulo nên lấy đơn ở đầu mất `O(1)` và không cấp phát ô mới sau khi hàng đã khởi tạo.

## 5. Bộ dữ liệu thử

| Dữ liệu | Kết quả mong đợi | Kết quả chạy thật |
|---|---|---|
| `KitchenQueue(5)`: thêm A, B, C; lấy hai đơn | enqueue đều là `True`; dequeue là `A`, `B`; còn C ở đầu | Trùng khớp |
| `KitchenQueue(2)`: thêm A, B, C | A và B thành công, C thất bại; hàng đầy | Trùng khớp |
| Hàng rỗng sau khi lấy hết | `dequeue()` và `peek()` trả `None`; `size()` bằng 0 | Trùng khớp |
| `KitchenQueue(3)`: A, B, C; lấy A, B; thêm D, E | `_data = [D, E, C]`; `to_list()` là `[C, D, E]`; hàng đầy | Trùng khớp |
| `KitchenQueue(1)`: vòng lặp 5 lần thêm và lấy | Mỗi lần enqueue thành công đầu tiên, enqueue 99 thất bại, dequeue trả mã vừa thêm | Trùng khớp |
| `capacity` là `0`, `-3`, `2.5`, `"3"` | `ValueError` với thông báo `Sức chứa phải là số nguyên dương` | Trùng khớp |
| Sau khi thêm A rồi lấy A | Tất cả ô `_data` bằng `None` | Trùng khớp |
| 200.000 thao tác, capacity 50, dequeue khi `size() > 40` | `to_list()` là 40 mã cuối từ `199960` đến `199999` | Trùng khớp |

## 6. Độ phức tạp

| Thao tác | Thời gian | Bộ nhớ phụ |
|---|---|---|
| Khởi tạo `KitchenQueue(capacity)` | `O(capacity)` | `O(capacity)` cho mảng `_data` |
| `size()`, `is_full()`, `peek()` | `O(1)` | `O(1)` |
| `enqueue()`, `dequeue()` | `O(1)` | `O(1)` |
| `to_list()` | `O(n)`, với `n = size()` | `O(n)` cho danh sách trả về |
