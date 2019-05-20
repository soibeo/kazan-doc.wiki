Tính năng alert của kazan

| Config             | Description                                                                                       |
|--------------------|---------------------------------------------------------------------------------------------------|
| messAlert          | Gửi telegram khi alert, config này có thể chọn lại ở ngoài giao diện                              |
| soundAlert         | Báo âm thanh khi alert, config này có thể chọn lại ở ngoài giao diện                              |
| sound_voice        | Loại âm thanh, phù hợp cho từng quốc gia, kazan hỗ trợ lên tới 8 ngôn ngữ alert khác nhau                                                          |
| sound_type         | Có 2 loại âm , âm đầy đủ và âm rút gọn                                                            |
| sendImageWhenAlert | Gửi alert cùng với ảnh                                                                            |
| sendImageWithOrder |  khi gửi alert có cần hide lệnh đã vào đi không Tính năng này chỉ áp dụng cho việc alert tới nhóm |

Hầu hết những trader đều gặp phải vấn đề về việc miss lệnh đã phân tích.    
Đó chính là yếu tố khiến chúng tôi đưa vào tính năng alert cho kazan.     
Có 2 hình thức mà chúng tôi lựa chọn là **alert bằng âm thanh** khi bạn có thể ngồi gần máy tính. Sẽ có âm thanh động báo mã nào đang có tín hiệu hoặc **alert với hình ảnh qua telegram** khi bạn không ngồi gần máy tính được.     
**Note:** Khi đang ở chế độ alert nếu bạn bật thêm chế độ [show group](show-list-group) hệ thống sẽ ko chỉ alert cho mình bạn mà còn alert cho tất cả đội nhóm bạn đã chọn    

Để phù hợp cho từng khu vực và tưng nhu cầu chúng tôi đã ghi âm file sound cho những quốc gia khác nhau và loại âm đọc các mã một cách ngắn gọn hoặc đầy đủ. Bạn có thể lựa chọn cho phù hợp với nhu cầu của mình     

Về tín hiệu alert, khi theo dõi lệnh chúng tôi nhận thấy rằng phần lớn trader đều cần theo dõi 1 trong 2 trường hơp sau:    
-  trước hoặc sau khi đóng nến hoặc     
-  Giá chạy tới 1 điểm nào đó theo trend hoặc line      
Dựa vào nhu cầu ấy chúng tôi đưa ra 2 hình thức alert với phương pháp như sau:      
 
**Alert theo thời gian:**      

| Config             | Description                                                                                                          |
|--------------------|----------------------------------------------------------------------------------------------------------------------|
| alertSchedule      |  Hiển thị mặc định lúc mở chế độ alert ra có chọn alert Schedule hay không.   Bạn có thể chọn lại ở trên giao diện |
| scheduleAlertMode  | BEFORE_CLOSE_CANDLE/AFTER_CLOSE_CANDLE  chọn báo trước khi đóng nến hay sau khi đóng nến                             |
| minutesFromClose   | Thời gian báo cách thời điểm đóng nến                                                                                |
**Note:** Chỉ sử dụng mode này từ timeframe M15 trở lên

**Alert khi chạm vào line hoặc trend:**    

| Config             | Description                                                                                                                              |
|--------------------|------------------------------------------------------------------------------------------------------------------------------------------|
| alertTouch         |  Hiển thị mặc định lúc mở chế độ alert ra có chọn alert Touch hay không.   Bạn có thể chọn lại khi trên giao diện                        |
| touchAlertMode     | ONE_PER_LINE/FOR_EACH_TOUCH Mỗi line sẽ chỉ báo một lần hay mỗi lần chạm vào line đều báo lại                                            |
| minutesReAlert     | Với chế độ FOR_EACH_TOUCH  để tránh việc alert lặp lại liên tục chúng tôi để một tham số để sau khoảng thời gian này kazan mới alert lại. Thời gian nhỏ nhất config là 15 phút báo 1 lần |
| pipFromLine        | Cách bao nhiêu pip thì sẽ alert                                                                                                          |

**Note:** 
- Chỉ alert cho đường line giá và đường trend    
- Mỗi lần tắt mode alert đi và bật lại những đường line được đánh giấu đã alert rồi và thời gian check alert sẽ được làm mới lại từ đầu
      
