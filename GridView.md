### 🎯 [LÝ THUYẾT]
> `GridView` cơ bản là một `CustomScrollView` với một `SliverGrid ` duy nhất trong thuộc tính `CustomScrollView.slivers`.

`GridView.builder` tương tự với `ListView.builder`, chỉ gọi những widget children hiển thị trên màn hình. `itemCount` là giá trị khác null, cải thiện khả năng ước tính phạm vi cuộn tối đa. (thanh cuộn)

### 🎲  [CÁC THUỘC TÍNH]
 
```dart
GridView({
  Axis scrollDirection = Axis.vertical,
  bool reverse = false,
  ScrollController controller,
  bool primary,
  ScrollPhysics physics,
  bool shrinkWrap = false,
  EdgeInsetsGeometry padding,
  @required SliverGridDelegate gridDelegate, //控制子widget layout的委托
  bool addAutomaticKeepAlives = true,
  bool addRepaintBoundaries = true,
  double cacheExtent,
  List<Widget> children = const <Widget>[],
})
```

***

### :shipit: [VÍ DỤ]

```dart
GridView(
  gridDelegate: SliverGridDelegateWithFixedCrossAxisCount(
      crossAxisCount: 3, 
      childAspectRatio: 1.0 
  ),
  children:<Widget>[
    Icon(Icons.ac_unit),
    Icon(Icons.airport_shuttle),
    Icon(Icons.all_inclusive),
    Icon(Icons.beach_access),
    Icon(Icons.cake),
    Icon(Icons.free_breakfast)
  ]
),
```

<p align="center">
  <img width="320" src="https://i.imgur.com/6POLWdm.png">
</p>


****
```dart
GridView(
  padding: EdgeInsets.zero,
  gridDelegate: SliverGridDelegateWithMaxCrossAxisExtent(
      maxCrossAxisExtent: 120.0,
      childAspectRatio: 2.0 
  ),
  children: <Widget>[
    Icon(Icons.ac_unit),
    Icon(Icons.airport_shuttle),
    Icon(Icons.all_inclusive),
    Icon(Icons.beach_access),
    Icon(Icons.cake),
    Icon(Icons.free_breakfast),
  ],
),
```

<p align="center">
  <img width="320" src="https://i.imgur.com/k1QDMJw.png">
</p>

***

```dart
GridView.builder(
  itemCount: 11,
  gridDelegate:
  new SliverGridDelegateWithFixedCrossAxisCount(crossAxisCount: 3),
  itemBuilder: (BuildContext context, int index) {
    return new GestureDetector(
      child: new Card(
        elevation: 5.0,
        child: new Container(
          alignment: Alignment.center,
          child: new Text('Item $index'),
        ),
      ),
      onTap: () {
        showDialog(
          barrierDismissible: false,
          context: context,
          child: new CupertinoAlertDialog(
            title: new Column(
              children: <Widget>[
                new Text("GridView"),
                new Icon(
                  Icons.favorite,
                  color: Colors.green,
                ),
              ],
            ),
            content: new Text("Selected Item $index"),
            actions: <Widget>[
              new FlatButton(
                  onPressed: () {
                    Navigator.of(context).pop();
                  },
                  child: new Text("OK"))
            ],
          ),
        );
      },
    );
  })
```
<p align="center">
  <img width="320" src="https://i.imgur.com/Jtvl2Az.png">
</p>


*** 

<p align="center">
  <img width="320" src="https://raw.githubusercontent.com/letsar/flutter_staggered_grid_view/master/doc/images/example_01.PNG">
</p>

Tham khảo [https://pub.dev/packages/flutter_staggered_grid_view#-readme-tab-](https://pub.dev/packages/flutter_staggered_grid_view#-readme-tab-)


