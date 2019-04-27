| Config             | Description                                                                                                                              |
|--------------------|------------------------------------------------------------------------------------------------------------------------------------------|
| entry_mode         | Cách vào lệnh. Chúng tôi cung cấp 2 hình thức vào lệnh theo RECTANGLE hoặc theo LINE                                                     |
| splitOrder         | Khi chạy tới showPartial sẽ đóng partialPart % order. Phần này có thể thay đổi ở ngoài giao diện                                         |

Để có thể vào lệnh bạn cần nhấn vào phím "<|>" để chuyển đổi giữa 2 chế độ từ tương tác qua vào lệnh. Khi nhấn vào kazan sẽ hiển thị như sau:     

![vào lệnh](https://i.imgur.com/FaQqY0A.png)

Các phím chức năng:     
**Delete(số lương hình chữ nhật)**: được sử dụng cho mode vào lệnh với hình chữ nhật. Phím này sẽ hiểm thị số lương hình chữ nhận trên chart hiện có. Bạn có thể bấn vào đây để xóa bớt những hình chữ nhật ở xa và để lại 1 hình ở gần nhất. Mode này cũng sẽ xóa cả những hình chữ nhật đã được sử dụng để vào lệnh  
**RR**: Hiển thị Risk/Reward của lệnh    
**PD**: Sử dụng để chuyển chế độ vào lệnh       
- PD: Pending order      
- MK: Market      
- S-L: Stop limmit               

**BUY**: Nhấn để vào lệnh buy            
**SELL**: Nhấn để vào lệnh sell            
**EXPIRE**: Get thời gian đóng lệnh chờ. Việc set thơi gian đóng lệnh chờ cho order đôi trong mt4 đôi khi tương đối khó khăn. Kazan đã support cho bạn bằng cách vẽ một đường line dọc(VLINE) và nhấn expire, kazan sẽ get thời gian của đường line này và điền vào ô expire date ở bên cạnh. Nếu ko chọn lại thời gian này, kazan sẽ hiểu bạn ko muốn set chức năng này, bạn không cần phải xóa thời gian expire time đi              

**By%** Số tiền risk tính theo %    
**By$** Số tiền risk tính theo số lượng tiền chính xác   
**Expire date**  Thời gian hủy lệnh chờ. Chỉ áp dụng với pending order  


Để vào lệnh chúng tôi cung cấp 2 chế độ vào lệnh là vào lệnh theo hình chữ nhật và theo đường line:      
Chi tiết cách vào lệnh ở dưới đây      
- [Vào lệnh theo hình chữ nhật](Entry-by-reg)       
- [Vào lệnh theo đường line](entry-by-line)         

Tùy vào nhu cầu sử dụng mà bạn có thể chọn 1 trong 2 chế độ này. Ngoài ra dựa   vào khối lượng bạn đã lựa chọn. Bạn có thể chia nhỏ lệnh của mình ra cho tiện việc quản trị. Chúng tôi hỗ trợ chia nhỏ lên tới tôi đa 3 lệnh.

Nếu bạn hoạt động dưới dạng team lead hoặc muốn quản lý học viên của mình. Bắt buộc khi vào lệnh phải gửi lệnh lên nhóm.  Bạn có thể sử dụng tính năng alert khi vào lệnh với những config như sau:   

| Config              | Alert Order Config                                                                                                                                    |
|---------------------|-------------------------------------------------------------------------------------------------------------------------------------------------------|
| alertWhenSendOrder  | Khi vào lệnh sẽ hiển thị thông báo trên màn hình mt4 dưới dạng alert                                                                                  |
| alertGroupSendOrder | Thông báo cho nhóm khi vào lệnh. Nếu bạn không bật mode này từ trước mà muốn alert cho nhóm khi vào lệnh thì hãy sử dụng phóm tắt CTR+3               |
| showGroupsWhenEntry | Nếu bạn luôn có nhu cầu gửi cho nhiều hơn 1 nhóm bạn có thể bật mode này lên. Trong trạng thái bình thường bạn có thể tắt bật việc này với mode CTR+3 |
| alertImageWithOrder | Gửi alert cùng với ảnh. Hãy chú ý việc này sẽ làm việc gửi order nặng hơn và có khả năng hiển thị khối lượng giao dịch của bạn                        |

