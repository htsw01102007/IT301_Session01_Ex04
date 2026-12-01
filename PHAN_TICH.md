# Phân tích lỗi: báo cáo bảng giá

## 1. Dòng lệnh làm đổi thứ tự niêm yết; cách sửa; bộ nhớ phụ

- **Dòng gây lỗi:** `prices.sort(reverse=True)` — vì `.sort()` sắp xếp **tại chỗ**, làm thay đổi trực tiếp thứ tự của list `prices` gốc.
- **Cách sửa:** Dùng `sorted()` để tạo bản sao đã sắp xếp, giữ nguyên `prices`:
  ```python
  ranked = sorted(prices, reverse=True)
  return ranked[:k]
  ```
- **Bộ nhớ phụ sau khi sửa:** `O(n)`, vì `sorted(prices, reverse=True)` tạo một list mới chứa đủ `n` phần tử.

## 2. Chuyện gì xảy ra với ranked = prices.sort(reverse=True)

- List `prices` gốc **vẫn bị đảo thứ tự** (vì `.sort()` vẫn chạy tại chỗ trên `prices`).
- Dòng `return ranked[:k]` báo lỗi **`TypeError: 'NoneType' object is not subscriptable`**, vì phương thức `list.sort()` luôn trả về `None` nên `ranked` có giá trị `None` (không thể cắt lát `[:k]`).

## 3. Bản sao trong average_price

- Với gian hàng 100.000 sản phẩm, `copy = prices[:]` tạo thêm một list mới gồm **100.000 phần tử**.
- Hàm **không cần** bản sao này, vì việc duyệt tính tổng chỉ đọc giá trị từng phần tử chứ không sửa đổi `prices`.
- **Bộ nhớ phụ:** trước khi sửa là `O(n)`, sau khi bỏ bản sao chỉ còn `O(1)` (chỉ dùng biến đơn `total`, `p`).

## 4. ZeroDivisionError và cách sửa

- **Nguyên nhân:** Khi truyền list rỗng `[]`, `len(prices)` bằng `0`, dẫn đến phép chia cho `0` ở lệnh `total / len(prices)`.
- **Cách sửa:** Kiểm tra đầu hàm, nếu danh sách rỗng thì trả về `None` ngay:
  ```python
  if not prices:
      return None
  ```

## 5. discounted = prices có tạo list mới không; lệnh làm giảm giá niêm yết

- **Không.** `discounted = prices` không tạo list mới; `discounted` và `prices` chỉ là **hai tên cùng trỏ tới một list duy nhất** trong bộ nhớ.
- **Lệnh làm giá niêm yết bị giảm:** `discounted[i] = discounted[i] * (100 - percent) // 100` (gán đè vào `discounted[i]` cũng chính là sửa trực tiếp `prices[i]`).

## 6. Cách viết cheapest_after_discount với bộ nhớ phụ O(1)

- **Cách viết lại:**
  ```python
  def cheapest_after_discount(prices, percent):
      return min(prices) * (100 - percent) // 100
  ```
- **Vì sao không cần tạo list giá sau giảm:** Hàm chỉ cần trả về **một con số nhỏ nhất** chứ không cần toàn bộ bảng giá mới. Vì mọi sản phẩm giảm cùng tỉ lệ `percent`%, sản phẩm có giá gốc thấp nhất (`min(prices)`) cũng chính là sản phẩm rẻ nhất sau khi giảm (hoặc nếu duyệt vòng lặp cũng chỉ cần 1 biến lưu giá nhỏ nhất tạm thời).

## 7. Bảng độ phức tạp sau khi sửa

| Hàm | Thời gian | Bộ nhớ phụ |
|---|---|---|
| `top_prices` | `O(n log n)` | `O(n)` |
| `average_price` | `O(n)` | `O(1)` |
| `cheapest_after_discount` | `O(n)` | `O(1)` |
