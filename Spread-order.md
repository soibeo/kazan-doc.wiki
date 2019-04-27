| Config                  | Risk_Order_Config_                                                                                |
|-------------------------|---------------------------------------------------------------------------------------------------|
| calculateSpread         | Tính toán spread khi vào lệnh                                                                     |
| spreadBuffer            | Buffer thêm tỉ lệ % của spread khi vào lệnh                                                       |
| atrPercentageOnEntry    | Điều chỉnh điểm vào lệnh dựa theo vào atr                                                         |
| atrPercentageOnStopLoss | Điều chỉnh điểm stoploss dựa theo vào atr                                                         |


Là một trader chắc chắn bạn sẽ đôi lúc gặp phải trường hợp phân tích rất chính xác nhưng đôi khi thiếu một chút Bid-Ask( Spread) mà không khớp.      
Một vài bạn có thói quen sau khi vào xong thì thường điều chỉnh lên 1 chút đảm bảo việc lệnh khớp được đúng.     

Với kazan chúng tôi có hỗ trợ cho việc điều chỉnh một cách tự động việc này. Bạn chỉ cần điền chính xác điểm bạn muốn đặt. Kazan sẽ tự điều chỉnh theo các thông số mà bạn đã config.     

Chế độ tính toán thêm spread sẽ tự động bật lên khi bạn bật **calculateSpread**, bạn có thể add thêm 1 chút để đề phòng việc spead nhẩy không đều với trường **spreadBuffer**  với giá trị 0.1. Với config này giá sẽ điều chỉnh như sau:   
Với lệnh buy limmit:   Tăng thêm từ giá đặt lệnh 1.1 * spread            
Với lệnh buy market và buy stop: không điều chỉnh gì      
Với lệnh sell market, limmit, stop: tăng thêm từ giá stoploss thêm 1.1*spread      

Ngoài ra bạn có thể điều chỉnh giãn thêm điểm stoploss và entry với 2 config **atrPercentageOnEntry** và **atrPercentageOnStopLoss**    