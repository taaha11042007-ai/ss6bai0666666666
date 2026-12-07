
# Phân tích lỗi: chèn điểm dừng vào lộ trình

## 1. Chạy tay chèn "Chợ Lớn" (mã hiện tại)

Ban đầu:

_data = ["Đón khách", "Bến Thành", "Sân bay", None]

| Vòng (j) | Lệnh gán | _data sau vòng |
|---|---|---|
| 1 | _data[2] = _data[1] | ["Đón khách", "Bến Thành", "Bến Thành", None] |
| 2 | _data[3] = _data[2] | ["Đón khách", "Bến Thành", "Bến Thành", "Bến Thành"] |

Vòng làm mất "Sân bay":

Vòng đầu tiên tại j = 1 ghi đè _data[2] bằng giá trị tại _data[1]. Vì vậy "Sân bay" bị mất và "Bến Thành" xuất hiện hai lần.

## 2. Vòng dịch đúng chiều; chạy tay lại

Vòng dịch phải thực hiện từ cuối về đầu để tránh ghi đè dữ liệu chưa được dịch.

| Vòng (j) | Lệnh gán | _data sau vòng |
|---|---|---|
| 3 | _data[3] = _data[2] | ["Đón khách", "Bến Thành", "Sân bay", "Sân bay"] |
| 2 | _data[2] = _data[1] | ["Đón khách", "Bến Thành", "Bến Thành", "Sân bay"] |

Sau đó gán "Chợ Lớn" vào vị trí 1.

Kết quả: ["Đón khách", "Chợ Lớn", "Bến Thành", "Sân bay"].

Số tham chiếu đã dịch: 2.

## 3. Vì sao lần chèn thứ hai báo IndexError

Sau lần chèn đầu tiên:

- _capacity = 4
- _size = 4

Mảng đã đầy. Lần chèn tiếp theo cần thêm một ô lưu trữ nhưng mã cũ không gọi _resize trước khi dịch phần tử. Do đó chương trình truy cập chỉ số ngoài phạm vi và gây IndexError.

Cần mở rộng gấp đôi dung lượng trước khi thực hiện vòng dịch.

## 4. Chỉ số âm

Mã cũ không xử lý chỉ số âm. Khi index = -1, vòng range(-1, size) không dịch phần tử và phép gán _data[-1] ghi vào ô cuối của vùng lưu trữ.

Theo đặc tả:

- index = -1 với 4 phần tử phải chuyển thành 3, tức chèn trước điểm cuối.
- index = -99 với 4 phần tử phải chuyển thành 0, tức chèn đầu.

## 5. Số tham chiếu phải dịch; Big-O

Với lộ trình có 6 điểm:

| Chèn vào | Số tham chiếu dịch |
|---|---:|
| 0 | 6 |
| 2 | 4 |
| len | 0 |

Trường hợp xấu nhất là chèn đầu danh sách, phải dịch toàn bộ n phần tử, có độ phức tạp O(n).

Trường hợp tốt nhất là chèn cuối danh sách, không phải dịch phần tử nào, có độ phức tạp O(1), nếu không tính chi phí mở rộng mảng.

## 6. Bộ dữ liệu thử

| Dữ liệu | Kết quả mong đợi | Sau khi sửa |
|---|---|---|
| Lộ trình rỗng, insert(0, "A") | ["A"] | Đạt |
| ["A", "B"], insert(0, "X") khi đầy | ["X", "A", "B"] | Đạt |
| ["A", "B", "C"], insert(-1, "X") | ["A", "B", "X", "C"] | Đạt |
| ["A", "B"], insert(99, "X") | ["A", "B", "X"] | Đạt |
