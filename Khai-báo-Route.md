### 🎲  Các phương thức của Navigator:

* pop
* popUntil
* canPop
* push
* pushNamed
* popAndPushNamed
* replace
* pushAndRemoveUntil

### 📌 Phương thức `pushNamed`

```dart
var value = await Navigator.pushNamed(context, "/detail-page");
```

Phương thức `pushNamed` cần 1 `route name` là String và một `BuildContext`. `PushNamed` trả về một đối tượng `Future`,
tức không đồng bộ, đợi giá trị và truyền về.



```dart
void main() {
  runApp(MaterialApp(
    title: 'Named Routes Demo',
    // Start the app with the "/" named route. In this case, the app starts
    // on the FirstScreen widget.
    initialRoute: '/',
    routes: {
      // When navigating to the "/" route, build the FirstScreen widget.
      '/': (context) => FirstScreen(),
      // When navigating to the "/second" route, build the SecondScreen widget.
      '/second': (context) => SecondScreen(),
      '/third': (context) => ThirdScreen()
    },
  ));
}
```

Khai báo và định nghĩa route thông qua việc bổ sung 2 thuộc tính trong `MaterialApp`: 
* `initialRoute`  - route đầu tiên hiển thị trên màn hình khi khởi tạo ứng dụng.
* `routes` - tên các route và widget được xây dựng khi điều hướng tới route.
⚠️ Khi sử dụnk `initialRoute`, không sử dụng thuộc tính `home`.

