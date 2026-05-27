# Phân tích tác động của các loại độ phủ mã nguồn

## 1. Vì sao Line Coverage cao vẫn có thể còn bug logic?

Line Coverage cho biết có bao nhiêu dòng code đã được chạy khi test. Tuy nhiên, việc một dòng code được chạy không có nghĩa là mọi trường hợp logic của dòng đó đã được kiểm tra.

Ví dụ, một câu lệnh `if/else` có thể chỉ chạy vào nhánh `if`, còn nhánh `else` chưa được test. Vì vậy dự án vẫn có thể còn bug logic dù Line Coverage đạt 90%.

---

## 2. Phân biệt Line Coverage và Branch Coverage

| Line Coverage | Branch Coverage |
|---|---|
| Đo số dòng code đã chạy | Đo số nhánh logic đã chạy |
| Chỉ quan tâm dòng lệnh | Quan tâm cả điều kiện true/false |
| Có thể cao dù chưa test đủ logic | Kiểm tra đầy đủ các hướng xử lý |

---

## 3. Vì sao Branch Coverage quan trọng hơn?

Branch Coverage giúp phát hiện lỗi trong các điều kiện như:

- if/else
- switch-case
- try/catch
- vòng lặp

Nếu chỉ kiểm tra Line Coverage, hệ thống có thể chỉ test các trường hợp thành công mà bỏ sót các trường hợp thất bại hoặc dữ liệu đặc biệt.

Branch Coverage giúp đảm bảo tất cả các nhánh logic đều được kiểm thử.

---

## 4. Ví dụ 1

```java
if (total >= 1000000) {
    discount = 0.1;
}
Nếu chỉ test:

calculateDiscount(1500000);

thì Line Coverage cao nhưng chưa kiểm tra trường hợp:

calculateDiscount(500000);

Branch Coverage sẽ phát hiện nhánh false chưa được test.
```

## 5. Ví dụ 2
```java
   if (status.equals("PENDING")) {
   cancelOrder();
   } else {
   throw new IllegalStateException();
   }

Nếu chỉ test:

cancelOrder("PENDING");

thì chưa kiểm tra các trạng thái khác như:

cancelOrder("SHIPPED");

Branch Coverage sẽ yêu cầu kiểm tra cả hai nhánh true và false.
```

=> Line Coverage cao không đảm bảo phần mềm ít lỗi. Branch Coverage quan trọng hơn vì giúp kiểm tra đầy đủ các nhánh logic và phát hiện lỗi tiềm ẩn tốt hơn.