Để xây dựng plugin thì bạn cần hội đủ nhiều yếu tố như là siêng năng, chịu khó , nghiên cứu và bên cạnh đó cần phải nhờ tới sự hỗ trợ của các API do hệ thống WordPress cung cấp. Nó là tập hợp các hàm nằm bên trong core của WordPress, hỗ trợ cho bạn rất nhiều thứ trong quá trình viết mới một plugin cũng như kế thừa plugin từ một plugin khác có sẵn. 

Nó là tập hợp các hàm có sẵn trong core của WordPress , Nhiệm vụ của Setting API là cung cấp cho bạn đầy đủ các phương thức cần thiết để tạo ra  các phần tử trong form.

Nhưng với cách thức đó bạn chỉ có thể thêm vào những giá trị cố định mà bạn đã trực tiếp khao báo trong plugin mà thôi, một ngày đẹp trời nào đó bạn muốn thay đổi các giá trị đó , thì chẳng lẽ mở source ra sửa trực tiếp trên code hay sao?

Giả sử giờ tôi muốn plugin của tôi có một page để quản lý và chỉnh sửa các giá trị trong plugin thì có làm được hay không ? Câu trả lời là hoàn toàn có thể làm được điều đó rất dễ dàng với sự hỗ trợ của Setting API.

Vậy Setting API có nhiệm vụ gì ? Vâng nó sẽ cung cấp cho bạn các phương thức xử lý dữ liệu từ form trước khi nạp dữ liệu vào table wp_options.

Tóm lại Setting API, là một tập hợp hàm của hệ thông WordPress ,và nó giúp bạn xử lý dữ liệu đưa sang page options,php để xử lý và ràng buộc các điều kiện rồi trả về trang quản lý plugin rồi mới nạp dữ liệu vào table wp_options.

Còn tiếp...nhấn vào đây để xem tiếp bài [Sử dụng WordPress Setting API toàn tập – P1](http://laptrinhweb.org/su-dung-wordpress-setting-api-toan-tap-p1/)