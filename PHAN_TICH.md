# Phân tích lỗi: tra cứu đơn hàng theo mã

## 1. Các giá trị của i với danh sách 4 đơn; đơn không bao giờ được xét

- Với danh sách `today` có 4 đơn (`len(orders) == 4`), biểu thức `len(orders) - 1` bằng `3`.
- Điều kiện `i < 3` chỉ cho biến `i` nhận các giá trị: `0`, `1`, `2`.
- Đơn ở vị trí cuối cùng (`i = 3`, mã `DH1004`, trạng thái `"Đang giao"`) không bao giờ được xét.

## 2. Bảng chạy tay lần tra DH0903

Danh sách `week`:
- Vị trí `0`: `{"code": "DH0901", "status": "Đã giao"}`
- Vị trí `1`: `{"code": "DH0902", "status": "Đã hủy"}`
- Vị trí `2`: `{"code": "DH0903", "status": "Đang giao"}`

Trạng thái ban đầu trước vòng lặp: `i = 0`, `checked = 0`. (Ghi giá trị sau mỗi lượt lặp):

| Lượt | i | checked | Đơn đang xét | Ghi chú |
|---|---|---|---|---|
| 1 | 1 | 1 | `DH0901` (vị trí 0) | Không phải `"Đã hủy"`, tăng `checked` lên `1`; mã không khớp `DH0903`, tăng `i` lên `1`. |
| 2 | 1 | 1 | `DH0902` (vị trí 1) | Trạng thái `"Đã hủy"` nên chạy `continue`, bỏ qua `checked += 1` và `i += 1`. |
| 3 | 1 | 1 | `DH0902` (vị trí 1) | `i` vẫn là `1`, tiếp tục gặp `DH0902` (`"Đã hủy"`) và chạy `continue`, lặp lại trạng thái lượt 2. |

- Từ **lượt 2** trở đi, giá trị của `i` không còn thay đổi (luôn giữ nguyên `i = 1`).
- **Vì sao vòng lặp không dừng:** Khi `i = 1`, `orders[1]["status"] == "Đã hủy"` đúng nên câu lệnh `continue` nhảy thẳng về đầu vòng lặp `while`, bỏ qua dòng `i += 1` ở cuối thân vòng lặp. Vì `i` mãi bằng `1` và điều kiện `1 < len(week) - 1` (`1 < 2`) luôn đúng, vòng lặp chạy vô hạn.

## 3. Dòng lệnh bỏ qua i += 1 và cách viết lại thân vòng lặp

- Dòng lệnh làm vòng lặp bỏ qua `i += 1` là câu lệnh `continue` (dòng 11 trong mã nguồn ban đầu, nằm trong khối `if orders[i]["status"] == "Đã hủy":`).
- Viết lại điều kiện lặp và thân vòng lặp sao cho ở mọi lượt (khi chưa `return`), `i` đều tăng:

```python
while i < len(orders):
    checked += 1
    if orders[i]["status"] != "Đã hủy" and orders[i]["code"] == code:
        return i, checked
    i += 1
```

## 4. Đơn đã hủy có được cộng vào checked không

- **Không.** Trong mã nguồn ban đầu, lệnh `checked += 1` nằm sau khối `if orders[i]["status"] == "Đã hủy": continue`. Khi gặp đơn `"Đã hủy"`, lệnh `continue` bỏ qua `checked += 1`, nên đơn đã hủy không được cộng vào `checked`.

## 5. Tra mã DH0902 phải trả về gì

- Tra mã `DH0902` trên danh sách `week` phải trả về `(None, 3)`.
- Không được trả về vị trí `1` vì theo quy tắc nghiệp vụ, đơn có trạng thái `"Đã hủy"` coi như không có. Khi tra đúng mã của một đơn đã hủy, hàm không được nhận đơn đó mà phải bỏ qua, tiếp tục duyệt hết danh sách (xét đủ cả 3 đơn) và trả về `None` cho vị trí.

## 6. Số đơn đã xét trong trường hợp tốt nhất và xấu nhất

Với danh sách có `n` đơn (`n >= 1`; nếu danh sách rỗng `n = 0` thì số đơn đã xét là `0`):

- **Trường hợp tốt nhất:** `1` đơn (đơn cần tìm đứng ngay ở vị trí đầu tiên `i = 0` và không có trạng thái `"Đã hủy"`).
- **Trường hợp xấu nhất:** `n` đơn. Trường hợp xấu nhất xảy ra khi:
  - Đơn cần tìm nằm ở vị trí cuối cùng (`i = n - 1`, không bị hủy), hoặc
  - Mã đơn không có trong danh sách, hoặc
  - Mã đơn thuộc về một đơn có trạng thái `"Đã hủy"` (hàm phải duyệt hết toàn bộ `n` đơn rồi trả về `(None, n)`).

## 7. Ba bộ dữ liệu thử

| Bộ | Dữ liệu | Kết quả mong đợi | Kết quả sau khi sửa |
|---|---|---|---|
| Mã có | `orders = today` (4 đơn `DH1001`..`DH1004`), `code = "DH1004"` (đơn ở cuối danh sách) | `(3, 4)` | `(3, 4)` |
| Mã không có | `orders = today` (4 đơn `DH1001`..`DH1004`), `code = "DH9999"` | `(None, 4)` | `(None, 4)` |
| Danh sách rỗng | `orders = []`, `code = "DH1001"` | `(None, 0)` | `(None, 0)` |
