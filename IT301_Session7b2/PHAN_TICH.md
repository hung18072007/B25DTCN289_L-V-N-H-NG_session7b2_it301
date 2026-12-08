# Phân tích và thiết kế: lộ trình Ahamove

## 1. Input / Output

| Chức năng | Dữ liệu nhập | Kết quả hợp lệ | Gặp bẫy |
|---|---|---|---|
| 1. Xem lộ trình | Không nhập | In các điểm nối với nhau bằng mũi tên | Rỗng báo Lộ trình đang trống |
| 2. Chèn điểm dừng | Vị trí chèn, tên điểm | Chèn vào đúng chỗ và báo số điểm đã dịch | Sai vị trí, không phải số hoặc tên trống báo Lỗi |
| 3. Xóa điểm dừng | Vị trí xóa | Xóa điểm và báo số điểm đã dịch | Rỗng, sai vị trí hoặc không phải số báo Lỗi |
| 4. Sắp lại lộ trình | Chọn 1 hoặc 2, thêm k nếu chọn 2 | Đảo ngược hoặc xoay từ điểm k và báo số lần đổi chỗ | Vị trí k sai báo Lỗi, chọn sai báo Lựa chọn không hợp lệ |
| Menu | Chọn số từ 1 đến 5 | Chạy mục chọn, chọn 5 thì thoát | Ngoài 1 đến 5 báo Lựa chọn không hợp lệ |

## 2. Luồng chương trình
1. Tạo lộ trình mẫu gồm 5 điểm dừng.
2. Lặp lại việc in menu chính và nhận lựa chọn từ 1 đến 5.
3. Chọn 1: in lộ trình hiện tại đánh số từ 1.
4. Chọn 2: nhập vị trí và tên, thêm 1 chỗ ở cuối rồi dịch từ cuối về để chèn.
5. Chọn 3: nhập vị trí, dịch các điểm sau lên trên rồi bỏ ô cuối bằng pop().
6. Chọn 4: chọn 1 để đảo ngược cả lộ trình, hoặc chọn 2 để xoay bằng 3 lần đảo đoạn.
7. Chọn 5: in lời chúc và thoát, nhập sai thì báo lỗi rồi lặp lại.

## 3. Số điểm phải dịch

| Thao tác | Vị trí 1 | Giữa | Cuối | Big-O |
|---|---|---|---|---|
| Chèn | n | Khoảng n / 2 | 0 | O(n) |
| Xóa | n - 1 | Khoảng n / 2 | 0 | O(n) |

## 4. Xoay bằng ba lần đảo
Ban đầu: Kho Quận 1, Chợ Bến Thành, Nhà thờ Đức Bà, Landmark 81, Thảo Điền (xoay bắt đầu từ k = 3):

| Bước | Lộ trình sau bước |
|---|---|
| Đảo đoạn đầu | Chợ Bến Thành, Kho Quận 1, Nhà thờ Đức Bà, Landmark 81, Thảo Điền |
| Đảo đoạn sau | Chợ Bến Thành, Kho Quận 1, Thảo Điền, Landmark 81, Nhà thờ Đức Bà |
| Đảo cả list | Nhà thờ Đức Bà, Landmark 81, Thảo Điền, Kho Quận 1, Chợ Bến Thành |

- Vì sao ba lần đảo đúng: hai lần đầu chỉ làm đảo ngược thứ tự trong từng đoạn, đến lần thứ ba lật cả list lại thì đoạn sau lên đứng trước và cả hai đoạn đều quay về đúng thứ tự ban đầu.
- Số lần đổi chỗ: tối đa khoảng n lần (ví dụ 200.000 điểm với k = 100.001 đổi chỗ 200.000 lần).
- Bộ nhớ phụ: cách 3 lần đảo chỉ tốn O(1) vì đổi chỗ trực tiếp, còn cách cắt lát tạo list mới tốn tới O(n).
