
<p align="center">
  <img width="720" src="https://flutter.dev/assets/ui/layout/pavlova-diagram-8b3d410640d9b3575d69c0724203c5dff6814fdd1a57546a5f65f98254077a92.png">
</p>

#### Các Thuộc tính của Row:
 
```dart
  Row({
    Key key,
    MainAxisAlignment mainAxisAlignment = MainAxisAlignment.start,
    MainAxisSize mainAxisSize = MainAxisSize.max,
    CrossAxisAlignment crossAxisAlignment = CrossAxisAlignment.center,
    TextDirection textDirection,
    VerticalDirection verticalDirection = VerticalDirection.down,
    TextBaseline textBaseline,
    List<Widget> children = const <Widget>[],
  })
```

#### Các Thuộc tính của Column:
 
```dart
Column({
    Key key,
    MainAxisAlignment mainAxisAlignment = MainAxisAlignment.start,
    MainAxisSize mainAxisSize = MainAxisSize.max,
    CrossAxisAlignment crossAxisAlignment = CrossAxisAlignment.center,
    TextDirection textDirection,
    VerticalDirection verticalDirection = VerticalDirection.down,
    TextBaseline textBaseline,
    List<Widget> children = const <Widget>[],
  })
```

### Ví dụ

<table>
<tr>
<td width="50%">

```dart

Row(
  children: [
    Container(
      color: Colors.yellow,
      child: FlutterLogo(
        size: 60.0,
      ),
    ),
    Container(
      color: Colors.blue,
      child: FlutterLogo(
        size: 60.0,
      ),
    ),
    Container(
      color: Colors.red,
      child: FlutterLogo(
        size: 60.0,
      ),
    ),
  ],
)
```
</td>
<td width="50%">
<p align="center">
  <img width="240" src="https://i.imgur.com/8yKQDEd.png">
</p>
</td>
</tr>
<tr>
<td width="50%">

```dart
Column(
  children: [
    Container(
      color: Colors.orange,
      child: FlutterLogo(
        size: 60.0,
      ),
    ),
    Container(
      color: Colors.blue,
      child: FlutterLogo(
        size: 60.0,
      ),
    ),
    Container(
      color: Colors.purple,
      child: FlutterLogo(
        size: 60.0,
      ),
    ),
  ],
)
```
</td>
<td width="50%">
<p align="center">
  <img width="100" src="https://i.imgur.com/Q7I9ZWR.png">
</p>
</td>
</tr>
</table>


***


### mainAxisAlignment


![https://i.imgur.com/HzkOi5l.png](https://i.imgur.com/HzkOi5l.png)


```dart
Row(
  mainAxisAlignment: MainAxisAlignment.start, // Tùy chọn thay đổi
  children: <Widget>[
    Text(
      "Open",
      style: TextStyle(color: Colors.black, fontSize: 24),
    ),
    Text(
      "Open",
      style: TextStyle(color: Colors.black, fontSize: 24),
    ),
    Text(
      "Open",
      style: TextStyle(color: Colors.black, fontSize: 24),
    ),
    Text(
      "Open",
      style: TextStyle(color: Colors.black, fontSize: 24),
    ),
  ],
),


```
<p align="center">
  <img width="340" src="https://i.imgur.com/IK3NyXO.png">
</p>


***
### crossAxisAlignment

![https://i.imgur.com/GjJBl1e.png](https://i.imgur.com/GjJBl1e.png)


```dart
Row(
mainAxisAlignment: MainAxisAlignment.spaceEvenly, // Tùy chọn thay đổi
crossAxisAlignment: CrossAxisAlignment.start, // Tùy chọn thay đổi
textBaseline: TextBaseline.ideographic, // Tùy chọn thay đổi
  children: <Widget>[
    Text(
      "Open",
      style: TextStyle(color: Colors.black, fontSize: 24),
    ),
    Text(
      "Open",
      style: TextStyle(color: Colors.black, fontSize: 24),
    ),
    Text(
      "Open",
      style: TextStyle(color: Colors.black, fontSize: 24),
    ),
    Text(
      "Open",
      style: TextStyle(color: Colors.black, fontSize: 24),
    ),
  ],
),


```

<p align="center">
  <img width="340" src="https://i.imgur.com/nZOcWqB.png">
</p>