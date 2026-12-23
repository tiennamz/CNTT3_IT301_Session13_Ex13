# Phân tích và thiết kế: sổ tài xế

## 1. Input / Output

| Hàm / phương thức | Đầu vào (kiểu dữ liệu) | Trả về khi hợp lệ | Trả về trong các bẫy |
|---|---|---|---|
| is_valid_code | code (str, đã chuẩn hóa) | True nếu bắt đầu bằng TX và theo sau là 4 hoặc 5 chữ số ASCII | False với chuỗi rỗng, TX, TX123, TX123456, TX12a4, AB1234 |
| register | code (str), name (str) | Chuỗi "Đã đăng ký MÃ: TÊN" và lưu trạng thái mặc định Nghỉ | "Mã không hợp lệ: MÃ" nếu sai dạng; "Mã đã tồn tại: MÃ" nếu trùng mã (kể cả khác hoa/thường hoặc có khoảng trắng) |
| set_status | code (str), status (str) | Chuỗi "MÃ: TRẠNG THÁI" và cập nhật trạng thái, bộ đếm sẵn sàng | Kiểm tra status trước: "Trạng thái không hợp lệ: STATUS" nếu sai; "Không có tài xế MÃ" nếu chưa đăng ký; đặt lại cùng trạng thái không đổi bộ đếm |
| lookup | code (str) | Chuỗi "MÃ \| TÊN \| TRẠNG THÁI" | "Không có tài xế MÃ" nếu không tìm thấy (sau khi chuẩn hóa code) |
| count_available | Không có | Số nguyên (int) là số tài xế đang ở trạng thái Sẵn sàng | Luôn trả về giá trị bộ đếm _available_count hiện tại trong O(1), không bị ảnh hưởng bởi các lệnh bị từ chối |

## 2. Chạy tay set_status của kịch bản

| Lệnh | Trạng thái TX1001 | Trạng thái TX1002 | Bộ đếm |
|---|---|---|---|
| Ban đầu (sau khi đăng ký TX1001, TX1002) | Nghỉ | Nghỉ | 0 |
| 1. set_status("TX1001", "Sẵn sàng") | Sẵn sàng | Nghỉ | 1 |
| 2. set_status("tx1002", "Sẵn sàng") | Sẵn sàng | Sẵn sàng | 2 |
| 3. set_status("TX1002", "Đang chở khách") | Sẵn sàng | Đang chở khách | 1 |
| 4. set_status("TX1001", "Sẵn sàng") | Sẵn sàng | Đang chở khách | 1 |
| 5. set_status("TX9999", "Nghỉ") | Sẵn sàng | Đang chở khách | 1 |
| 6. set_status("TX1001", "Bay") | Sẵn sàng | Đang chở khách | 1 |

## 3. Giá trị lưu trong HashTable

Mỗi khóa là mã tài xế đã chuẩn hóa (ví dụ "TX1001"), giá trị lưu kèm là một danh sách 2 phần tử [name, status] (ví dụ ["Nguyễn Văn An", "Nghỉ"]). Vì list trong Python là kiểu dữ liệu có thể thay đổi tại chỗ (mutable), khi set_status gọi self._table.get(normalized) để lấy tham chiếu tới list này, ta chỉ cần gán trực tiếp info[1] = status mà không phải gọi self._table.put(...) lại.

Minh họa các ô (bucket) của bảng băm dung lượng 8 sau khi đăng ký TX1001 và TX1002 (chỉ số băm tính bằng _index: TX1001 vào ô 4, TX1002 vào ô 5):

| Chỉ số ô | Nội dung bucket |
|---|---|
| 0..3 | [] |
| 4 | [["TX1001", ["Nguyễn Văn An", "Nghỉ"]]] |
| 5 | [["TX1002", ["Trần Thị Bình", "Nghỉ"]]] |
| 6..7 | [] |

## 4. Vì sao count_available là O(1)

Hàm count_available() chỉ trả về giá trị của biến đếm nguyên self._available_count được duy trì sẵn và cập nhật tăng/giảm đúng 1 đơn vị mỗi khi có tài xế chuyển vào hoặc rời khỏi trạng thái "Sẵn sàng" trong set_status, nên không cần duyệt qua bảng băm và đạt độ phức tạp O(1).

Nếu count_available() duyệt toàn bộ bảng băm có 100.000 tài xế, mỗi lần gọi tốn khoảng 100.000 phép so sánh; khi màn hình điều phối gọi 100.000 lần liên tiếp, tổng số phép so sánh sẽ lên tới 100.000 x 100.000 = 10.000.000.000 (10 tỷ phép so sánh), vượt xa giới hạn 3 giây.

## 5. Kiểm tra mã đã tồn tại

Trong register, sau khi chuẩn hóa và kiểm tra hợp lệ, ta gọi self._table.get(normalized) is not None. Nhờ bảng băm tự mở rộng giữ hệ số tải không vượt quá 0,75, độ dài trung bình mỗi bucket là O(1), nên thao tác kiểm tra trùng mã đạt chi phí trung bình O(1).

Phải chuẩn hóa bằng normalize(code) trước khi kiểm tra vì hàm băm tính chỉ số từ từng ký tự của chuỗi đầu vào: nếu không chuẩn hóa, " tx1001 ", "Tx1001" và "TX1001" sẽ cho ra các giá trị băm và khóa khác nhau, dẫn đến lưu trùng cùng một tài xế vào nhiều ô khác nhau.

## 6. Bộ dữ liệu thử

| Đầu vào | Kết quả mong đợi | Kết quả chạy thật |
|---|---|---|
| register(" tx1002 ", "Bình") rồi lookup("Tx1002") | "Đã đăng ký TX1002: Bình" và "TX1002 \| Bình \| Nghỉ" | Đúng như mong đợi |
| register("TX1001", "An") rồi register("tx1001", "Cường") | "Mã đã tồn tại: TX1001", tên vẫn là "An" | Đúng như mong đợi |
| register("TX12a4", "X") và register("AB1234", "X") | "Mã không hợp lệ: TX12A4" và "Mã không hợp lệ: AB1234" | Đúng như mong đợi |
| set_status("TX1001", "Sẵn sàng") hai lần liên tiếp | Cả hai trả "TX1001: Sẵn sàng", count_available() == 1 | Đúng như mong đợi |
| set_status("TX9999", "Bay") | "Trạng thái không hợp lệ: Bay" (kiểm tra trạng thái trước) | Đúng như mong đợi |
| Đăng ký 100.000 tài xế, đổi 50.000 sang Sẵn sàng, gọi count_available() 100.000 lần | Hoàn thành dưới 3 giây, count_available() == 50000 | Đạt (pass trong giới hạn 3 giây) |

## 7. Độ phức tạp

| Hàm | Thời gian | Bộ nhớ phụ |
|---|---|---|
| is_valid_code | O(1) (độ dài mã hợp lệ tối đa 7 ký tự, kiểm tra cố định) | O(1) |
| register | O(1) trung bình (nhờ HashTable có hệ số tải <= 0,75); O(n) khi _resize nhưng khấu hao vẫn O(1) | O(1) cho mỗi bản ghi mới (O(n) cho toàn bảng n tài xế) |
| set_status | O(1) trung bình (tra HashTable bằng get và sửa trực tiếp phần tử list) | O(1) |
| lookup | O(1) trung bình (tra HashTable bằng get) | O(1) |
| count_available | O(1) (trả về biến đếm _available_count) | O(1) |
