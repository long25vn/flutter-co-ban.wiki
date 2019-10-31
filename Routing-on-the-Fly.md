### Routing on the Fly
> Định tuyến đến một trang chưa tồn tại, có thể là khi người dùng thao tác tên màn hình, ngay sau đó `route` mới được xác định.
```dart
return ProductDetailCard(
    key: ValueKey(_product.imageTitle.toString()),
    onTap: () => _toProductDetailPage(_product),
    onLongPress: () => _showQuickAddToCart(context, _product),
    product: _product,
);
```

Khi người dùng chạm danh sách, hàm `_toProductDetailPage` được gọi, điều hướng đến một trang chưa được lập trước đó.

```dart
Future _toProductDetailPage(Product product) async {
    Navigator.push(context,
        MaterialPageRoute(
            builder: (context) => ProductDetailPageContainer(
              product: product,
            )));
}
```



[Ví dụ khác](https://flutterbyexample.com/routing-1-pages-on-the-fly/)

