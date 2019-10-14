[![](https://i.imgur.com/arbYb9a.png)](https://www.youtube.com/watch?v=KJpkjHGiI5A)


### Simple

<p align="center">
  <img width="320" src="https://i.imgur.com/90iV7zG.jpg">
  <img width="320" src="https://i.imgur.com/iMhZZJt.png">
</p>

```dart
  @override
  Widget build(BuildContext context) {
    List<String> names = ['Alpha', 'Beta', 'Cupcake', 'Donut', 'Eclair',
    'Froyo', 'Ginger bread', 'Honey comb', 'Ice cream sandwich', 'Jelly bean',
    'Kitkat', 'Lollipop', 'Marshmallow', 'Nougat', 'Oreo', 'Pie'
    ];
    return MaterialApp(
      debugShowCheckedModeBanner: false,
      home: Scaffold(
        appBar: AppBar(title: Text('ListView')),
          body: Center(
            child:
               ListView.builder(
                itemCount: names.length,
                itemBuilder: (BuildContext context, int position) {
                  var name = names[position];
                  return ListTile(title: Text(name));
                }),
          )),
    );
  }

---

ListView.builder(
  itemCount: 100,
  itemExtent: 50.0,
  itemBuilder: (BuildContext context, int index) {
    return ListTile(title: Text("$index"));
  }
)
```

### Divider

<p align="center">
  <img width="320" src="https://i.imgur.com/qikJgCv.jpg">
  <img width="320" src="https://i.imgur.com/B7uSZh4.png">
</p>

```dart
ListView.separated(
    itemBuilder: (BuildContext context, int position) {
      var name = names[position];
      return ListTile(title: Text(name));
    },
    separatorBuilder: (BuildContext context, int index) =>
        Divider(),
    itemCount: names.length),


---

ListView.separated(
  padding: const EdgeInsets.all(8),
  itemCount: 100,
  itemBuilder: (BuildContext context, int index) {
    return ListTile(title: Text("$index"));
  },
  separatorBuilder: (BuildContext context, int index) {
    return index%2==0?Divider(color: Colors.blue,):Divider(color: Colors.red,);
  },
)
```

### Card

<a href="https://imgur.com/HO0D2Cx"><img src="https://i.imgur.com/HO0D2Cx.jpg" title="source: imgur.com" /></a>

```dart
ListView.builder(
  itemCount: names.length,
  itemBuilder: (BuildContext context, int position) {
    var name = names[position];
    return Card(margin: EdgeInsets.fromLTRB(8, 4, 8, 4),child: ListTile(title: Text(name)));
  })
```
