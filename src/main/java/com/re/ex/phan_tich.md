Phần 1 - Phân tích logic:

Tại sao Line Coverage cao nhưng vẫn có bug logic: Line Coverage chỉ phản ánh rằng các dòng mã đã được thực thi trong quá trình kiểm thử. Một dự án có thể đạt 90% Line Coverage nếu hầu hết các dòng đều được chạy ít nhất một lần. Tuy nhiên, điều này không đảm bảo rằng tất cả các nhánh logic (if/else, switch, try/catch) đã được kiểm thử đầy đủ. Do đó, các lỗi logic vẫn có thể tồn tại ở những nhánh chưa được test.

Khác biệt giữa Line Coverage và Branch Coverage:

Line Coverage: đo lường tỷ lệ số dòng mã được thực thi.

Branch Coverage: đo lường tỷ lệ các nhánh điều kiện (true/false, các case trong switch, các khối catch) được kiểm thử.

Tại sao Branch Coverage quan trọng hơn: Branch Coverage giúp đảm bảo rằng mọi con đường logic đều được kiểm thử, từ đó phát hiện các lỗi tiềm ẩn trong điều kiện rẽ nhánh. Line Coverage có thể bỏ sót các nhánh không được thực thi, trong khi Branch Coverage buộc phải kiểm tra cả hai chiều của điều kiện, giúp phát hiện lỗi logic sớm hơn và giảm thiểu rủi ro trên môi trường staging.

Ví dụ minh họa:

Ví dụ 1 (Java):

java
public String checkStatus(int code) {
if (code > 0) {
return "Success";
} else {
return "Failure";
}
}
Test chỉ chạy với code = 1. Line Coverage đạt 100% vì cả hai dòng trong if và else đều được thực thi. Tuy nhiên, Branch Coverage chỉ đạt 50% vì nhánh else chưa được kiểm thử. Nếu logic trong else sai, Line Coverage sẽ không phát hiện, nhưng Branch Coverage sẽ buộc phải kiểm thử nhánh này.

Ví dụ 2 (Python):

python
def calculate_discount(price, is_member):
if is_member:
if price > 100:
return price * 0.9
else:
return price * 0.95
else:
return price
Test chỉ chạy với is_member = True và price = 120. Line Coverage cao vì nhiều dòng được thực thi. Tuy nhiên, Branch Coverage thấp vì chưa kiểm thử nhánh is_member = False và price <= 100. Nếu logic trong các nhánh này sai, Line Coverage không phát hiện, nhưng Branch Coverage sẽ buộc phải kiểm thử để đảm bảo tính đúng đắn.