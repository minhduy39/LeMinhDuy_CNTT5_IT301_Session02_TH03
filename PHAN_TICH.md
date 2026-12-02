# Phân tích và thiết kế: check-in Vietjet

## 1. Input / Output

| Chức năng      | Dữ liệu nhập (kiểu)  | Kết quả in ra khi hợp lệ                      | Thông báo trong các bẫy                  |
|----------------|----------------------|-----------------------------------------------|------------------------------------------|
| 1 (3 cách xem) |Cách xem (chuỗi 1/2/3)|Cách 1: cả danh sách rồi Tổng: <n> hành khách. |Lỗi: Số hành khách phải là số nguyên      |
|                |                      |Cách 2, 3: k người đầu/cuối                    |dương. Lựa chọn không hợp lệ              |
| 2              |Mã, họ tên, hành lý   |Đã check-in <MÃ> ở vị trí <i>/<n>              |Mã đặt chỗ <MÃ> đã check-in               |
|                |                      |                                               |Họ tên không được để trống                |
| 3 (2 cách tìm) |Cách tìm , mã đặt chỗ |Tìm tuần tự: <hành khách>. hoặc Tìm có dừng sớm|Mã đặt chỗ phải gồm 2 chữ cái và 3 chữ số |
| 4              |Không nhập            |Tổng hành lý: kg. Vượt 20 kg: <m> hành khách   |Danh sách rỗng: 0 kg, 0 hành khách        |
| Menu chính,    |Lựa chọn              |Chạy chức năng tương ứng                       |Lựa chọn không hợp lệ                     |
| menu phụ       |                           
## 2. Luồng chương trình
passengers = bản sao danh sách mẫu (luôn tăng dần theo mã)
lặp mãi:
    in menu, đọc lựa chọn (bỏ khoảng trắng hai đầu)
    "1": hỏi cách xem
         "1": in tất cả + tổng
         "2"/"3": hỏi k, parse_count, in first_k / last_k
         khác: "Lựa chọn không hợp lệ."
    "2": đọc mã, họ tên, hành lý; check_in; ValueError thì in "Lỗi: ..."
    "3": hỏi cách tìm ("1"/"2", khác thì báo sai và quay lại menu chính)
         đọc mã, normalize_code; find_linear hoặc find_early_stop
         in kết quả kèm số lần so sánh
    "4": baggage_stats, in tổng kg và số hành khách vượt 20 kg
    "5": in lời chào, thoát vòng lặp
    ngược lại: in "Lựa chọn không hợp lệ, vui lòng nhập số từ 1 đến 5."
## 3. Số lần so sánh của hai cách tìm

| Mã    | Tìm tuần tự | Tìm có dừng sớm               |
|-------|-------------|-------------------------------|
| DN452 |4            |4                              |
| CA000 |6            |3 (gặp CK310 > CA000 thì dừng) |
| AA000 |6            |1 (AB123 đã lớn hơn AA000)     |
| ZZ999 |6            |6                              |

Nhận xét và Big-O:
Dừng sớm có lợi khi mã không có và nhỏ hơn hoặc nằm giữa dải mã (CA000 tiết kiệm 3 bước, AA000 tiết kiệm 5 bước).
Khi mã có trong danh sách (DN452), hai cách bằng nhau, vì cả hai đều dừng ngay tại vị trí đó.
Khi mã lớn hơn mọi mã trong danh sách (ZZ999), dừng sớm không có lợi vì phải duyệt hết.
Big-O xấu nhất: cả hai đều O(n) (n bước). Dừng sớm chỉ giảm số bước trong nhiều trường hợp, không đổi tốc độ tăng theo n
## 4. Chi phí check-in giữ thứ tự; bộ nhớ phụ của thống kê
Tìm vị trí chèn duyệt từ đầu, xấu nhất n lần so sánh, nên O(n). insert ở vị trí i phải dời các phần tử phía sau sang phải, xấu nhất n phần tử (chèn vào đầu), nên cũng O(n). Tổng: O(n) + O(n) = O(n) bước, tức khoảng 2n bước trong trường hợp xấu nhất. Chèn ở cuối thì không phải dời, nhưng vẫn phải đi hết danh sách để tìm vị trí
