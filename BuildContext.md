# Build Context


`BuildContext` chứa một widget được xây dựng bên trong, tham chiếu đến vị trí của widget trong `Widget tree`, nơi widget được gắn vào `tree`.

Một `BuildContext` chỉ thuộc về một widget. Nếu một widget chứa các widget con,  `BuildContext` của widget cha sẽ trở thành `parent BuildContext` của các `BuildContext` của các widget con.

Các đối tượng của `BuildContext` được truyền qua hàm `WidgetBuilder`