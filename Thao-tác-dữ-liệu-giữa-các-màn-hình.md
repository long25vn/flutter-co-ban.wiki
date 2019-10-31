### 📝 Ví dụ cơ bản

```dart
RaisedButton(
  child: Text('Go to second'),
  onPressed: () {
    // Pushing a route directly, WITHOUT using a named route
    Navigator.of(context).push(
      // With MaterialPageRoute, you can pass data between pages,
      // but if you have a more complex app, you will quickly get lost.
      MaterialPageRoute(
        builder: (context) =>
            SecondPage(data: 'Hello there from the first page!'),
      ),
    );
  },
)
```

![](https://i.imgur.com/KOAOphi.gif)