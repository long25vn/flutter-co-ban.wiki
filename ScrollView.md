### 🎯 [LÝ THUYẾT]

> Widget có thể cuộn.

`ListView`, `GridView`, `PageView`, `CustomScrollView` đều là ScrollView.

Để so sánh: 
* `ListView` là widget có thể cuộn được sử dụng phổ biến nhất, vì nó chỉ sắp xếp các widget tuyến tính, (như cột hoặc hàng) nhưng có thể cuộn.
* `CustomScrollView` sẽ phức tạp hơn và cho phép tùy chỉnh nhiều hơn, ví dụ muốn sử dụng cả `grid` và `column` cùng một lúc, lúc này `slivers ` trong `CustomScrollView` sẽ cho phép điều đó.

> Về cơ bản, các Widget có thể cuộn hoạt động khá tương đương nhau, `sliver` là một phần của khu vực có thể cuộn, nhiều `slivers` sẽ tạo nên hiệu ứng cuộn.
