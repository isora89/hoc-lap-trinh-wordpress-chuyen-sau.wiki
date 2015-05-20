Như vậy ở bài [Xây dựng WordPress plugin căn bản](http://laptrinhweb.org/xay-dung-wordpress-plugin-can-ban/) thì tôi đã hướng dẫn bạn tạo thành công plugin đơn giản chỉ với một file duy nhất.  Nội dung trong bài viết này thì tôi sẽ hướng dẫn bạn viết một plugin với tập hợp các file trong một folder, nó thuộc dạng plugin phức tạp và có tương tác với cơ sở dữ liệu.

Kết thúc bài này thì bạn sẽ được học những kiến thức sau.

* Các hàm xác định đường dẫn trong WordPress
* Hook Active kích hoạt plugin
* Giới thiệu biến toàn cục $wpdb, thao tác với database (Insert, Delete, Update)
* Hàm add_option để thêm một trường vào table bất kì trong hệ thống WordPress
* Hàm delete_option để xóa trường đã truyền vào table (Kết hợp với  Hoọk Uninstall)
* Hook Deactive vô hiệu hóa plugin
* Hook Uninstall để xóa toàn bộ plugin (Bao gồm folder & database)

Rất nhiều kiến thức được truyền đạt trong bài này, vì thế tôi sẽ cố gắng viết thật dễ hiểu để bạn có thể thao tác thành công và không gặp trục trặc vấn đề gì.

Còn tiếp...nhấn vào đây để xem tiếp bài [Xây dựng WordPress plugin nâng cao](Xây dựng WordPress plugin nâng cao)
