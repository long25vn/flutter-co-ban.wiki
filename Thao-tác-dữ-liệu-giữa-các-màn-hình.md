### 📝 Ví dụ cơ bản

```dart
RaisedButton(
  child: Text('Go to second'),
  onPressed: () {
    Navigator.of(context).push(
      // Truyền dữ liệu cách đơn giản.
      MaterialPageRoute(
        builder: (context) =>
            SecondPage(data: 'Hello there from the first page!'),
      ),
    );
  },
)
```
[Source Code](https://github.com/long25vn/flutter-co-ban/blob/master/%5BLearn%5D/learn_008_pass_data_2/lib/main.dart)


![](https://i.imgur.com/KOAOphi.gif)