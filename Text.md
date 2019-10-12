
[![](https://i.imgur.com/xSk6FUT.png)](https://flutter.dev/docs/development/ui/widgets/text)

#### Các Thuộc tính của Text:
 
```dart
 Text(this.data, {
    Key key,
    this.style,
    this.textAlign,
    this.textDirection,
    this.locale,
    this.softWrap,
    this.overflow,
    this.textScaleFactor,
    this.maxLines,
    this.semanticsLabel,
  })
```

#### Ví dụ

<table>
<tr>
<td >

```dart

Text("Hello World1"),
Text(
  "TextStyle with fontWeight",
  style: TextStyle(
    fontSize: 20,
    color: Colors.red,
    fontWeight: FontWeight.w700,
  ),
),
Text(
  "TextStyle with fontStyle",
  style: TextStyle(
    fontSize: 20,
    color: Colors.lightBlue,
    fontStyle: FontStyle.italic,
  ),
),
Text(
  "TextStyle with easy parameters",
  style: TextStyle(
    color: Colors.black,
    fontSize: 22.0,
    background: Paint()
      ..color = Color(0xffc7e5b4)
      ..style = PaintingStyle.fill,
  ),
),
Text(
  "TextStyle with foreground",
  style: TextStyle(
      fontSize: 40,
      foreground: Paint()
        ..color = Color(0xffA8CBFD)
        ..strokeWidth = 1
        ..style = PaintingStyle.stroke),
),

```

</td>
<td>
<p align="center">
  <img width="480" src="https://i.imgur.com/QhnKLFU.png">
</p>
</td>
</tr>

<tr>
<td >

```dart
Text(
  "TextStyle with letterSpacing 20",
  style: TextStyle(
    fontSize: 16,
    color: Colors.black,
    background: 
    Paint()..color = Colors.green,
    letterSpacing: 10,
  ),
),
Text(
  "TextStyle with wordSpacing 20",
  style: TextStyle(
      fontSize: 16,
      color: Colors.black,
      background: 
      Paint()..color = Colors.red,
      wordSpacing: 20),
),
Text(
  "TextStyle with Shadow",
  style: TextStyle(
    fontSize: 30, 
    color: Colors.blueGrey, 
    shadows: [
      Shadow(color: Colors.red, 
      offset: Offset(1, 2), 
      blurRadius: 2)
  ]),
),
Text(
  "TextStyle with Shadow",
  style: TextStyle(fontSize: 30, color: 
  Colors.red, shadows: [
    Shadow(
        color: Colors.black, 
        offset: Offset(1, 4), 
        blurRadius: 1),
    Shadow(
        color: Colors.blueGrey, 
        offset: Offset(2, 1), 
        blurRadius: 2)
  ]),
),

```

</td>
<td>
<p align="center">
  <img width="480" src="https://i.imgur.com/GajUIAx.png">
</p>
</td>
</tr>


<tr>
<td>

```dart

Text(
  "TextStyle with decoration underline",
  style: TextStyle(
  fontSize: 20,
  background: 
  Paint()..color = Colors.green,
  decoration: TextDecoration.underline,
  decorationColor: Colors.red,
  decorationStyle: 
  TextDecorationStyle.wavy),
),
Text(
  "TextStyle with decoration lineThrough",
  style: TextStyle(
  fontSize: 20,
  background: 
  Paint()..color = Colors.blueAccent,
  decoration: TextDecoration.lineThrough,
  decorationColor: Colors.black,
  decorationStyle: 
  TextDecorationStyle.double),
),
Text(
  "Flutter open: 
  TextStyle with fontFamily",
  style: TextStyle(
    fontFamily: "manigu", 
    fontSize: 40, color: 
    Colors.red),
),
Container(
  constraints: 
  BoxConstraints.expand(height: 40),
  color: Colors.blue,
  child: Text(
  "TextAlign end",
  style: TextStyle(
  background: 
  Paint()..color = Colors.red),
  textAlign: TextAlign.end,
  ),
),
Container(
  color: Colors.yellow,
  constraints: BoxConstraints.expand(
    height: 40, 
    width: 160),
  child: Text(
  "textDirection draw 
  from right to left",
  textDirection: TextDirection.rtl,
  ),
),


```

</td>
<td>
<p align="center">
  <img width="480" src="https://i.imgur.com/Baj1LmV.png">
</p>
</td>
</tr>


<tr>
<td>

```dart

Container(
  color: Colors.red,
  constraints: BoxConstraints.expand(
    height: 40, 
    width: 160),
  child: Text(
    "softWrap true Text 
    Text Text Text", 
    softWrap: true),
),
Container(
  color: Colors.blue,
  constraints: BoxConstraints.expand(
    height: 40, width: 160),
  child:
    Text(
    "softWrap false Text 
    Text Text Text", 
    softWrap: false),
),
Container(
  color: Colors.yellow,
  constraints: BoxConstraints.expand(
    height: 40, 
    width: 240),
  child: Text(
    "overflow TextOverflow.ellipsis:
    Text Text Text",
    softWrap: false,
    overflow: TextOverflow.ellipsis,
  ),
),
Container(
  color: Colors.redAccent,
  constraints: BoxConstraints.expand(
    height: 40, 
    width: 230),
  child: Text(
    "max lines = 1 content content 
    content content content",
    maxLines: 1,
    overflow: TextOverflow.ellipsis,
  ),
),
Text(
  "textScaleFactor = 1 fontSize = 16 ",
  style: TextStyle(
    fontSize: 16, 
    color: Colors.blue),
  textScaleFactor: 1,
),
Text(
  "textScaleFactor = 1.5 fontSize = 20 ",
  style: TextStyle(
    fontSize: 16, 
  color: Colors.red),
  textScaleFactor: 1.2,
),

```

</td>
<td>
<p align="center">
  <img width="480" src="https://i.imgur.com/nIihI3Y.png">
</p>
</td>
</tr>

</table>


[![](https://i.imgur.com/WNYacUo.png)](https://youtu.be/rykDVh-QFfw)
