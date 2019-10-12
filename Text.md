<table>
<tr>
<td width="50%">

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
            Text(
              "TextStyle with letterSpacing 4",
              style: TextStyle(
                fontSize: 16,
                color: Colors.black,
                background: Paint()..color = Colors.green,
                letterSpacing: 4,
              ),
            ),
            SizedBox(
              height: 10,
            ),
            Text(
              "TextStyle with letterSpacing 20",
              style: TextStyle(
                fontSize: 16,
                color: Colors.black,
                background: Paint()..color = Colors.green,
                letterSpacing: 10,
              ),
            ),
            Text(
              "TextStyle with wordSpacing 1",
              style: TextStyle(
                  fontSize: 16,
                  color: Colors.black,
                  background: Paint()..color = Colors.red,
                  wordSpacing: 1),
            ),
            Text(
              "TextStyle with wordSpacing 20",
              style: TextStyle(
                  fontSize: 16,
                  color: Colors.black,
                  background: Paint()..color = Colors.red,
                  wordSpacing: 20),
            ),
            SizedBox(height: 10),
            Text(
              "TextStyle with Shadow",
              style: TextStyle(fontSize: 30, color: Colors.blueGrey, shadows: [
                Shadow(color: Colors.red, offset: Offset(1, 2), blurRadius: 2)
              ]),
            ),
            Text(
              "TextStyle with Shadow",
              style: TextStyle(fontSize: 30, color: Colors.red, shadows: [
                Shadow(
                    color: Colors.black, offset: Offset(1, 4), blurRadius: 1),
                Shadow(
                    color: Colors.blueGrey, offset: Offset(2, 1), blurRadius: 2)
              ]),
            ),

```

</td>
<td width="50%">
<p align="center">
  <img width="240" src="https://i.imgur.com/4oyXq5e.png">
</p>
</td>
</tr>

</table>
