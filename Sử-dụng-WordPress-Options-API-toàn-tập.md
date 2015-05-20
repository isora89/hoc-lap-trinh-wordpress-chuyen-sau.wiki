Options API là tập hợp một số hàm được định nghĩa sẵn trên hệ thống của WordPress. Nó sẽ cung cấp cho bạn các phương thức để thao tác với cơ sở dữ liệu ở table wp_options và trong trường hợp bạn sử dụng hệ thống multisite (Nhiều website sử dụng chung user).

Có tổng cộng là 8 phương thức và nó sẽ được áp dụng cho hai trường hợp.

Trường hợp thứ nhất sử dụng một website duy nhất và trường hợp thứ hai sử dụng cho phần multisite, ở trong bài này thì trọng tâm sẽ xoay quanh làm việc với trường hợp thứ nhất, còn phần multisite tôi sẽ hướng dẫn bạn ở một bài khác.

Danh sách các phương thức:

Trường hợp nhứ nhất: Áp dụng cho một website duy nhất

* add_option(): Thêm vào table wp_options một field chứa giá trị nào đó.
* delete_option(): Delete field vừa được thêm vào
* get_option(): Lấy giá trị của field từ table wp_options đổ dữ liệu vào website
* update_option(): Cập nhật giá trị các field vừa thêm vào

Trường hợp nhứ hai: Áp dụng cho multisite

* add_site_option()
* delete_site_option()
* get_site_option()
* update_site_option()

Còn tiếp...nhấn vào đây để xem tiếp bài [Sử dụng WordPress Options API toàn tập](http://laptrinhweb.org/su-dung-wordpress-options-api-toan-tap/)