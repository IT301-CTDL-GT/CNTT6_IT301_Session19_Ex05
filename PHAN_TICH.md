# Phân tích lỗi: máy gom đơn đứng yên khi tra mã tuyến

## 1. Chạy tay find_route(routes, "TD-11"), giới hạn 5 vòng

Danh sách có 6 mã, từ chỉ số 0 đến 5. Độ dài đoạn đang xét được tính bằng `hi - lo + 1`.

| Vòng | lo | hi | mid | routes[mid] | Quyết định | Độ dài đoạn |
|---|---|---|---|---|---|---|
| 1 | 0 | 5 | 2 | Q1-07 | Nhỏ hơn TD-11, đặt `lo = mid` nên thành 2 | 6 → 4 |
| 2 | 2 | 5 | 3 | Q3-02 | Nhỏ hơn TD-11, đặt `lo = mid` nên thành 3 | 4 → 3 |
| 3 | 3 | 5 | 4 | TD-05 | Nhỏ hơn TD-11, đặt `lo = mid` nên thành 4 | 3 → 2 |
| 4 | 4 | 5 | 4 | TD-05 | Nhỏ hơn TD-11, `lo = mid` vẫn là 4 | 2 → 2 |
| 5 | 4 | 5 | 4 | TD-05 | Lặp lại quyết định trước, `lo` và `hi` không đổi | 2 → 2 |

## 2. Câu hỏi soát lỗi có câu trả lời "không"

Câu hỏi là: “Đoạn có ngắn đi ít nhất một phần tử sau mỗi vòng chưa tìm thấy không?” Từ vòng 4, câu trả lời là **không**. Dòng `lo = mid` gây ra lỗi: khi đoạn còn hai phần tử, `mid == lo`; gán `lo = mid` không loại bỏ phần tử nào.

## 3. Lỗi thứ hai khi chỉ sửa dòng thứ nhất rồi tra AA-00

Giả sử đã sửa `lo = mid` thành `lo = mid + 1`, nhưng chưa sửa `hi = mid`.

| Vòng | lo | hi | mid | routes[mid] | Quyết định | Độ dài đoạn |
|---|---|---|---|---|---|---|
| 1 | 0 | 5 | 2 | Q1-07 | Lớn hơn AA-00, đặt `hi = mid` thành 2 | 6 → 3 |
| 2 | 0 | 2 | 1 | Q1-01 | Lớn hơn AA-00, đặt `hi = mid` thành 1 | 3 → 2 |
| 3 | 0 | 1 | 0 | BT-02 | Lớn hơn AA-00, đặt `hi = mid` thành 0 | 2 → 1 |
| 4 | 0 | 0 | 0 | BT-02 | `hi = mid` vẫn là 0 | 1 → 1 |

Hàm vẫn không dừng. Dòng `hi = mid` là lỗi thứ hai; cần dùng `hi = mid - 1` để bỏ phần tử `mid` đã xét.

## 4. Vì sao ba lần tra đầu không bị treo

`Q1-07` được tìm thấy ngay ở giữa danh sách. Với `BT-02` và `Q1-01`, các bước so sánh đi về phía trái cho đến khi gặp đúng mã. Vì hàm trả về ngay khi gặp mã bằng nhau nên hai lỗi cập nhật biên chưa làm vòng lặp lặp vô hạn trong các lần tra đó. Các mã này không kiểm tra được nhánh làm `lo` tăng.

## 5. Vì sao hàm sau khi sửa luôn dừng

Mỗi vòng chưa tìm thấy đều loại bỏ `routes[mid]`, vì phần tử đó đã được so sánh và không bằng mã cần tìm. Nếu `routes[mid] < route`, ta đặt `lo = mid + 1`, bỏ `lo` cũ cho đến `mid`. Nếu `routes[mid] > route`, ta đặt `hi = mid - 1`, bỏ `mid` cho đến `hi` cũ. Vì vậy độ dài `hi - lo + 1` giảm ít nhất 1 mỗi vòng; cuối cùng `lo > hi` và hàm trả `None`.

## 6. Số vòng nhiều nhất với 500 tuyến

Nhiều nhất **9 vòng**. Mỗi vòng chia đoạn còn lại xuống tối đa khoảng một nửa; `2^8 = 256 < 500 ≤ 512 = 2^9`, nên cần không quá 9 lần so sánh để tìm hoặc kết luận mã không có.

## 7. Độ phức tạp

Thời gian `O(log n)` với `n` là số tuyến; bộ nhớ phụ `O(1)` vì hàm chỉ dùng một số biến chỉ số.

## 8. Bộ dữ liệu thử

Kết quả thật dưới đây được chạy với hàm sau khi sửa.

| Bộ dữ liệu | List và mã cần tìm | Kết quả mong đợi | Kết quả thật |
|---|---|---:|---:|
| List rỗng | `[]`, tìm `Q1-01` | `None` | `None` |
| Một tuyến, mã nhỏ hơn và lớn hơn | `["Q1-01"]`, tìm `AA-00`; rồi tìm `ZZ-99` | `None`; `None` | `None`; `None` |
| Hai tuyến, tra từng tuyến | `["Q1-01", "Q1-07"]`, tìm lần lượt `Q1-01`, `Q1-07` | `0`; `1` | `0`; `1` |
| Tuyến đầu | Danh sách kịch bản, tìm `BT-02` | `0` | `0` |
| Tuyến cuối | Danh sách kịch bản, tìm `TD-11` | `5` | `5` |
| Mã không có | Danh sách kịch bản, tìm `Q2-04` và `AA-00` | `None`; `None` | `None`; `None` |
