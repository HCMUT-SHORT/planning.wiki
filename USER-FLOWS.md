Liên quan đến task: https://github.com/HCMUT-SHORT/master/issues/14
## 1. Tạo tour

***

<img width="845" height="513" alt="Screenshot 2025-10-10 at 19 31 59" src="https://github.com/user-attachments/assets/28ea5b5b-431c-4160-a8ec-e5bee8216452" />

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
<img width="830" height="418" alt="Screenshot 2025-10-10 at 19 29 24" src="https://github.com/user-attachments/assets/7649a6cb-dea4-4b57-9f67-3e0ee1cb8122" />

**Luồng người dùng:**
1. Khi truy cập **trang chủ**, hệ thống hiển thị ba tour gần nhất đã được tạo cùng với nút xem toàn bộ lịch sử tour. Người dùng có thể lựa chọn **xem chi tiết một tour được hiển thị** hoặc **truy cập trang lịch sử để xem tất cả các tour trước đó**.
2. Nếu người dùng chọn **xem lịch sử**, hệ thống chuyển đến **trang Lịch sử tour**, nơi hiển thị danh sách toàn bộ các tour đã tạo. Khi người dùng chọn một tour bất kỳ, hệ thống sẽ dẫn đến **trang Tóm tắt chuyến đi**, hiển thị thông tin về **địa điểm tham quan**, **phương tiện di chuyển**, và **khách sạn lưu trú**.
3. Nếu người dùng chọn **một tour trực tiếp tại trang chủ**, hệ thống cũng sẽ chuyển đến **trang Tóm tắt chuyến đi** tương tự, với đầy đủ thông tin chi tiết về tour đó.
4. Tại **trang tóm tắt chuyến đi**, người dùng có thể điều chỉnh tour (nếu người dùng mong muốn).


***
## 3. Đăng nhập

***
<img width="830" height="451" alt="Screenshot 2025-10-10 at 19 30 49" src="https://github.com/user-attachments/assets/461fbe52-b6a2-44ca-89e5-245ddd4d82a7" />

**Luồng người dùng:**
1. Tại **trang đăng nhập**, người dùng lựa chọn **đăng nhập bằng Google**.
* Nếu **đăng nhập không thành công**, hệ thống hiển thị thông báo lỗi và yêu cầu người dùng **thực hiện lại đăng nhập**.
* Nếu **đăng nhập thành công**, người dùng sẽ được **chuyển đến trang chủ**.

***
## 4. Chia sẻ tour

***

<img width="621" height="374" alt="user flow drawio (2)" src="https://github.com/user-attachments/assets/a6be96c8-3e3c-4fcf-aa2c-93268b9149d8" />

**Luồng người dùng:**
1. Tại **trang Tour của tôi**, người dùng chọn icon "Chia sẻ tour" có trên mỗi tour đã tạo.
2. Hệ thống hiển thị một mã chia sẻ tour, người dùng sao chép và dán mã vào thanh "Nhập mã tour được chia sẻ" ở ứng dụng trong một thiết bị khác.
3. Hệ thống hiển thị tour được chia sẻ, người dùng có thể điều chỉnh (nếu muốn).