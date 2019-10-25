## Sự khác biệt cốt lõi giữa StatlessWidget và StatefulWidget là gì?
> Stateless Widget không thể re-run build() khi các thuộc tính của nó thay đổi.

⚠️ Mặc dù vẫn có thể thêm, thay đổi các thuộc tính vào widget, nhưng Flutter không bao giờ chạy lại khi có những thay đổi đó.

❓ Sự khác biệt giữa `Input Data` và `Internal Data` trong Widget?
> `Input Data` nhận thay đổi thông qua `constructor`, nếu có dữ liệu thay đổi, nó thay đổi -> Widget được rebuild()
Tất cả các widget (cả Stateful và Stateless) có thể nhận dữ liệu thông qua `constructor`. Nhưng chỉ StatefulWidget mới có các thuộc tính có thể thay đổi giá trị và re-run build().

❓ Tại sao cần gọi hàm `setState(() {})` trong Stateful Widget mà không `set` thẳng `value`
> Nếu không có `setState(() {})`,  Widget vẫn thay đổi giá trị thuộc tính nhưng nó sẽ không re-run `build() method`, vì vậy, việc thay đổi đó ko phản ánh lên màn hình. `setState` là một `trigger` thông báo cho Flutter re-run build() method.

## Chuyển từ Stateless sang Stateless

```dart
class MyApp extends StatelessWidget {
  var questionIndex = 0;

  void answerQuestion() {
    questionIndex = questionIndex + 1;
    print(questionIndex);
  }

  @override
  Widget build(BuildContext context) {
    var questions = [
      'What\'s your favorite color?',
      'What\'s your favorite animal?',
    ];
    return MaterialApp(
      home: Scaffold(
        appBar: AppBar(
          title: Text('My First App'),
        ),
        body: Column(
          children: [
            Text(
              questions[questionIndex],
            ),
            RaisedButton(
              child: Text('Answer 1'),
              onPressed: answerQuestion,
            ),
            RaisedButton(
              child: Text('Answer 2'),
              onPressed: () => print('Answer 2 chosen!'),
            ),
            RaisedButton(
              child: Text('Answer 3'),
              onPressed: () {
                // ...
                print('Answer 3 chosen');
              },
            ),
          ],
        ),
      ),
    );
  }
}

```

```dart

class MyApp extends StatefulWidget {

  @override
  State<StatefulWidget> createState() {
    return MyAppState();
  }
}


class MyAppState extends State<MyApp> {
  var questionIndex = 0;

  void answerQuestion() {
    setState(() {
      questionIndex = questionIndex + 1;
    });
    print(questionIndex);
  }

  @override
  Widget build(BuildContext context) {
    var questions = [
      'What\'s your favorite color?',
      'What\'s your favorite animal?',
    ];
    return MaterialApp(
      home: Scaffold(
        appBar: AppBar(
          title: Text('My First App'),
        ),
        body: Column(
          children: [
            Text(
              questions[questionIndex],
            ),
            RaisedButton(
              child: Text('Answer 1'),
              onPressed: answerQuestion,
            ),
            RaisedButton(
              child: Text('Answer 2'),
              onPressed: () => print('Answer 2 chosen!'),
            ),
            RaisedButton(
              child: Text('Answer 3'),
              onPressed: () {
                // ...
                print('Answer 3 chosen');
              },
            ),
          ],
        ),
      ),
    );
  }
}


```

![](https://i.imgur.com/kxos6Ot.png)