Library

```dart
import 'package:sqflite/sqflite.dart';
```

```dart
initDb() async {
    io.Directory documentsDirectory = await getApplicationDocumentsDirectory();
    String path = join(documentsDirectory.path, "main.db");
    print(path);
    var theDb = await openDatabase(path, version: 1, onCreate: _onCreate);
    return theDb;
  }
```

Thư mục lưu trữ

```
/data/user/0/your_app_id/app_flutter/main.db
```
Cách lấy `your_app_id` 👍 

![](https://i.imgur.com/jchavtO.png)

![](https://i.imgur.com/g0FmHL4.png)

## Cách truy cập thư mục chứa `main.db`

- Install adb

    `brew cask install android-platform-tools`

- Start using adb

    `adb devices`

- Truy cập

```
➜  ~ adb shell
generic_x86_arm:/ $
```

- Đến đường dẫn chứa file

```
/data/user/0/com.example.demo_temp/app_flutter/
```