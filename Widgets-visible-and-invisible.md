![](https://blobscdn.gitbook.com/v0/b/gitbook-28427.appspot.com/o/assets%2F-LqVNQWyi1US2l7fPXpG%2F-Lrx_nQYulToiay0GE41%2F-Lrxa-fFxX7bPpQJsy6G%2Fchrome_6j1qekM5SG.png?alt=media&token=63dc12c4-6b3d-426a-b9c6-9f203289ba01)

![](https://blobscdn.gitbook.com/v0/b/gitbook-28427.appspot.com/o/assets%2F-LqVNQWyi1US2l7fPXpG%2F-Lrx_nQYulToiay0GE41%2F-Lrx_qrWUBs_X3kwrkPT%2Fchrome_8AET6jNYPI.png?alt=media&token=e95af8bd-bd67-4cf4-9dc0-f92ea20f3e18)

Widget hữu hình ví dụ như Input, button, text, card , ... những thứ được vẽ trên màn hình, có thể nhìn thấy được ngay trên ứng dụng.

Widget vô hình như row, column, listview ... là những widget mà người dùng không thể nhìn thấy chi tiết hình hài nó trên ứng dụng, nhưng nó giúp tổ chức nội dung các thành phần bên trong nó.

Thông thường widget vô hình sắp xếp, quyết định vị trí, điều khiển việc widget hữu hình sẽ được vẽ ở đâu trên màn hình, nó đóng vai trò vô cùng quan trọng.

Vì không hiển thị trực tiếp, khi sử dụng widget vô hình, chúng ta mặc dù có thể hình dung những widget được sử dụng nhưng không thể biết chính xác, ví dụ như trường hợp sử dụng Column và ListView bên dưới, giao diện hiển thị gần như là tương đương.


```dart
Column(
  mainAxisAlignment: MainAxisAlignment.start,
  mainAxisSize: MainAxisSize.max,
  crossAxisAlignment: CrossAxisAlignment.start,
  children: <Widget>[
    Padding(
      padding: const EdgeInsets.all(16.0),
      child: Text(
        'Thứ hai',
        style: TextStyle(fontSize: 20),
      ),
    ),
    Padding(
      padding: const EdgeInsets.all(16.0),
      child: Text(
        'Thứ ba',
        style: TextStyle(fontSize: 20),
      ),
    ),
    Padding(
      padding: const EdgeInsets.all(16.0),
      child: Text(
        'Thứ ba',
        style: TextStyle(fontSize: 20),
      ),
    )
  ],
)
```
![](https://blobscdn.gitbook.com/v0/b/gitbook-28427.appspot.com/o/assets%2F-LqVNQWyi1US2l7fPXpG%2F-LrxUANMaK-KgZazVObY%2F-LrxUtN4HrQXDo6PBGeK%2Fqemu-system-x86_64_nuMAvjPoly.png?alt=media&token=e3a254f6-37c9-44e4-9d66-e3a1773cd578)


```dart
ListView(
    children: <Widget>[
      Padding(
        padding: const EdgeInsets.all(16.0),
        child: Text(
          'Thứ năm',
          style: TextStyle(fontSize: 20),
        ),
      ),
      Padding(
        padding: const EdgeInsets.all(16.0),
        child: Text(
          'Thứ sáu',
          style: TextStyle(fontSize: 20),
        ),
      ),
      Padding(
        padding: const EdgeInsets.all(16.0),
        child: Text(
          'Thứ bảy',
          style: TextStyle(fontSize: 20),
        ),
      )
    ],
  ),

```

![](https://blobscdn.gitbook.com/v0/b/gitbook-28427.appspot.com/o/assets%2F-LqVNQWyi1US2l7fPXpG%2F-LrxUANMaK-KgZazVObY%2F-LrxUdH1z3dyeubbpf13%2Fqemu-system-x86_64_ciccY3J0S1.png?alt=media&token=2772d4a4-2803-411a-aa89-a9262c1614b5)