### 🎯 [LÝ THUYẾT]

> Trong Flutter, các `screen` và `page` được gọi là các `route`.

> `Navigator` là một widget, quản lý các route, giúp thao tác chuyển giữa các màn hình.


### 📌 [LƯU Ý] `Navigator.push()` và `Navigator.pop()`

Màn 1 => push => màn 2 : Màn 2 sẽ có hiệu ứng phủ lên màn 1 ( page moving into view)

Màn 2 => pop => màn 1 : Màn 2 sẽ có hiệu ứng trượt khỏi màn hình, màn 1 ở dưới. ( page moving out of view)

![](https://i.imgur.com/USmwVdY.png)
![](https://i.imgur.com/h08pFSS.png)


### 📝 [VÍ DỤ]

![](https://i.imgur.com/VqFtDtW.png)

```dart
import 'package:flutter/material.dart';

void main() {
  runApp(MaterialApp(
    home: FirstRoute(),
  ));
}

class FirstRoute extends StatelessWidget {
  @override
  Widget build(BuildContext context) {
    return Scaffold(
      appBar: AppBar(
        title: Text('Màn số 1'),
      ),
      body: Center(
        child: RaisedButton(
          child: Text('Chuyển sang màn 2'),
          onPressed: () {
            Navigator.push(
              context,
              MaterialPageRoute(builder: (context) => SecondRoute()),
            );
          },
        ),
      ),
    );
  }
}

class SecondRoute extends StatelessWidget {
  @override
  Widget build(BuildContext context) {
    return Scaffold(
      appBar: AppBar(
        title: Text("Màn số 2"),
      ),
      body: Center(
        child: RaisedButton(
          onPressed: () {
            Navigator.pop(context);
          },
          child: Text('Quay về màn một'),
        ),
      ),
    );
  }
}
```

![](https://i.imgur.com/TYS04g0.gif)