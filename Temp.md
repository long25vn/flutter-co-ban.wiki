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

# Stateless Widget






