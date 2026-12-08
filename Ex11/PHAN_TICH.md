# 1. Input / Output
Hàm             Đầu vào (kiểu dữ liệu)      Trả về khi hợp lệ                   Trả về trong các bẫy
digits_value    digits (String)             Số nguyên int tương ứng             Chuỗi rỗng "" hoặc có ký tự lạ
parse_amount    text (String)               Số nguyên int sau khi chuẩn hóa     "", "đ", "1.23.456", "1234.
total_amounts   texts (List các String)     Bộ (tổng tiền hợp lệ, số dòng sai)  List rỗng [] -> (0, 0).

# 2. Ba câu hỏi kiểm tra

Câu hỏi         digits_value                                        total_amounts
Cơ sở           Chuỗi rỗng "" trả về None; chuỗi 1 ký tự trả về     List rỗng [] trả về (0, 0)
                giá trị 0..9 nếu là chữ số, ngược lại None
Phần ghép       rest = digits_value(digits[:-1]); nếu rest là       Gọi đệ quy phần sau -> (tong, loi). Đọc phần tử
                None hoặc ký tự cuối không phải chữ số thì trả      đầu bằng parse_amount: hợp lệ -> (val + tong, loi);
                về None, ngược lại trả về rest * 10 + last          None -> (tong, loi + 1)
Tiến về cơ sở   Mỗi lần gọi cắt bỏ 1 ký tự cuối (digits[:-1]),      Mỗi lần gọi cắt bỏ 1 phần tử đầu (texts[1:]),
                độ dài giảm 1 cho đến khi còn 1 ký tự               số phần tử giảm 1 cho đến khi list rỗng

# 3. Chạy tay digits_value("305"); None được truyền lên thế nào

Chạy tay digits_value("305"):
Lần gọi 1: digits_value("305") -> gọi digits_value("30"), giữ lại "5"
Lần gọi 2: digits_value("30") -> gọi digits_value("3"), giữ lại "0"
Lần gọi 3: digits_value("3") -> chạm cơ sở, trả về 3
Quay lên tầng 2: 3 * 10 + 0 = 30 -> trả về 30
Quay lên tầng 1: 30 * 10 + 5 = 305 -> trả về 305
Cách None được truyền lên:
Khi một tầng gặp ký tự lạ thì trả về None ngay lập tức.
Các tầng trên kiểm tra thấy kết quả đệ quy là None nên không nhân 10 hay cộng thêm mà trả thẳng None lên đến tầng ngoài cùng.

# 4. Các bước của parse_amount

Bước 1: Bỏ khoảng trắng hai đầu bằng strip().
Bước 2: Nếu cuối chuỗi có chữ "đ" thì bỏ chữ "đ" và bỏ tiếp khoảng trắng đứng trước nó.
Bước 3: Kiểm tra nếu chuỗi rỗng thì trả về None.
Bước 4: Nếu có dấu "." thì tách thành các nhóm; kiểm tra nhóm đầu dài 1 đến 3, các nhóm sau dài đúng 3; sai trả về None, đúng thì ghép lại thành chuỗi liền.
Bước 5: Gọi digits_value() để kiểm tra toàn bộ là chữ số và trả về số nguyên.
Thứ tự bắt buộc: Phải bỏ khoảng trắng trước mới nhận diện được chữ "đ" ở cuối; phải bỏ chữ "đ" trước khi tách dấu chấm để nhóm cuối không bị thừa ký tự; phải kiểm tra nhóm dấu chấm trước khi gọi digits_value() để không bỏ sót lỗi sai vị trí dấu chấm.

# 5. Bỏ chữ số cuối và bỏ chữ số đầu

Bỏ chữ số cuối: digits_value(digits[:-1]) * 10 + last, hệ số nhân luôn cố định là 10.
Bỏ chữ số đầu: first * 10^(len - 1) + digits_value(digits[1:]).
Cách bỏ chữ số đầu cần biết thêm thông tin là độ dài của chuỗi hiện tại (số chữ số đứng sau) để tính đúng lũy thừa của 10.

# 6. Độ phức tạp
Hàm             Big-O thời gian                 Lý do
digits_value    O(d^2) nếu cắt chuỗi            Đệ quy d tầng (d là số chữ số); mỗi tầng cắt chuỗi digits[:-1]
(O(d) nếu dùng chỉ số)          tốn O(d) sao chép nên tổng là O(d^2), dùng chỉ số là O(d)
total_amounts   O(n * d^2 + n^2) nếu cắt list   Đệ quy n dòng (mỗi dòng tối đa d chữ số); cắt list texts[1:]
(O(n * d) nếu dùng chỉ số)      tốn thêm O(n^2), nếu dùng chỉ số cho cả hai hàm thì là O(n * d)