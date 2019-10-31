### 📝 [MINH HỌA]

> `Navigator.push()` và `Navigator.pop()`

Màn 1 => push => màn 2 : Màn 2 sẽ có hiệu ứng phủ lên màn 1 ( page moving into view)

Màn 2 => pop => màn 1 : Màn 2 sẽ có hiệu ứng trượt khỏi màn hình, màn 1 ở dưới. ( page moving out of view)

![](https://i.imgur.com/VqFtDtW.png)

### 📌 [NGUYÊN TẮC]
![](https://i.imgur.com/USmwVdY.png)

> `Navigator` quản lý các `children - page` theo cấu trúc `stack` - xếp chồng. Chúng hoạt động theo nguyên tắc "last in, first out" , đưa vào ngăn chứa trước thì lấy ra sau, đưa vào ngăn chứa sau thì lấy ra trước.

* Minh họa thực tế, khi một được đưa vào `Stack`, rồi màn 2, rồi màn 3 -> bắt buộc phải quay trở lại màn 2, rồi mới trở lại màn 1 được.
* Nếu trường hợp trở lại màn một ngay lập tức được diễn ra, thì bản chất khi ấy, màn 1 đã xếp chồng lên màn 1,2,3 trước đó ( 1 < 2 < 3 < 1)

![](https://i.imgur.com/h08pFSS.png)


```dart
var value = await Navigator.pushNamed(context, "/detail-page");
```