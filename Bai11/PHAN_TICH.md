PHÂN TÍCH BÀI 11 – GIẢM GIÁ HÀNG LOẠT

1. Phân tích Input/Output
Hàm discounted_price(price, percent)

  - Input:
  - price: số nguyên, là giá gốc của một sản phẩm.
  - percent: số nguyên, phần trăm giảm giá từ 1 đến 90.
  - Output:
  - Trả về giá sau giảm, được làm tròn xuống đến hàng nghìn đồng.
  - Giá sau giảm không thấp hơn 1.000 đồng.
  - Nếu phần trăm không nằm trong khoảng 1 đến 90 thì báo lỗi ValueError.

Ví dụ:
- 259.000 đồng giảm 15% trả về 220.000.
- 99.000 đồng giảm 15% trả về 84.000.
- 1.500 đồng giảm 15% trả về 1.000.
- Giảm 95% báo lỗi.

Hàm apply_discount_in_place(prices, percent)

- Input:
- prices: list các số nguyên là giá sản phẩm.
- percent: phần trăm giảm giá.
- Output: Trả về None.
- Hàm sửa trực tiếp từng phần tử trong list ban đầu, không tạo list mới.
- Nếu phần trăm sai, báo lỗi trước khi sửa list nên giá gốc không bị thay đổi.
- Nếu list rỗng, hàm vẫn chạy bình thường và trả về None.

Hàm discounted_copy(prices, percent)

- Input:
- prices: list các số nguyên là giá sản phẩm.
- percent: phần trăm giảm giá.
- Output: Trả về một list mới chứa giá sau giảm theo đúng thứ tự.
- List ban đầu không bị thay đổi.
- Nếu list rỗng, trả về list rỗng.
- Nếu phần trăm sai, báo lỗi ValueError.

Hàm total_after_discount(prices, percent)

- Input:
- prices: list các số nguyên là giá sản phẩm.
- percent: phần trăm giảm giá.
- Output: Trả về một số nguyên là tổng giá sau giảm của tất cả sản phẩm.
- Không tạo list mới.
- Nếu list rỗng, trả về 0.
- Nếu phần trăm sai, báo lỗi ValueError.

2. Công thức làm tròn xuống

Công thức tính giá sau giảm:
```text
Giá tạm tính = price * (100 - percent) // 100
Giá sau làm tròn = (Giá tạm tính // 1000) * 1000
Nếu giá sau làm tròn nhỏ hơn 1000 thì lấy 1000.
```
Kiểm tra với mức giảm 15%:
- 259.000 đồng:
  - Giá tạm tính = 259000 * 85 // 100 = 220150.
  - Giá sau làm tròn = 220000.
- 99.000 đồng:
  - Giá tạm tính = 99000 * 85 // 100 = 84150.
  - Giá sau làm tròn = 84000.
- 1.500 đồng:
  - Giá tạm tính = 1500 * 85 // 100 = 1275.
  - Giá sau làm tròn = 1000.
Sử dụng phép chia nguyên // để làm tròn xuống, không dùng phép làm tròn gần nhất.

3. Thiết kế và bộ nhớ
Hàm apply_discount_in_place
Ban đầu có một list:
```text
prices ──────> [259000, 99000, 1490000, 1500]
```
Sau khi gọi hàm:
```text
prices ──────> [220000, 84000, 1266000, 1000]
```
Chỉ có một list trong bộ nhớ. Hàm sửa trực tiếp các phần tử trong list cũ và không tạo list mới. Giá gốc bị thay đổi.
Hàm discounted_copy
Trước khi gọi hàm:
```text
prices ──────> [259000, 99000, 1490000, 1500]
```
Sau khi gọi hàm:
```text
prices ──────> [259000, 99000, 1490000, 1500]

result ──────> [220000, 84000, 1266000, 1000]
```
Có hai list trong bộ nhớ. prices trỏ đến list cũ, result trỏ đến list mới. Vì vậy giá gốc không bị thay đổi.

Hàm total_after_discount

Trong quá trình tính tổng:

```text
prices ──────> [259000, 99000, 1490000, 1500]

total = 1571000
```

Chỉ có một list trong bộ nhớ. Hàm sử dụng một biến total để cộng dồn giá sau giảm, không tạo list mới.

4. Kiểm tra phần trăm và lỗi khi áp dụng
Hàm discounted_price kiểm tra phần trăm giảm giá ngay đầu hàm. Nếu giá trị không nằm trong khoảng 1 đến 90 thì báo lỗi ValueError.
Với 200.000 sản phẩm, trong discounted_copy, hàm discounted_price được gọi 200.000 lần. Vì vậy phần kiểm tra phần trăm bên trong hàm cũng chạy 200.000 lần.
Việc kiểm tra này không làm thay đổi Big-O vì mỗi lần kiểm tra chỉ mất thời gian O(1). Tổng thời gian vẫn là O(n).
Trong apply_discount_in_place, chương trình kiểm tra phần trăm trước vòng lặp. Nếu phần trăm sai, chương trình báo lỗi ngay trước khi sửa bất kỳ phần tử nào. Vì vậy không xảy ra trường hợp list bị giảm giá một nửa.

5. Độ phức tạp
Gọi n là số sản phẩm trong list.
discounted_price
- Thời gian: O(1), vì chỉ thực hiện một số phép tính và kiểm tra cố định.
- Bộ nhớ phụ: O(1).
apply_discount_in_place
- Thời gian: O(n), vì duyệt qua từng sản phẩm một lần.
- Bộ nhớ phụ: O(1), vì sửa trực tiếp list cũ, không tạo list mới.
discounted_copy
- Thời gian: O(n), vì duyệt qua n sản phẩm và tính giá mới.
- Bộ nhớ phụ: O(n), vì tạo list mới có n phần tử.
total_after_discount
- Thời gian: O(n), vì duyệt qua từng sản phẩm một lần.
- Bộ nhớ phụ: O(1), vì chỉ dùng biến tổng và không tạo list mới.

Bảng tổng hợp
| Hàm | Thời gian | Bộ nhớ phụ |
|---|---|---|
| discounted_price | O(1) | O(1) |
| apply_discount_in_place | O(n) | O(1) |
| discounted_copy | O(n) | O(n) |
| total_after_discount | O(n) | O(1) |

Với gian hàng có 200.000 sản phẩm, discounted_copy tạo thêm một list gồm 200.000 phần tử.
Màn hình Áp dụng không dùng discounted_copy rồi gán đè vì cách đó tạo thêm một list lớn, tốn bộ nhớ O(n). Thay vào đó, apply_discount_in_place sửa trực tiếp list cũ nên chỉ cần bộ nhớ phụ O(1).