# Cài đặt Flutter trên Windows

1.[Cài đặt Flutter SDK](https://flutter.dev/docs/get-started/install)

2.[Cài đặt Dart](https://dart.dev/get-dart)

3.[Tải Android Studio](https://developer.android.com/studio)

4.[Cài đặt HAXM](https://github.com/intel/haxm/wiki/HAXM-6.x-Release-Archive)

- Lưu ý: Cài HAXM qua trang chủ intel, không cài thông qua Android Studio, sẽ gặp lỗi. Để cài được HAXM, cần tắt Hyper-V Windows10, đồng nghĩa với việc không sử dụng được `DOCKER`.

<p align="center">
  <img width="460" src="https://i.imgur.com/VbasTj3.png">
</p>

<p align="center">
  <img width="320" src="https://i.imgur.com/9kcGgHO.png" align="center">
</p>

-----
5. Khởi chạy

Tạo máy ảo emulators Android Studio

Liệt kê danh sách emulators 
```
flutter emulators 
```

Khởi chạy emulators với flutter
```
flutter emulators --launch <id_emulators>
```

Khởi chạy ứng dụng Flutter

```
flutter run
```
![App Run](https://i.imgur.com/TmE3nJF.png)

Restart Ứng dụng
```
Ctrl-Shift-\
```
<p align="center">
  <img width="320" src="https://i.imgur.com/kKwxpg1.png">
</p>

Hot reload
```
Ctrl-\
```
<p align="center">
  <img width="320" src="https://i.imgur.com/3fQYLvV.png">
</p>