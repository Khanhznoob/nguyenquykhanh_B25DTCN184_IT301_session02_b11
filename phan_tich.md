
# PHÂN TÍCH BÀI GIẢM GIÁ SHOPEE

## 1. Phân tích Input/Output

### 1.1. discounted_price(price, percent)

- Input:
  - price: số nguyên, giá sản phẩm
  - percent: số nguyên, phần trăm giảm
- Output:
  - Giá mới sau khi giảm và làm tròn xuống nghìn đồng
- Nếu percent nhỏ hơn 1 hoặc lớn hơn 90: báo ValueError
- Nếu giá sau giảm thấp hơn 1.000 đồng: trả về 1.000 đồng

### 1.2. apply_discount_in_place(prices, percent)

- Input:
  - prices: list số nguyên
  - percent: số nguyên
- Output:
  - None
  - Thay đổi trực tiếp giá trong list ban đầu
- Nếu percent không hợp lệ: báo ValueError và không sửa list
- Nếu list rỗng: không thay đổi gì và trả về None

### 1.3. discounted_copy(prices, percent)

- Input:
  - prices: list số nguyên
  - percent: số nguyên
- Output:
  - Một list mới chứa giá sau giảm
  - List ban đầu không thay đổi
- Nếu percent không hợp lệ: báo ValueError
- Nếu list rỗng: trả về list rỗng

### 1.4. total_after_discount(prices, percent)

- Input:
  - prices: list số nguyên
  - percent: số nguyên
- Output:
  - Một số nguyên là tổng giá sau giảm
- Không tạo list mới
- Nếu percent không hợp lệ: báo ValueError
- Nếu list rỗng: trả về 0

## 2. Thiết kế giải pháp

### 2.1. Công thức làm tròn

Giá sau giảm được tính bằng phép chia nguyên:

Giá giảm = price * (100 - percent) // 100

Làm tròn xuống nghìn đồng:

Giá mới = Giá giảm // 1000 * 1000

Nếu giá mới nhỏ hơn 1.000 thì lấy 1.000

Ví dụ giảm 15%:

- 259.000 đồng: 220.150 -> 220.000 đồng
- 99.000 đồng: 84.150 -> 84.000 đồng
- 1.500 đồng: 1.275 -> 1.000 đồng

### 2.2. Cách hoạt động của từng hàm

- discounted_price: kiểm tra phần trăm, tính giá mới và làm tròn
- apply_discount_in_place: duyệt từng phần tử và thay đổi trực tiếp giá trong list
- discounted_copy: tạo list mới rồi thêm từng giá đã giảm vào list mới
- total_after_discount: cộng dồn giá mới vào biến total

### 2.3. Bộ nhớ của các hàm

**Hàm apply_discount_in_place**

Trước khi gọi: prices ---> [259000, 99000, 1490000, 1500]

Sau khi gọi:
prices ---> [220000, 84000, 1266000, 1000]


**Hàm discounted_copy**

Trước khi gọi:

prices ---> [259000, 99000, 1490000, 1500]

Sau khi gọi:

prices ---> [259000, 99000, 1490000, 1500]

result ---> [220000, 84000, 1266000, 1000]


**Hàm total_after_discount**

Trước khi gọi:

prices ---> [259000, 99000, 1490000, 1500]

Sau khi gọi:

prices ---> [259000, 99000, 1490000, 1500]

total = 1571000

Chỉ có 1 list trong bộ nhớ, kết quả chỉ là một số nguyên

## 3. Kiểm tra phần trăm giảm

Hàm discounted_price kiểm tra percent ở đầu hàm

Trong discounted_copy với 200.000 sản phẩm, discounted_price được gọi 200.000 lần nên phần kiểm tra cũng chạy 200.000 lần

Việc kiểm tra này không làm thay đổi Big-O vì mỗi lần kiểm tra chỉ mất thời gian O(1)

Hàm apply_discount_in_place kiểm tra percent trước khi duyệt list

Nếu phần trăm sai, chương trình báo ValueError ngay lập tức và chưa sửa bất kỳ giá nào

Do đó list không bị giảm giá một nửa

## 4. Độ phức tạp Big-O

Gọi n là số sản phẩm

- discounted_price:
  - Thời gian: O(1)
  - Bộ nhớ phụ: O(1)

- apply_discount_in_place:
  - Thời gian: O(n)
  - Bộ nhớ phụ: O(1)

- discounted_copy:
  - Thời gian: O(n)
  - Bộ nhớ phụ: O(n)
  - Vì phải tạo list mới chứa n giá sau giảm

- total_after_discount:
  - Thời gian: O(n)
  - Bộ nhớ phụ: O(1)
  - Vì chỉ dùng một biến total để cộng dồn

## 5. So sánh bộ nhớ

Với 200.000 sản phẩm:
- discounted_copy tạo thêm 200.000 phần tử trong list mới
- apply_discount_in_place không tạo thêm list
- total_after_discount không tạo thêm list

