### ICON

<table>

<tr>
<td width="50%">

```dart

Icon(
  Icons.favorite,
  color: Colors.pink,
  size: 24.0,
),
Icon(
  Icons.audiotrack,
  color: Colors.green,
  size: 30.0,
),
IconButton(
  icon: Icon(Icons.volume_up),
  tooltip: 'Increase volume by 10',
  onPressed: () {
  },
),
```

</td>
<td width="50%">
<p align="center">
  <img width="400" src="https://i.imgur.com/CvGzWyB.gif">
</p>
</td>
</tr>

</table>

***


![https://i.imgur.com/cmClWX2.png](https://i.imgur.com/cmClWX2.png)

### Hướng dẫn sử dụng icon trên http://fluttericon.com/

1. Truy cập `FlutterIcon.com`
2. Chọn icon muốn sử dụng hoặc kéo icon SVG tùy chọn vào khung upload.
3. Chọn "Download"
4. File tải xuống dạng zip, file `config.json` trong đó chứa toàn bộ thông số icon.
5. Chuyển file `ttf` vào thư mục chứa fonts mong muốn (ví dụ: `fonts/CustomIcons.ttf`)
6. Chuyển file `dart` vào thư mục mong muốn trong `lib` (ví dụ: `lib/presentation/custom_icons_icons.dart`)
7. Làm theo hướng dẫn đầu tệp tin `.dart`và copy `fonts` vào file `pubspec.yml`
8. Use your icon!🎉


***


[![](https://i.imgur.com/x4HbhQc.png)](https://www.youtube.com/watch?v=pJcbh8pbvJs)