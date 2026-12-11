# Phân tích lỗi kiểm tra dấu ngoặc

## 1. Lỗi trong `matches`

Mã cũ kiểm tra riêng rằng `open_ch` là một trong các dấu mở và `close_ch` là một trong các dấu đóng. Vì vậy `matches("{", "]")` trả về `True`, dù hai dấu không tạo thành một cặp hợp lệ.

Cách sửa là so sánh cả cặp dấu với đúng ba cặp cho phép:

```python
return (open_ch, close_ch) in {("(", ")"), ("[", "]"), ("{", "}")}
```

## 2. Chạy tay `is_balanced("Đơn (dự kiến {ngay}")` của mã cũ

| Ký tự ngoặc gặp được | Thao tác | Ngăn xếp sau thao tác |
|---|---|---|
| `(` | push `(` | `["("]` |
| `{` | push `{` | `["(", "{"]` |
| `}` | pop `{`; `matches("{", "}")` là `True` | `["("]` |

Kết thúc chuỗi, ngăn xếp còn `["("]`. Mã cũ vẫn trả về `True` vì không kiểm tra ngăn xếp còn dấu mở hay không sau vòng lặp.

## 3. Dấu đóng thừa và cách sửa

Với `is_balanced("Hoàn tiền) cho đơn {ma_don}")`, ký tự `)` đầu tiên đi vào nhánh xử lý dấu đóng khi `stack` vẫn rỗng. Dòng `top = stack.pop()` gây `IndexError: pop from empty list`, làm chương trình dừng và không kiểm tra các mẫu tiếp theo.

Kiểm tra ngăn xếp rỗng trước khi lấy phần tử:

```python
if not stack:
    return False
top = stack.pop()
```

## 4. Ba kiểu sai và dòng xử lý trong phiên bản sửa

- **Đóng thừa:** `if not stack: return False` phát hiện dấu đóng khi không còn dấu mở để ghép.
- **Lệch cặp:** `if not matches(top, ch): return False` phát hiện dấu đóng không khớp dấu mở gần nhất.
- **Mở thừa:** `return not stack` sau vòng lặp trả về `False` nếu còn dấu mở chưa được đóng.

## 5. Độ phức tạp

Với chuỗi dài `n`, số lần `push` nhiều nhất là `n` (khi mọi ký tự đều là dấu mở). Số lần `pop` nhiều nhất là `floor(n / 2)`, vì mỗi lần `pop` cần một dấu mở đã xuất hiện trước đó. Tổng số thao tác `push` và `pop` không vượt quá `n`.

Mỗi ký tự được xét nhiều nhất một lần, nên thời gian là **O(n)**. Trong trường hợp xấu nhất ngăn xếp chứa `n` dấu mở, nên bộ nhớ phụ là **O(n)**.

## 6. Bộ dữ liệu thử

| Chuỗi | Kết quả mong đợi |
|---|---|
| `""` | `True` |
| `"([)]"` | `False` |
| `")("` | `False` |
| `"({[]})"` (lồng ba tầng) | `True` |
| `"((("` (chỉ có dấu mở) | `False` |

## 7. Vì sao chỉ đếm số dấu mở và đóng là sai?

Chuỗi `"([)]"` có hai dấu mở và hai dấu đóng, nên cách đếm sẽ kết luận hợp lệ. Nhưng thứ tự ghép sai: sau `(` và `[`, dấu `)` không khớp với dấu mở gần nhất là `[`. Do đó chuỗi không cân bằng dù số lượng hai loại dấu bằng nhau.
