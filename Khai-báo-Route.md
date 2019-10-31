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
