### Widgets


> Mọi thứ trong ứng dụng Flutter đều là `Widget`, tất cả những thứ có thể thấy hoặc có thể tương tác - đều được gọi là `Widget`.
Từ những `widget` đơn giản như `Text`, `Button`, hay đến những `widget` chứa toàn bộ chương trình như `MaterialApp()`, `Screen Layouts`.

⚠️ Điều gì khiến 1 Object trong Dart trở thành một widget?
> Object trong Dart chỉ có thể sử dụng như Widgets nếu được extends từ StatelessWidget hoặc StatefulWidget và có một `build()` method.

Về cơ bản Widget có 4 loại:
* Visual (animations, hero)
* Structural (scaffold, container)
* Platform (cupertino)
* Interactive (text-form-field, flat-button)
-----


#### Một ứng dụng cực kỳ đơn giản Gồm 1 widget `Directionality` chứa một widget `Text`.
``` 
import 'package:flutter/material.dart';
void main() => runApp(new MyApp());
class MyApp extends StatelessWidget {
  @override
  Widget build(BuildContext ctxt) {
    return new Directionality(
        textDirection: TextDirection.ltr,
        child: new Text("Hello Flutter")
    );
  }
}
```
<p align="center">
  <img width="120" src="https://i.imgur.com/lalVtcI.png">
</p>

<p align="center">
  <img width="220" src="https://i.imgur.com/PpxFTut.png">
</p>

-----

#### Một ứng dụng khác gồm đầy đủ các thành phần cơ bản của một `MaterialApp`.


```
import 'package:flutter/material.dart';
void main() {
  runApp(
    new MaterialApp(
      title: 'Hello World App',
      home: new myApp(),
    )
  );
}
class myApp extends StatelessWidget {
  @override
  Widget build(BuildContext context) {
    return new Scaffold(
      appBar: new AppBar(
        title: new Text('Hello World App'),
      ),
      body: new Center(
        child: new Text(
          'Hello, world!'
        ),
      ),
    );
  }
}
```
<p align="center">
  <img width="460" src="https://i.imgur.com/OZShfna.png">
</p>

<p align="center">
  <img width="220" src="https://i.imgur.com/1N1PDuc.png">
</p>


