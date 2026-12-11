# Phân tích lỗi: hàng chờ đóng gói cài bằng chuỗi nút

## 1. Chuỗi nút sau ba lần enqueue (mã hiện tại)

Sau khi gọi lần lượt `enqueue("TK101")`, `enqueue("TK102")`, `enqueue("TK103")` trên mã hiện tại:

- **Lần 1 (`TK101`)**: `tail` đang là `None`, tạo nút `[TK101]` -> `head` và `tail` đều trỏ tới `[TK101]`.
- **Lần 2 (`TK102`)**: `tail` không phải `None`, thực hiện `self.tail.next = node([TK102])`, **nhưng quên cập nhật `self.tail = node`**. Do đó `tail` vẫn trỏ tới `[TK101]`.
- **Lần 3 (`TK103`)**: `tail` vẫn là `[TK101]`, nên `self.tail.next = node([TK103])` **ghi đè con trỏ `next` của `[TK101]`** từ `[TK102]` sang `[TK103]`.

Trạng thái chuỗi nút sau 3 lần `enqueue`:
- `head` -> `[TK101]` -> `[TK103]` -> `None`
- `tail` -> `[TK101]`
- Nút `[TK102]` không còn tham chiếu nào trỏ tới nên bị "rơi" ra ngoài và biến mất khỏi chuỗi nút (bị garbage-collected / mất đơn). Vì vậy khi `dequeue()` gọi 3 lần: lần 1 lấy `TK101`, lần 2 lấy `TK103`, lần 3 `head` thành `None` và ném `IndexError("hàng đợi rỗng")` dù `_size` vẫn là `1`.

## 2. Sửa enqueue; vì sao peek lộ lỗi; sửa peek

- **Sửa `enqueue`**: Trong nhánh `else`, sau khi gắn `self.tail.next = node`, cần cập nhật `self.tail = node` để `tail` luôn trỏ tới nút cuối cùng mới thêm vào.
- **Vì sao sau khi sửa, `peek()` lại trả sai đơn**: Trong mã hiện tại, `peek()` đang `return self.tail.value` (phần tử cuối hàng / vừa vào), trong khi hàng đợi FIFO phải xem phần tử **đầu hàng** (đơn sẽ được đóng gói tiếp theo), tức là `self.head.value`. Khi chỉ có 1 phần tử thì `head` và `tail` trùng nhau nên chưa lộ lỗi; khi có từ 2 đơn trở lên, `peek()` trả về đơn mới nhất ở cuối hàng thay vì đơn đầu hàng.
- **Sửa `peek`**: Đổi `return self.tail.value` thành `return self.head.value` (sau khi đã kiểm tra `if self.head is None: raise IndexError("hàng đợi rỗng")`).

## 3. Hàng rỗng rồi thêm 2 đơn

Giả sử đã sửa `enqueue` và `peek` (nhưng chưa sửa `dequeue`), bắt đầu từ trạng thái sau khi đóng gói hết `TK101`, `TK102`, `TK103` (trước đó `head` trỏ tới `[TK103]`, `tail` trỏ tới `[TK103]`):

| Bước | head | tail | Chuỗi nút |
|---|---|---|---|
| Sau `dequeue()` lấy `TK103` | `None` | `None` *(nếu đã đưa về None)* hoặc vẫn trỏ `[TK103]` *(nếu chưa sửa `dequeue`)* | `None` (hoặc `[TK103] -> None` nếu chưa sửa `dequeue`) |
| `enqueue("TK104")` (khi `tail` còn trỏ `[TK103]`) | `[TK103]` *(hoặc `[TK104]` nếu `tail` là `None`)* | `[TK104]` | `[TK103] -> [TK104] -> None` (nếu `tail` cũ chưa về `None`) |
| `enqueue("TK105")` | `[TK103]` | `[TK105]` | `[TK103] -> [TK104] -> [TK105] -> None` |

- Sau lần `dequeue` lấy `TK103` (nếu `dequeue` chưa sửa): `head` trỏ tới `None`, nhưng `tail` vẫn trỏ tới nút cũ `[TK103]` (không phải `None`).
- Lần `enqueue("TK104")`: do `self.tail is None` bị đánh giá là `False`, mã chạy vào nhánh `else` và gắn `[TK104]` vào `self.tail.next` (tức sau nút cũ `[TK103]`), trong khi `head` vẫn là `None` (hoặc bị kẹt ở nút cũ). Kết quả là đơn mới không đi vào đúng đầu/cuối hàng đợi rỗng như kỳ vọng và `dequeue()` không lấy đúng thứ tự `TK104`, `TK105`.

## 4. Sửa dequeue; tail is None

- **Sửa `dequeue`**: Sau khi cập nhật `self.head = self.head.next` và giảm `self._size -= 1`, kiểm tra nếu `self.head is None` thì gán `self.tail = None`.
- **Vì sao `enqueue` dựa vào `tail is None` để nhận biết hàng rỗng**: Trong cài đặt chuỗi nút có `head` và `tail`, khi hàng đợi rỗng thì không có nút nào cả, nên cả `head` và `tail` đều phải là `None`. Kiểm tra `self.tail is None` (tương đương hàng rỗng) giúp xác định khi thêm nút đầu tiên thì cần gán cả `head = node` và `tail = node`. Nếu `dequeue` lấy hết phần tử mà quên đưa `tail` về `None`, `tail is None` sẽ sai (`False`), làm hỏng logic thêm phần tử vào hàng đợi rỗng sau đó.

## 5. Big-O; nếu không có tail

| Thao tác | Độ phức tạp thời gian (có `head` và `tail`) | Độ phức tạp không gian phụ |
|---|---|---|
| `enqueue(order)` | $O(1)$ | $O(1)$ |
| `dequeue()` | $O(1)$ | $O(1)$ |
| `peek()` | $O(1)$ | $O(1)$ |
| `size()` | $O(1)$ | $O(1)$ |

- **Nếu không có `tail`**: Thao tác `enqueue(order)` (thêm vào cuối danh sách liên kết đơn) phải duyệt từ `head` đến hết danh sách để tìm nút cuối cùng, nên độ phức tạp thời gian là **$O(n)$** (với $n$ là số phần tử hiện có trong hàng đợi).

## 6. Bộ dữ liệu thử

| Dữ liệu | Kết quả mong đợi | Sau khi sửa |
|---|---|---|
| Hàng 1 đơn: `enqueue("TK200")`, `peek()`, `size()`, `dequeue()`, `size()` | `peek()` -> `"TK200"`, `size()` -> `1`; sau `dequeue()` -> `"TK200"`, `size()` -> `0`, `tail` là `None` | Đạt: đúng giá trị, `size()` về `0` và `tail is None` |
| Lấy hết rồi thêm lại: thêm `"A"`, `dequeue()` hết, rồi thêm `"X"`, `"Y"`, `dequeue()` | Lấy `"A"`, sau đó lấy lần lượt `"X"`, `"Y"`, `size()` còn `0` | Đạt: sau khi lấy `"A"`, `tail` về `None`, thêm `"X"`, `"Y"` hoạt động đúng FIFO |
| `peek()` khi rỗng: `q = PackingQueue(); q.peek()` | Báo `IndexError("hàng đợi rỗng")` | Đạt: ném `IndexError("hàng đợi rỗng")` |
| Thêm xen kẽ lấy: `enqueue("1")`, `enqueue("2")`, `dequeue()`, `enqueue("3")`, `dequeue()`, `dequeue()` | Trả về lần lượt `"1"`, `"2"`, `"3"`, `size()` còn `0` | Đạt: đúng thứ tự FIFO và cập nhật `head`/`tail`/`_size` chuẩn xác |

- **Vì sao test có sẵn kiểm tra `q.tail is None` ngay sau khi lấy hết, dù kết quả `dequeue` lúc đó vẫn đúng**: Vì ở bước ngay sau khi lấy phần tử cuối cùng (`"A"`), `self.head` đã là `None` nên `dequeue()` vẫn trả về đúng `"A"` và lần `dequeue()` tiếp theo vẫn báo rỗng. Tuy nhiên, nếu `self.tail` không được đưa về `None`, bất biến (invariant) của cấu trúc dữ liệu bị phá vỡ; lỗi chỉ bộc lộ ở thao tác `enqueue` tiếp theo khi hàng rỗng trở lại. Kiểm tra `assert q.tail is None` bắt lỗi ngay tại nguồn (lúc `dequeue` làm rỗng hàng) thay vì đợi đến lúc `enqueue` sau đó mới lỗi.