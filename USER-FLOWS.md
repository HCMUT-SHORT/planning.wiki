## 1. Tạo tour

***

**Luồng người dùng:**
1. Người dùng truy cập **trang tạo tour**, nhập thông tin bao gồm **địa điểm khởi hành, kinh phí dự kiến, ngày đi, và ngày về**.
2. Hệ thống xử lý yêu cầu tạo tour.
- Nếu **tạo tour thành công**, người dùng được chuyển đến **trang đề xuất lịch trình tham quan theo từng ngày**, trong đó mỗi địa điểm đều có đánh giá (review) đi kèm.
- Nếu **tạo tour thất bại**, người dùng được chuyển lại **trang tạo tour** để chỉnh sửa thông tin.
3. Tại **trang đề xuất tham quan theo ngày**, người dùng có thể **tùy chỉnh các địa điểm** trong từng ngày theo nhu cầu.
4. Tiếp theo, hệ thống hiển thị **trang đề xuất khách sạn**, kèm theo chi phí lưu trú, và người dùng có thể **chỉnh sửa lựa chọn khách sạn** nếu muốn.
5. Sau đó, người dùng được chuyển đến **trang đề xuất phương tiện di chuyển**, nơi có thể **tùy chỉnh loại phương tiện** và chi phí tương ứng.
6. Cuối cùng, tại **trang tổng quan chuyến đi**, người dùng có thể xem lại toàn bộ lịch trình và lưu tour vừa tạo.


***

## 2. Xem lịch sử

***

**Luồng người dùng:**
1. Khi truy cập **trang chủ**, hệ thống hiển thị ba tour gần nhất đã được tạo cùng với nút xem toàn bộ lịch sử tour. Người dùng có thể lựa chọn **xem chi tiết một tour được hiển thị** hoặc **truy cập trang lịch sử để xem tất cả các tour trước đó**.
2. Nếu người dùng chọn **xem lịch sử**, hệ thống chuyển đến **trang Lịch sử tour**, nơi hiển thị danh sách toàn bộ các tour đã tạo. Khi người dùng chọn một tour bất kỳ, hệ thống sẽ dẫn đến **trang Tóm tắt chuyến đi**, hiển thị thông tin về **địa điểm tham quan**, **phương tiện di chuyển**, và **khách sạn lưu trú**.
3. Nếu người dùng chọn **một tour trực tiếp tại trang chủ**, hệ thống cũng sẽ chuyển đến **trang Tóm tắt chuyến đi** tương tự, với đầy đủ thông tin chi tiết về tour đó.
4. Tại **trang tóm tắt chuyến đi**, người dùng có thể điều chỉnh tour (nếu người dùng mong muốn).


***
## 3. Đăng nhập

***

**Luồng người dùng:**
1. Tại **trang đăng nhập**, người dùng lựa chọn **đăng nhập bằng Google**.
* Nếu **đăng nhập không thành công**, hệ thống hiển thị thông báo lỗi và yêu cầu người dùng **thực hiện lại đăng nhập**.
* Nếu **đăng nhập thành công**, người dùng sẽ được **chuyển đến trang chủ**.