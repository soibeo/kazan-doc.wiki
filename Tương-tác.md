| Config     | Alert Order Config                                                                                                                                         |
|------------|------------------------------------------------------------------------------------------------------------------------------------------------------------|
| email      | Email đăng ký tài khoản của bạn trên website kazantrading.com                                                                                              |
| passWord   | Mật khẩu để connect từ mt4 của bạn tới server kazan( lưu ý mật khẩu mt4 này ko phải là mật khẩu đăng nhập vào website)                                     |
| GroupNames | Tên các group tương tác, nếu đã setup tên rút gọn bạn có thể sử dụng tên này                                                                               |
| Prefix     | Loại bỏ bớt những ký tự đặc biệt phía đầu của cặp giao dịch                                                                                                |
| Suffix     | Loại bỏ bớt những ký tự đặc biệt phía cuối của cặp giao dịch                                                                                               |
| UnPushList | Chọn những hình, text không muốn push dựa theo tên. Có thể sử dụng ký tự "*". VD: *time*  ==> không push lên tất cả những object có ký tự time ở bên trong |
| SymbolMapping | Chuyển đổi mã. VD: GOLD:XAUUSD, SIVLER:XAGUSD                                                                                                              |

Để có thể tương tác bạn cần có tài khoản trên kazantrading.com và được cấp quyền trong nhóm     
Khi tương tác với một mã. Vì mỗi mã ở các sàn là khác nhau đôi khi sẽ có những định dạng vd như EURUSD.pro . để tương tác được với những user khác bạn cần loại bỏ những kỹ tự này trước khi gửi cho kazan bằng các loại bỏ những kỹ tự này với **Prefix**  và **Suffix**.       
Do đặc thù từng sàn có một vài mã đặc biệt dược chuyển đổi hẳn tên. Bạn cũng có thể đổi hẳn lại tên  lại các mã này với thuộc tính **SymbolMapping**   


![Tuong tac](https://i.imgur.com/gwzTiay.png)     
Các phím điều khiển:    
**Group name**: Nhấn vào để chuyển group. Nhấn CTR+3 nếu muốn tương tác 1 lúc với nhiều group.    
**PUSH**: Gửi nhưng phân tích từ chart của mình lên group. Khi gửi thành công mọi người trên group đều sẽ được thông báo qua telegram       
**GET**: Lấy phân tích của người cuối cùng của mã đó trên group.      
**UNDO**: Lấy lại phân tích đang vẽ trước khi nhấn phím **GET**   
**ALL**: Hiển thị tất cả những người đã tương tác với mã này và thời gian. Từ đó có thể chọn để get phân tích của họ thay vì lấy mặc định người cuối cùng.   
**NO IMAGE**: Chọn có gửi kèm ảnh không. Việc có gửi kèm ảnh sẽ tốn thời gian thêm một chút. Vui lòng chờ đợi việc này.     
**Comment**: Nội dung gửi kèm     
**<|>**  Phím chuyển qua chế độ vào lệnh      

Khi gửi thông báo thành công trên telegram sẽ báo cho tất cả mọi người bạn đã có tương tác ở mã nào và cho timeframe nào.     

![tương tác](https://i.imgur.com/SU6yJhE.png)