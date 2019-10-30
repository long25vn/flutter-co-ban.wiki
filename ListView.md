[![](https://i.imgur.com/arbYb9a.png)](https://www.youtube.com/watch?v=KJpkjHGiI5A)

### :dart: [LÝ THUYẾT]

> `ListView` tương tự như `Column` và `Row`, nó hiển thị các `widget` trải theo một dòng (ngang hoặc dọc).
NHƯNG, nó có thể "cuộn" được. Rất hữu ích khi có số lượng `children` không xác định, có thể có nhiều phần tử hoặc không có phần tử nào.
```dart
ListView(
  padding: const EdgeInsets.all(8),
  children: <Widget>[
    Container(
      height: 50,
      color: Colors.amber[600],
      child: const Center(child: Text('Entry A')),
    ),
    Container(
      height: 50,
      color: Colors.amber[500],
      child: const Center(child: Text('Entry B')),
    ),
    Container(
      height: 50,
      color: Colors.amber[100],
      child: const Center(child: Text('Entry C')),
    ),
  ],
)
```

Ngoài hàm `ListView` mặc định còn có `ListView.builder`, `ListView.separated` và `ListView.custom`.
* `ListView` mặc định: Flutter sẽ build tất cả các Widget children và sau đó `render`.
* `ListView.builder`: thực hiện một hàm `callback` bên trong thuộc tính `itemBuilder`, và hàm `callback` đó trả về Widget.
Phương thức build này khiến chương trình trở nên tối ưu hơn trong trường hợp danh sách có số lượng phần tử lớn, hoặc vô hạn, Flutter sẽ chỉ `render` các phẩn tử sẽ hiển thị trên màn hình trước, kéo đến đâu, `render` đến đó. Trường hợp này phổ biến ở các ứng dụng mạng xã hội như Facebook, Twitter, Instagram, không thể render toàn bộ ngay khi vào trang.
* `ListView.separated`: tương tự `ListView.builder` nhưng cần 2 phương thức build, 1 để tạo danh sách phần tử, 1 để tạo phần phân cách giữa các phần tử đó.
* `ListView.custom`: Cung cấp khả năng tùy biến nhiều hơn, vì vậy cũng khó sử dụng hơn. Sử dụng trong trường hợp danh sách của bạn có những phần tử khác biệt với những phần tử còn lại (ví dụ, trong một danh sách Container đỏ, cần một Container vàng xem giữa).


-----

### :shipit: [VÍ DỤ]

<p align="center">
  <img width="320" src="https://i.imgur.com/90iV7zG.jpg">
  <img width="320" src="https://i.imgur.com/iMhZZJt.png">
</p>

```dart
  @override
  Widget build(BuildContext context) {
    List<String> names = ['Alpha', 'Beta', 'Cupcake', 'Donut', 'Eclair',
    'Froyo', 'Ginger bread', 'Honey comb', 'Ice cream sandwich', 'Jelly bean',
    'Kitkat', 'Lollipop', 'Marshmallow', 'Nougat', 'Oreo', 'Pie'
    ];
    return MaterialApp(
      debugShowCheckedModeBanner: false,
      home: Scaffold(
        appBar: AppBar(title: Text('ListView')),
          body: Center(
            child:
               ListView.builder(
                itemCount: names.length,
                itemBuilder: (BuildContext context, int position) {
                  var name = names[position];
                  return ListTile(title: Text(name));
                }),
          )),
    );
  }

---

ListView.builder(
  itemCount: 100,
  itemExtent: 50.0,
  itemBuilder: (BuildContext context, int index) {
    return ListTile(title: Text("$index"));
  }
)
```

### Divider

<p align="center">
  <img width="320" src="https://i.imgur.com/qikJgCv.jpg">
  <img width="320" src="https://i.imgur.com/B7uSZh4.png">
</p>

```dart
ListView.separated(
    itemBuilder: (BuildContext context, int position) {
      var name = names[position];
      return ListTile(title: Text(name));
    },
    separatorBuilder: (BuildContext context, int index) =>
        Divider(),
    itemCount: names.length),


---

ListView.separated(
  padding: const EdgeInsets.all(8),
  itemCount: 100,
  itemBuilder: (BuildContext context, int index) {
    return ListTile(title: Text("$index"));
  },
  separatorBuilder: (BuildContext context, int index) {
    return index%2==0?Divider(color: Colors.blue,):Divider(color: Colors.red,);
  },
)
```

### Card

<a href="https://imgur.com/HO0D2Cx"><img src="https://i.imgur.com/HO0D2Cx.jpg" title="source: imgur.com" /></a>

```dart
ListView.builder(
  itemCount: names.length,
  itemBuilder: (BuildContext context, int position) {
    var name = names[position];
    return Card(margin: EdgeInsets.fromLTRB(8, 4, 8, 4),child: ListTile(title: Text(name)));
  })
```

------









