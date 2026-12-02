# Phân tích và thiết kế: khung giờ cao điểm

## 1. Input / Output

| Hàm | Đầu vào (kiểu dữ liệu) | Trả về khi hợp lệ | Trả về trong các bẫy |
|---|---|---|---|
| `parse_hour(text)` | `text`: chuỗi ký tự (`str`) dạng `"HH:MM"` | Số nguyên (`int`) từ `0` đến `23` là giờ đặt đơn | - Bẫy 1 (`" 09:05 "`): trả về `9` (hợp lệ sau khi cắt khoảng trắng hai đầu)<br>- Bẫy 2 (`"24:10"`, `"07:60"`, `"9:05"`, `"ab:cd"`, `""`, không phải `str`): trả về `None` |
| `count_by_hour(times)` | `times`: danh sách (`list[str]`) các chuỗi thời điểm đặt đơn | Bộ (`tuple`) gồm `(counts, invalid_count)`:<br>- `counts`: `list` đúng 24 số nguyên (`int`), `counts[h]` là số đơn thuộc giờ `h`<br>- `invalid_count`: số nguyên (`int`) là số dòng lỗi | - Bẫy 1: tính vào ô giờ tương ứng (ví dụ `" 09:05 "` cộng vào `counts[9]`)<br>- Bẫy 2: bỏ qua và tăng `invalid_count` lên 1<br>- Bẫy 5 (`[]` hoặc toàn dòng lỗi): trả về `([0]*24, len(times))` |
| `peak_hour_message(times)` | `times`: danh sách (`list[str]`) các chuỗi thời điểm đặt đơn | Chuỗi (`str`) dạng:<br>`"Giờ cao điểm: HH:00 - HH:59 (X đơn). Bỏ qua Y dòng lỗi."` | - Bẫy 1 & 2: đếm đúng đơn hợp lệ và ghi nhận `Y` dòng lỗi<br>- Bẫy 3 (nhiều giờ bằng nhau): chọn khung giờ có chỉ số nhỏ hơn (sớm hơn)<br>- Bẫy 4 (giờ 1 chữ số): định dạng 2 chữ số, ví dụ `00:00 - 00:59`, `08:00 - 08:59`<br>- Bẫy 5 (không có đơn hợp lệ): `"Chưa có đơn hàng hợp lệ. Bỏ qua Y dòng lỗi."` |

## 2. Vì sao 24 ô đếm là đủ; các ô khác 0 sau kịch bản chạy thử

Một ngày chỉ có đúng 24 khung giờ tròn cố định đánh số từ `0` đến `23`, và yêu cầu chỉ cần biết **số lượng đơn** trong mỗi khung giờ chứ không cần thông tin chi tiết của từng đơn hàng. Vì vậy, chỉ cần dùng một danh sách `counts` gồm đúng 24 ô đếm khởi tạo bằng `0` (`counts = [0] * 24`); mỗi khi gặp một đơn hợp lệ ở giờ `h`, ta chỉ cần tăng `counts[h] += 1` mà không cần lưu lại từng đơn.

Các ô khác 0 sau khi xử lý danh sách mẫu `["20:15", " 09:05 ", "20:47", "13:30", "24:10", "21:02", "07:60", "20:59", "9:05", "13:01", "21:40"]` (và 3 dòng lỗi bị bỏ qua là `"24:10"`, `"07:60"`, `"9:05"`):

| Giờ | Số đơn |
|---|---|
| 9 | 1 |
| 13 | 2 |
| 20 | 3 |
| 21 | 2 |

## 3. Các bước kiểm tra trong parse_hour

Các bước kiểm tra một chuỗi `text` theo đúng thứ tự:
1. **Kiểm tra kiểu dữ liệu:** nếu `text` không phải `str` thì trả về `None`.
2. **Xóa khoảng trắng hai đầu:** gán `cleaned = text.strip()` (xử lý bẫy thừa khoảng trắng như `" 09:05 "`).
3. **Kiểm tra độ dài và dấu phân cách:** nếu `len(cleaned) != 5` hoặc `cleaned[2] != ":"` thì trả về `None` (loại các chuỗi rỗng `""`, thiếu số 0 ở đầu như `"9:05"`, thừa ký tự như `"123:4"`, hoặc sai dấu phân cách như `"12-30"`).
4. **Kiểm tra ký tự số:** tách `hour_str = cleaned[:2]` và `minute_str = cleaned[3:]`; nếu không phải cả hai đều chỉ gồm chữ số (`hour_str.isdigit() and minute_str.isdigit()`) thì trả về `None` (loại `"ab:cd"`, `" 1:05"`, `"-1:20"`).
5. **Chuyển sang số nguyên và kiểm tra miền giá trị:** ép kiểu `hour = int(hour_str)`, `minute = int(minute_str)`; kiểm tra `0 <= hour <= 23` và `0 <= minute <= 59`. Nếu thỏa mãn thì trả về `hour`, ngược lại trả về `None` (loại `"24:10"`, `"07:60"`).

**Vì sao phải kiểm tra độ dài, dấu `:` và ký tự số trước khi gọi `int()`:**
- Nếu không kiểm tra `len(cleaned) == 5` và `cleaned[2] == ":"` trước, việc cắt chuỗi `cleaned[:2]` hoặc `cleaned[3:]` có thể lấy nhầm phần ký tự (ví dụ `"9:05"` có `cleaned[:2]` là `"9:"` hoặc `"123:4"` có `cleaned[:2]` là `"12"` dù sai định dạng).
- Nếu gọi `int()` trực tiếp trên chuỗi chứa chữ cái hoặc ký tự lạ như `"ab:cd"`, Python sẽ ném ra ngoại lệ `ValueError` làm dừng chương trình (vi phạm yêu cầu ở Bẫy 2). Kiểm tra định dạng trước giúp loại bỏ chuỗi lỗi an toàn và nhanh chóng.

## 4. Mã giả của peak_hour_message

```text
HÀM peak_hour_message(times):
    counts, invalid_count <- count_by_hour(times)
    best_hour <- -1
    max_orders <- 0

    DUYỆT hour TỪ 0 ĐẾN 23:
        NẾU counts[hour] > max_orders THÌ:
            max_orders <- counts[hour]
            best_hour <- hour

    NẾU best_hour == -1 THÌ:
        TRẢ VỀ "Chưa có đơn hàng hợp lệ. Bỏ qua " + invalid_count + " dòng lỗi."

    hh <- định dạng best_hour đủ 2 chữ số (thêm 0 ở đầu nếu < 10)
    TRẢ VỀ "Giờ cao điểm: " + hh + ":00 - " + hh + ":59 (" + max_orders + " đơn). Bỏ qua " + invalid_count + " dòng lỗi."