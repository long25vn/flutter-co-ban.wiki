# Cơ chế ứng dụng Counter mặc định

<p align="center">
  <img width="320" src="https://i.imgur.com/RibMXjJ.png">
</p>

> Ấn nút `Cộng` -> số tăng một đơn vị


***
# Widget tree

> Widget Tree là cấu trúc đại diện cho toàn bộ ứng dụng. tương tự với DOM trong trang web.

Vai trò như Mục lục của cuốn sách, widget tree thể hiện toàn bộ các widget được dùng, vị trí và thứ tự các widget được đặt.

<p align="center">
  <img width="880" src="https://i.imgur.com/RAfErHL.png">
</p>


```dart
Center(
    child: Column(
        mainAxisAlignment: MainAxisAlignment.center,
        children: <Widget>[
        Text(
            'You have pushed the button this many times:',
        ),
        Text(
            '$_counter',
            style: Theme.of(context).textTheme.display1,
        ),
        ],
    ),
),
```

Trong ví dụ trên, `Column` là cha của 2 widget `Text` nhưng lại là con của `Center`.


***

# Khái niệm `state` và `data`
Thường dễ nhầm lẫn (và thường được hiểu là dữ liệu bên trong widget)

📌 `Data` trong Flutter Widget là immutable - bất biến.
> Widget có thể lưu trữ `data` và `data` đó không đổi.

📍 Stateful Widget có chứa `mutable data` ?
> Stateful Widget được liên kết với một `State Object` , Object này mới là nơi chứa dữ liệu `mutable data` , bản thân Widget không chứa `mutable data`.





# Stateless Widget




In Flutter, you’ll create many instances of the same widgets. Many built-in widgets have both regular constructors and const constructors. Immutable instances of widgets are more performant, so you should always use const when you can. Flutter makes this easy on you by letting you omit the new and const key words altogether. The framework will infer which one to use, and always use const when it can.

