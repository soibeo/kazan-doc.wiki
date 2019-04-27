| Config             | Risk Order Config                                                                                 |
|--------------------|---------------------------------------------------------------------------------------------------|
| risk               | Risk tính theo % tài khoản. Phần này có thể change ở ngoài giao diện vào lệnh                     |
| riskAmount         | Số tiền chấp nhật mất tối đa cho giao dịch này. Phần này có thể change ở ngoài giao diện          |
| riskCalculate      | 2 chế độ chọn tính toán risk dựa theo RISK_EQUITY(tính cả P/L của lệnh trạng thái) hoặc RISK_BALANCE(chỉ tính theo ballance)                               |

Ở ngoài giao diện vào lệnh sẽ hiển thị 2 ô **By %** (risk) và **By $** (riskAmount).  Bạn có thể setup sẵn phần này cho việc vào lệnh.     
Kazan sẽ dựa vào 2 config này để tính toán ra số lượng vốn tối đa mà bạn chấp nhật đầu tư cho chiến lược này.   
Bạn có thể yên tâm vì sẽ không bao giờ mất tiền vượt quá mức cho phép này      
Nếu số lượng nhỏ hơn mức cho phép kazan sẽ thông báo cho bạn.      
Nếu bạn điền cả 2 mục kazan sẽ ưu tiên lấy ở mục riskAmount và không sử dụng số %       

