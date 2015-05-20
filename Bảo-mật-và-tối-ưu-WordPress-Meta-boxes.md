Như vậy sau khi kết thúc bài trước thì tôi đã hướng dẫn bạn cách tạo ra một box mới với các ô textbox dùng để nhập liệu và nạp dữ liệu vào database. Nhưng như vậy vẫn chưa xong đâu đấy, chúng ta vẫn còn thiếu 4 điều kiện bảo mật để hợp chuẩn do WordPress đề ra. Bài viết này chỉ xoay quanh vấn đề bảo mật form và tối ưu cách viết code ngắn gọn và dễ tái sử dụng cho các Metaboxes khác. Tôi sẽ hướng dẫn bạn đầy đủ cách Bảo mật và tối ưu WordPress Metaboxes.

Tôi sẽ bắt tay vào việc bảo mật Book Metaboxes , đây là box mà tôi hướng dẫn bạn xây dựng ở bài trước, nếu bạn chưa xem kỹ bài hoặc quên bài thì làm ơn xem lại bài mà tôi đã dẫn link ở đầu bài.

Điều kiện bảo mật đầu tiên thì trong form của bạn sẽ có một số input ẩn, và bên trong input đó sẽ có các giá trị mặc định do hệ thống WordPress tạo ra, để tạo ra được các input ẩn đó thì tôi sẽ giới thiệu bạn phương thức là wp_nonce_field(), và nó có 4 tham số nhưng trong bài này bạn chỉ quan tâm tới 2 tham số đầu tiên.

Còn tiếp...nhấn vào đây để xem tiếp bài [Bảo mật và tối ưu WordPress Meta boxes](http://laptrinhweb.org/bao-mat-va-toi-uu-wordpress-meta-boxes/)