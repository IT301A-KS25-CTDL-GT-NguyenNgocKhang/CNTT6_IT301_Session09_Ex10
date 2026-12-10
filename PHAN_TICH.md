# Phân tích và thiết kế: kiểm tra thẻ định dạng

## 1. Input / Output

| Hàm | Đầu vào (kiểu dữ liệu) | Trả về khi hợp lệ | Trả về trong các bẫy |
| --- | --- | --- | --- |
| `check_tags(text)` | string (mô tả sản phẩm) | `None` nếu mọi thẻ hợp lệ | Thông báo lỗi đầu tiên gặp phải (3 dạng) |
| `review_message(text)` | string (mô tả sản phẩm) | `Hợp lệ (N thẻ).` (N = số thẻ tổng thể) | `Từ chối: <dòng lỗi>` |

## 2. Ngăn xếp lưu gì; chạy tay

- **Ngăn xếp lưu trữ:** Với mỗi thẻ `<ten>` (mở) -> đẩy `(vị trí, tên_thẻ)` lên stack.
- **Kịch bản chạy tay `<b>Giảm <i>50%</b></i>`:**
  - Bài `enqueue` "`<b>`" (vị trí 0) -> stack: `[(0, <b>)]`
  - Bài `enqueue` "`<i>`" (vị trí 7) -> stack: `[(0, <b>), (7, <i>)]`
  - Bài `enqueue` `"</b>"` (vị trí 14) -> pop `(7, <i>)` không khớp `b` -> **lỗi**: báo `</b> ở vị trí 14 không khớp với <i> ở vị trí 8`
  - *Lý do báo lỗi tại `</b>` chứ không phải `</i>`:* Ngăn xếp LIFO (vào sau, ra trước) nên thẻ mới nhất (lấy ra đầu tiên) là `</b>` khớp với thẻ mở `<i>` mới nhất. Tuy nhiên so sánh tên thẻ: `b` không khớp với `i`, nên báo lỗi ngay tại thẻ đóng đầu tiên gặp phải.

## 3. Ba kiểu sai và ba thông báo

| Kiểu lỗi | Ví dụ | Thông báo |
| --- | --- | --- |
| **Thẻ đóng không khớp** | `<b>Giảm <i>50%</b></i>` | `Thẻ </b> ở vị trí 14 không khớp với <i> ở vị trí 8` |
| **Thẻ đóng không có thẻ mở** | `Giá < 100k, </u>bảo hành` | `Thẻ </u> ở vị trí 12 không có thẻ mở` |
| **Thẻ mở chưa đóng** | `<ul><li>Màu đen<li>Màu trắng</ul>` hoặc `<b>Hàng <i>mới` | `Thẻ <i> ở vị trí 8 chưa đóng` (hoặc thẻ mở sau cùng chưa đóng) |

## 4. Thẻ chưa đóng: báo thẻ nào

- Khi duyệt xong toàn bộ chuỗi nhưng vẫn còn phần tử trong ngăn xếp, báo **thẻ mở sau cùng** (top of stack).
- **Vì sao?** Theo nguyên tắc LIFO, ta kiểm tra từ thẻ cuối cùng (sau cùng trong văn bản) trở về tìm thẻ mở khớp. Nếu còn sót lại, thẻ mở cuối cùng trong văn bản là thẻ chưa đóng (không có thẻ đóng tương ứng).

- **Mẹo:** So sánh tên thẻ viết bằng chữ thường (`.lower()`) để khớp `<B>` với `</b>` (không phân biệt hoa thường).

## 5. Bộ dữ liệu thử

| Mô tả | Kết quả mong đợi | Kết quả chạy thật |
| --- | --- | --- |
| `<b>Tai nghe</b> <i>chống ồn</i><br/>Pin <b>30 giờ</b>` | Hợp lệ (7 thẻ). | Hợp lệ (7 thẻ). |
| `<b>Giảm <i>50%</b></i>` | Từ chối: Thẻ `</b>` ở vị trí 14 không khớp với `<i>` ở vị trí 8 | Từ chối: Thẻ `</b>` ở vị trí 14 không khớp với `<i>` ở vị trí 8 |
| `Giá < 100k, </u>bảo hành` | Từ chối: Thẻ `</u>` ở vị trí 12 không có thẻ mở | Từ chối: Thẻ `</u>` ở vị trí 12 không có thẻ mở |
| `<B>Hàng chính hãng</b>` | Hợp lệ (2 thẻ). | Hợp lệ (2 thẻ). |
| `<ul><li>Màu đen<li>Màu trắng</ul>` | Từ chối: Thẻ `</ul>` ở vị trí 28 không khớp với `<li>` ở vị trí 15 | Từ chối: Thẻ `</ul>` ở vị trí 28 không khớp với `<li>` ở vị trí 15 |
| `Không có thẻ nào` | Hợp lệ (0 thẻ). | Hợp lệ (0 thẻ). |

## 6. Độ phức tạp

- **Thời gian:** $O(n + t)$ với $n$ = độ dài chuỗi mô tả, $t$ = số thẻ trong chuỗi. Duyệt qua chuỗi một lần ($O(n)$), mỗi thẻ xử lý liên tục $O(1)$.
- **Bộ nhớ:** $O(t)$ cho ngăn xếp (trong trường hợp tệ nhất tất cả thẻ mở không có thẻ đóng tương ứng).
- Nếu không dùng `find_tags` đã có và parse trực tiếp trên chuỗi, vẫn cùng độ phức tạp nhưng không tách danh sách thẻ riêng.

## 7. Mở rộng tương lai (cho phép thuộc tính trong thẻ)

- **Phải đổi:** Khi phân tích `<a href="...">` hoặc `<img src="..."/>`, phần tách `core` trong `find_tags` cần mở rộng để bỏ qua phần còn lại sau tên thẻ (sau khoảng trắng hoặc dấu nhẩm).
- **Giữ nguyên:** Phần kiểm tra ngăn xếp `check_tags` và `review_message` không đổi — chỉ cần `find_tags` tinh chỉnh để tách đúng tên thẻ (lấy từ `<` đến dấu đầu tiên của `>` hoặc khoảng trắng).