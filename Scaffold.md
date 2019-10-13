```dart

Scaffold(
  appBar: AppBar(
    title: Text('Flutter Scaffold'),
  ),
  body: Center(
    child: Text("This is Homepage",
      style: TextStyle(
        color: Colors.black,
        fontSize: 40.0,
        fontStyle: FontStyle.italic,
      ),
    ),
  ),
  floatingActionButton: FloatingActionButton(
    onPressed: _incrementCounter,
    tooltip: 'Increment',
    child: Icon(Icons.add),
  ), // This trailing comma makes auto-formatting nicer for build methods.
);
```

<p align="center">
  <img width="320" src="https://i.imgur.com/heEicmm.png">
</p>


***

### floatingActionButton
``` dart
floatingActionButtonLocation:
  FloatingActionButtonLocation.centerDocked,
  floatingActionButton: FloatingActionButton(
    child: const Icon(Icons.add), onPressed: () {},),
  bottomNavigationBar: BottomAppBar(
    shape: CircularNotchedRectangle(),
    notchMargin: 4.0,
    child: new Row(
      mainAxisSize: MainAxisSize.max,
      mainAxisAlignment: MainAxisAlignment.spaceBetween,
      children: <Widget>[
        IconButton(icon: Icon(Icons.menu), onPressed: () {},),
        IconButton(icon: Icon(Icons.search), onPressed: () {},),
      ],
    ),
  ),
```


<p align="center">
  <img width="320" src="https://i.imgur.com/ACRNZeS.png">
</p>

<br>

``` dart
floatingActionButtonLocation: FloatingActionButtonLocation.centerDocked,
vs
floatingActionButtonLocation: FloatingActionButtonLocation.centerFloat,
vs
floatingActionButtonLocation: FloatingActionButtonLocation.endDocked,
vs
floatingActionButtonLocation: FloatingActionButtonLocation.endFloat,
```

<br>

<p align="center">
  <img width="800" src="https://i.imgur.com/t2lyU6I.png">
</p>



# drawer

```dart
appBar: AppBar(
  title: Text('Flutter Scaffold'),
),
drawer: Drawer(
  elevation: 16.0,
  child: Column(
    children: <Widget>[
      UserAccountsDrawerHeader(
        accountName: Text("xyz"),
        accountEmail: Text("xyz@gmail.com"),
        currentAccountPicture: CircleAvatar(
          backgroundColor: Colors.white,
          child: Text("xyz"),
        ),
      ),
      ListTile(
        title: new Text("All Inboxes"),
        leading: new Icon(Icons.mail),
      ),
      Divider(
        height: 0.1,
      ),
      ListTile(
        title: new Text("Primary"),
        leading: new Icon(Icons.inbox),
      ),
      ListTile(
        title: new Text("Social"),
        leading: new Icon(Icons.people),
      ),
      ListTile(
        title: new Text("Promotions"),
        leading: new Icon(Icons.local_offer),
      )
    ],
  ),
),
body: Center(
......
```

<p align="center">
  <img width="320" src="https://i.imgur.com/0TnhRaj.png">
</p>