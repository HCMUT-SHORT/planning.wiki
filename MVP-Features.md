Liên quan đến task: https://github.com/HCMUT-SHORT/master/issues/13
## 1. MINIMUM VIABLE PRODUCT (MVP) FEATURES
Để tập trung đúng insight và phù hợp với willingness-to-pay từ khảo sát, nhóm đã xác định phiên bản MVP của ứng dụng gồm 3 tính năng chính:

### 1.1 Tạo tour 
* Mô tả:
  * Cho phép người dùng tạo một chuyến đi du lịch cá nhân hóa bằng cách nhập các thông tin cơ bản như điểm đến, ngày đi-về, ngân sách hoặc sở thích. Ứng dụng sẽ sử dụng AI để đề xuất các địa điểm tham quan phù hợp với người dùng.
  * Tính năng có tích hợp review đáng tin cậy từ Google để người dùng khác để giúp người dùng đưa ra quyết định chính xác hơn. Người dùng cũng có thể quản lý chi phí trong chuyến đi, theo dõi ngân sách và điều chỉnh kế hoạch phù hợp.
* Đánh giá:
  * Đây là **giá trị cốt lỗi (core value)** mà sản phẩm mang lại: giúp người dùng lên kế hoạch du lịch tự túc một cách dễ dàng, nhanh chóng và cá nhân hóa nhờ AI. 
  * Các tính năng bổ trợ như review và quản lý chi phí giúp giữ chân và tạo thói quen sử dụng lâu dài.
    
### 1.2 Đăng nhập
* Mô tả:
  * Cho phép người dùng đăng nhập tài khoản để lưu trữ và đồng bộ dữ liệu người dùng (các tour đã tạo, sở thích, hành vi tìm kiếm). Ở phiên bản MVP, ứng dụng hỗ trợ đăng nhập bằng gmail.
* Đánh giá:
  * Đây là tính năng cần thiết cho các chức năng liên quan đến dữ liệu người dùng lâu dài (xem lại lịch sử,...).
    
### 1.3 Xem lịch sử tạo tour
* Mô tả:
  * Cho phép người dùng truy cập lại các tour đã tạo trước đây,bao gồm lịch trình, chi phí, và các ghi chú. 
  * Cho phép người dùng chỉnh sửa hoặc tái sử dụng cho những chuyến đi tương tự trong tương lai.
* Đánh giá:
  * Đây là tính năng giúp tăng tính tiện lợi và cảm giác kiểm soát cho người dùng – họ không cần phải “làm lại từ đầu” mỗi khi có kế hoạch mới.
  * Là nền tảng cho các tính năng mở rộng sau này như chia sẻ tour, đánh giá, hoặc đề xuất lịch trình dựa trên lịch sử cũ.

### 1.4 Chia sẻ tour
* Mô tả:
  * Cho phép người dùng chia sẻ lịch trình gồm các địa điểm đã chọn cho người khác qua mã (người được chia sẻ cần có ứng dụng)
  * Hỗ trợ quyền chỉnh sửa chung, giúp người được chia sẻ có thể cùng cập nhật và hoàn thiện tour.
* Đánh giá:
  * Đây là tính năng mang lại sự tiện lợi và tương tác cao giữa các người dùng. Các người dùng có thể cùng chỉnh sửa lịch trình giúp nhóm du lịch dễ phối hợp, thống nhất điểm đến và thời gian.
  * Là nền tảng quan trọng để mở rộng các tính năng cộng đồng trong tương lai, như chia sẻ tour công khai, đánh giá lịch trình, hoặc gợi ý chuyến đi dựa trên hành trình trước đó.
## 2. IMPACT-EFFORT PRIORITIZATION
| <div align="center"> Tính năng | Impact | Effort | Giải thích |
|:---|:---|:---|:---|
|Tạo tour | High | High | - Giải quyết trực tiếp nỗi đau lớn nhất rút ra từ khảo sát: người dùng khó lên lịch trình, chọn địa điểm và ước tính chi phí hợp lý.<br> - Dù yêu cầu effort cao nhưng tác động đến trải nghiệm người dùng cực kỳ lớn - là yếu tố quyết định để người dùng cảm thấy “wow” khi sử dụng app → phải có để chứng minh giá trị sản phẩm
| Đăng nhập | Low | Low | Dễ triển khai, cần thiết để duy trì người dùng và xây dựng hệ sinh thái dữ liệu cho các bản cập nhật sau → nên có trong bản MVP để hoàn thiện trải nghiệm cơ bản.
| Xem lịch sử tạo tour | Medium | Low | - Giúp nâng cao trải nghiệm người dùng, tạo cảm giác tiện lợi, chủ động và dễ quay lại app                                                          <br> - Là tính năng nền tảng có thể giúp mở rộng thành chia sẻ tour hoặc chỉnh sửa. 
| Chia sẻ tour | High | Medium | - Đây là chức năng cốt lõi giúp người dùng chủ động điều chỉnh kế hoạch du lịch mà không cần tạo tour mới.                                                        <br> - Trực tiếp ảnh hưởng đến trải nghiệm và khả năng quay lại ứng dụng. 
