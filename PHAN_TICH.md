# Phân tích và thiết kế: sổ quỹ Circle K

## 1. Input / Output

| Chức năng | Dữ liệu nhập (kiểu) | Kết quả in ra khi hợp lệ | Thông báo trong các bẫy |
| --- | --- | --- | --- |
| 1 | Cách xem; cách 2 thêm số giao dịch k | Cách 1 in toàn bộ kèm số dư sau từng giao dịch; cách 2 in k giao dịch gần nhất, mới nhất trước | k sai: Lỗi: Số giao dịch phải là số nguyên dương. Chọn sai: Lựa chọn không hợp lệ. |
| 2 | Loại THU hoặc CHI, số tiền | Tự sinh mã GD tiếp theo, ghi vào cuối sổ và in Đã ghi mã kèm số dư mới | Sổ giữ nguyên và báo lỗi: loại khác THU/CHI, số tiền không phải nguyên dương, hoặc chi lớn hơn số dư |
| 3 | Cách báo cáo (chuỗi 1, 2) | Cách 1 in tổng thu, tổng chi, số dư; cách 2 in top 3 khoản chi lớn nhất | Chưa có khoản chi: Chưa có khoản chi nào. Chọn sai: Lựa chọn không hợp lệ. |
| 4 | Không nhập | Bảng thời gian tính số dư, tỉ lệ tăng và getsizeof list sổ với n = 20000, 40000, 80000 | Không có |
| Menu chính, menu phụ | Lựa chọn chức năng | Chạy chức năng 1 đến 4; chọn 5 in Chốt ca với số dư kèm tiền và thoát | Menu chính sai: Lựa chọn không hợp lệ, vui lòng nhập số từ 1 đến 5. Menu phụ sai: Lựa chọn không hợp lệ. |

## 2. Luồng chương trình

Tạo sổ quỹ mẫu gồm 6 giao dịch với quỹ đầu ca 2.000.000đ
Lặp lại việc in menu chính và đọc lựa chọn từ 1 đến 5
Chọn 1: hiện menu phụ xem toàn bộ kèm số dư tính trong một lượt duyệt hoặc xem k giao dịch gần nhất
Chọn 2: nhập loại và số tiền, kiểm tra hợp lệ và đủ quỹ rồi ghi vào cuối sổ, in mã mới và số dư
Chọn 3: hiện menu phụ xem tổng thu chi số dư hoặc top 3 khoản chi lớn nhất
Chọn 4: chạy benchmark bằng timeit và sys.getsizeof rồi in bảng so sánh
Chọn 5: in thông báo chốt ca kèm số dư cuối và thoát. Nhập sai menu thì báo lỗi rồi hỏi lại

## 3. Hai cách tính số dư từng dòng

| Cách | Số phép cộng với n giao dịch | Big-O | Ước tính với 40.000 |
| --- | --- | --- | --- |
| Cộng lại từ đầu cho mỗi dòng | n(n + 1) / 2 | O(n^2) | Khoảng 800 triệu phép tính, mất khoảng 40 giây |
| Một lượt duyệt | n | O(n) | Đúng 40.000 phép tính, chỉ mất khoảng 2 đến 5 ms |

## 4. Số đo trên máy của bạn

| n | Tính số dư | getsizeof list sổ |
| --- | --- | --- |
| 20.000 | 0.95 | 173016 |
| 40.000 | 2.15 (x2.3) | 351064 |
| 80.000 | 3.90 (x1.8) | 711960 |

Nhận xét:
-Khi n gấp đôi, thời gian tính số dư tăng khoảng 2 lần, khớp với O(n); kích thước getsizeof của list sổ cũng tăng khoảng 2 lần
-list sổ không tính bộ nhớ các list con bên trong; nó chỉ đo bản thân list sổ gồm phần thông tin đầu và mảng con trỏ trỏ tới từng list giao dịch
