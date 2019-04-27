
| Config             | Description                                                                                       |
|--------------------|---------------------------------------------------------------------------------------------------|
| riskReward         | Tỉ lệ risk/Reward khi vào lệnh với mode regtangle                                                 |


Để thực hiện vẽ bằng hình chữ nhật bạn cần vẽ tối thiểu một hình chữ nhật và chọn chế độ vào lệnh.       

**Lệnh market:**    
Mặc định khi mở ra chế độ vào lệnh là chế độ vào cho lệnh pending bạn cần nhấn vào phím **PD** để chọn chế độ market. Chế độ vào lệnh sẽ chuyển qua market và chuyển thành nút **MK**. Để vào lệnh bạn cần nhấn vào nút BUY hoặc SELL tương ứng     
- Với lệnh BUY: kazan sẽ sử dụng cạnh dưới của hình chữ nhật làm điểm stoploss           
- Với lệnh SELL: kazan sẽ sử dụng cạnh trên của hình chữ nhật làm điểm stoploss           

Điển entry sẽ là giá hiện tại và takeprofit sẽ được tính dựa theo risk/reward trong phần config

**Lệnh pending:**    
- Với lệnh BUY: kazan sẽ sử dụng cạnh dưới của hình chữ nhật làm điểm stoploss, cạnh dưới làm điểm entry           
- Với lệnh SELL: kazan sẽ sử dụng cạnh trên của hình chữ nhật làm điểm stoploss, cạnh trên làm điểm entry    

**Note:**     
- Kazan sẽ vào lệnh dựa trên hình chữ nhật. Nếu có nhiều hơn 1 hình chữ nhật kazan sẽ hiểu bạn muốn vào 2 lệnh cùng với 1 khối lượng bạn yêu cầu.      
- Mỗi hình chữ nhật chỉ sử dụng để vào lệnh 1 lần. Nếu muốn vào lại hãy nhấn phím "RR"       