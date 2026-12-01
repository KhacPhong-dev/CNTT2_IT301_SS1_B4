# Phân tích lỗi: báo cáo bảng giá

## 1. Dòng lệnh làm đổi thứ tự niêm yết; cách sửa; bộ nhớ phụ

Dòng `prices.sort(reverse=True)` làm đổi thứ tự niêm yết vì `.sort()` sắp xếp trực tiếp ngay trên danh sách `prices` ban đầu.

Viết lại bằng cách tạo bản sao đã sắp xếp:

```python
def top_prices(prices, k):
    ranked = sorted(prices, reverse=True)
    return ranked[:k]
```

Sau khi sửa, bộ nhớ phụ của `top_prices` là `O(n)` do hàm `sorted()` tạo thêm một list mới chứa n phần tử.

## 2. Chuyện gì xảy ra với ranked = prices.sort(reverse=True)

Nếu viết như vậy thì thứ tự của `prices` gốc vẫn bị đảo lại, đồng thời đến dòng `return ranked[:k]` chương trình sẽ báo lỗi `TypeError: 'NoneType' object is not subscriptable`.

Lý do là phương thức `prices.sort(...)` chỉ sắp xếp tại chỗ và luôn trả về `None`, nên biến `ranked` mang giá trị `None`, không dùng phép cắt `[:k]` được.

## 3. Bản sao trong average_price

Với gian hàng có 100.000 sản phẩm, dòng `copy = prices[:]` tạo thêm một list mới gồm 100.000 phần tử.

Hàm không cần bản sao này vì chỉ đọc từng mức giá để cộng dồn vào biến tổng chứ không sửa gì trên `prices`. Bộ nhớ phụ trước khi sửa là `O(n)`, sau khi bỏ bản sao đi thì còn `O(1)`.

## 4. ZeroDivisionError và cách sửa

Khi gọi `average_price([])`, danh sách rỗng có độ dài bằng 0 nên phép chia `total / len(copy)` trở thành chia cho 0 và gây lỗi `ZeroDivisionError`.

Cách sửa: kiểm tra ngay đầu hàm `if len(prices) == 0: return None` trước khi cộng tổng và thực hiện phép chia.

## 5. discounted = prices có tạo list mới không; lệnh làm giảm giá niêm yết

Sau lệnh `discounted = prices`, `discounted` và `prices` không phải hai list khác nhau mà cùng là hai tên trỏ vào chung một list trong bộ nhớ.

Dòng `discounted[i] = discounted[i] * (100 - percent) // 100` ghi đè giá đã giảm trực tiếp lên từng phần tử thứ i của list chung đó nên giá niêm yết trong `prices` cũng bị giảm theo.

## 6. Cách viết cheapest_after_discount với bộ nhớ phụ O(1)

```python
def cheapest_after_discount(prices, percent):
    lowest = prices[0] * (100 - percent) // 100
    for i in range(1, len(prices)):
        after = prices[i] * (100 - percent) // 100
        if after < lowest:
            lowest = after
    return lowest
```

Không cần tạo list giá sau giảm vì kết quả chỉ cần lấy một mức giá thấp nhất cuối cùng chứ không cần lưu lại giá giảm của từng sản phẩm. Ở mỗi lượt chỉ cần tính giá giảm vào biến đơn `after`, nếu nhỏ hơn `lowest` thì cập nhật lại `lowest` là đủ.

## 7. Bảng độ phức tạp sau khi sửa

| Hàm | Thời gian | Bộ nhớ phụ |
|---|---|---|
| `top_prices` | `O(n log n)` | `O(n)` |
| `average_price` | `O(n)` | `O(1)` |
| `cheapest_after_discount` | `O(n)` | `O(1)` |
