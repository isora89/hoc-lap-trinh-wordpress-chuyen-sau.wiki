WP_Query được xem là một phần khá là quan trọng đối với WordPress, nếu bạn sử dụng thành thạo nó thì xem như phần tương tác database không còn là vấn đề khó với bạn. Đối tượng này có thể gọi và lấy dữ liệu từ table ra rất nhanh và dễ dàng  ở bài Tìm hiểu đối tượng WP_Query trong WordPress thì tôi sẽ đọc document rồi hướng dẫn lại bạn theo cách của tôi, vì thế sẽ có nhiều sai sót trong code, nói trước để các bạn thông cảm và rộng lượng bỏ qua hen.

Tôi sẽ giới thiệu đến bạn Hook Action wp_dashboard_setup, hook này sẽ xử lý đầu tiên và hiển thị dữ liệu ở page Dashboard trong vùng admin, ngoài ra phương thức wp_add_dashboard_widget() sẽ có nhiệm vụ hiển thị Widget trong vùng Dashboard chứ nó không nằm trong khu vực quản lý Widget.

Thông thường nếu bạn muốn lấy dữ liệu trong một table nào đó chẳng hạn như là table wp_post đi hen, nếu dùng biến toàn cục $wpdb để gọi tới các phương thức hỗ trợ như là get_results(), get_row()...vv việc này sẽ làm bạn tốn thời gian, nhưng với đối tượng WP_Query() thì bạn sẽ nhẹ nhàng hơn trong các thao tác gọi tới và show dữ liệu ra ngoài themes, thôi không nói nhiều nửa , xoắn tay áo lên và thực hành để nắm rõ bài hơn.

Tôi sẽ khai báo biến $wpQuery để khởi tạo đối tượng WP_Query() và sau đó in nó ra xem dữ liệu bên trong trả về là gì.

Còn tiếp...nhấn vào đây để xem tiếp bài [Tìm hiểu đối tượng WP_Query trong WordPress](http://laptrinhweb.org/tim-hieu-doi-tuong-wp_query-trong-wordpress/)