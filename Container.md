[![](https://i.imgur.com/jJCJJ5y.png)](https://www.youtube.com/watch?v=c1xLMaTUWCY)


Thuộc tính 
```dart
Container({
    Key key,
    this.alignment,
    this.padding,
    Color color,
    Decoration decoration,
    this.foregroundDecoration,
    double width,
    double height,
    BoxConstraints constraints,
    this.margin,
    this.transform,
    this.child,
  })
```


<table>
<tr>
<td width="50%">

```dart

Container(
    color: Colors.blue,
    width: 200.0,
    height: 100.0,
),
```
</td>
<td width="50%">
<p align="center">
  <img width="120" src="https://i.imgur.com/stcr1Ot.png">
</p>
</td>
</tr>

<tr>
<td width="50%">

```dart

Container(
    child: Text("This is text"),
    color: Colors.blue,
    width: 240.0,
    height: 120.0,
),

```

</td>
<td width="50%">
<p align="center">
  <img width="240" src="https://i.imgur.com/cA5n2Zt.png">
</p>
</td>
</tr>

<th>
Align
</th>

<tr>
<td width="50%">

```dart

Container(
    child: Align(
    alignment: Alignment.topRight,
    child: Text("This is a text"),
    ),
    color: Colors.blue,
    width: 240.0,
    height: 120.0,
),

```

</td>
<td width="50%">
<p align="center">
  <img width="240" src="https://i.imgur.com/FKI32ef.png">
</p>
</td>
</tr>


<tr>
<td width="50%">

```dart

Container(
    child: Align(
    alignment: Alignment(0, 0),
    child: Text("This is a text"),
    ),
    color: Colors.blue,
    width: 240.0,
    height: 120.0,
),

```

</td>
<td width="50%">
<p align="center">
  <img width="240" src="https://i.imgur.com/vJp8INR.png">
</p>
</td>
</tr>

<tr>
<td width="50%">

```dart

Container(
    child: Align(
    alignment: Alignment(0.3, 0.6),
    child: Text("This is a text"),
    ),
    color: Colors.blue,
    width: 240.0,
    height: 120.0,
),

```

</td>
<td width="50%">
<p align="center">
  <img width="240" src="https://i.imgur.com/B5sCPua.png">
</p>
</td>
</tr>


<th>
Padding
</th>


<tr>
<td width="50%">

```dart

Container(
    color: Colors.blue,
    padding: EdgeInsets.only(left: 10.0, right: 50.0, 
    top: 10, bottom: 30),
    child: Container(
        color: Colors.red,
        child: Text("this.padding"),
    ),
),

```

</td>
<td width="50%">
<p align="center">
  <img width="240" src="https://i.imgur.com/d16NDVs.png">
</p>
</td>
</tr>

<tr>
<td width="50%">

```dart

Container(
    color: Colors.blue,
    padding: EdgeInsetsDirectional.only(start: 100.0, 
    top: 100),
    child: Container(
        color: Colors.red,
        width: 100,
        height: 100,
    ),
),

```

</td>
<td width="50%">
<p align="center">
  <img width="240" src="https://i.imgur.com/A2XIRT3.png">
</p>
</td>

</tr>

<th>
Border-radius , Gradient , Circle
</th>


<tr>
<td width="50%">

```dart

 // Border-radius
  Container(
    constraints: BoxConstraints.expand(
        height: 50.0),
    padding: EdgeInsets.all(10),
    decoration: ShapeDecoration(
        shape: RoundedRectangleBorder(
          borderRadius: BorderRadius.all(
            Radius.circular(40.0),
          ),
        ),
        color: Colors.redAccent),
    child: Text("Bo cong các cạnh"),
  ),

  // Gradient
  Container(
    constraints: BoxConstraints.expand(height: 100.0),
    alignment: Alignment.center,
    padding: EdgeInsets.all(10),
    decoration: BoxDecoration(
        gradient: LinearGradient(
            colors: [Colors.white, Colors.black]),
        shape: BoxShape.rectangle),
    child: Text("Gradient"),
  ),

  // Hình tròn
  Container(
    alignment: Alignment.center,
    padding: EdgeInsets.all(50),
    decoration: BoxDecoration(
        color: Colors.indigo,
        shape: BoxShape.circle),
    child: Text("Sinh ra là một hình tròn"),
  ),


```

</td>
<td width="50%">
<p align="center">
  <img width="240" src="https://raw.githubusercontent.com/long25vn/flutter-tutorial/master/02_container/images/Screenshot_1569579876.png?token=AHRIZQFYFCAKEXH5ZJM5WSK5UGXQK">
</p>
</td>
</tr>

</table>
