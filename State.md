# State
`State - Trạng thái`: đại diện cho dữ liệu thay đổi trong vòng đời ứng dụng.

📌  Khi dữ liệu của `stateful` thay đổi, UI vẽ lại widget để phản ánh `state` mới. 

📎  Phần giao diện hiển thị chỉ đại diện cho `state` tại một thời điểm, thay đổi `state` -> thay đổi giao diện. 

Khi gọi hàm `setState(() {})` trong `Stateful Widget`, Flutter thực hiện re-run lại phương thức `build()`