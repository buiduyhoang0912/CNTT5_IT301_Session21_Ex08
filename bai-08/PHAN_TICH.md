# Phân tích lỗi: doanh thu theo khoảng ngày

## 1. Mảng cộng dồn và phép trừ hiện tại (ngày 3 đến 5)

Với doanh thu `[42, 38, 51, 60, 75, 80, 47, 39, 55, 63]`, mảng cộng dồn là:

`[0, 42, 80, 131, 191, 266, 346, 393, 432, 487, 550]`

Mã cũ tính `prefix[5] - prefix[3] = 266 - 131 = 135`. Phần tử đầu là tổng 5 ngày đầu, phần tử sau là tổng 3 ngày đầu; hiệu này chỉ gồm ngày 4 và ngày 5 (`60 + 75`), bỏ ngày 3.

## 2. Đổi ngày sang vị trí

Đoạn Python không gồm chỉ số cuối, nên ngày 3 đến hết ngày 5 là `revenue[2:5]`: `lo = 2`, `hi = 5`. Tổng quát, ngày `first_day` đến hết `last_day` là `revenue[first_day - 1:last_day]`, do đó:

`prefix[last_day] - prefix[first_day - 1]`

## 3. Khoảng một ngày

Mã cũ trừ `prefix[d] - prefix[d]`, nên mọi khoảng từ ngày `d` đến chính ngày `d` đều bằng 0. Sau khi sửa, `period_total(prefix, 1, 1)` tính `prefix[1] - prefix[0] = 42 - 0 = 42`, đúng doanh thu ngày đầu.

## 4. Không truy cập ngoài mảng

Với `1 <= first_day <= last_day <= n`, chỉ số `first_day - 1` nằm trong `[0, n - 1]`, còn `last_day` nằm trong `[1, n]`. Cả hai đều hợp lệ với `prefix` có chỉ số từ `0` đến `n`. Khi `first_day = 1`, công thức dùng `prefix[0]`, phần tử tổng tiền tố ban đầu bằng 0.

## 5. Vì sao chậm

Trong vòng lặp của `answer_all`, mã cũ gọi `build_prefix(revenue)` cho từng câu hỏi. Với 20.000 ngày và 20.000 câu hỏi, riêng việc dựng prefix lặp lại thực hiện khoảng `20.000 × 20.000 = 400.000.000` phép cộng. Mã sau sửa dựng một lần, chỉ khoảng 20.000 phép cộng để tạo prefix; mỗi câu hỏi chỉ cần một phép trừ.

## 6. Khi dữ liệu thay đổi

Nếu doanh thu một ngày thay đổi sau khi đã dựng prefix, mảng prefix không tự cập nhật và các câu trả lời tiếp theo có thể sai. Cần dựng lại prefix (hoặc dùng cấu trúc dữ liệu hỗ trợ cập nhật) sau khi thay đổi.

## 7. Độ phức tạp trước và sau khi sửa

Trước khi sửa, `answer_all` dựng prefix O(n) cho từng câu hỏi và trả lời mỗi câu O(1), nên tổng là O(nq + q), thường viết O(nq). Sau khi sửa, dựng prefix O(n) một lần rồi xử lý q câu hỏi O(1) mỗi câu, tổng O(n + q). Bộ nhớ phụ trợ là O(n) cho prefix và O(q) cho danh sách dòng kết quả.

## 8. Bộ dữ liệu thử

| Câu hỏi | Kết quả mong đợi (cộng tay) | Kết quả sau khi sửa |
|---|---|---|
| `revenue = [42, 38, 51, 60, 75, 80, 47, 39, 55, 63]`, `queries = [(1, 1)]` (một ngày đầu) | `42` | `["Ngày 1 đến 1: 42 triệu đồng"]` |
| Cùng doanh thu, `queries = [(10, 10)]` (một ngày cuối) | `63` | `["Ngày 10 đến 10: 63 triệu đồng"]` |
| Cùng doanh thu, `queries = [(1, 10)]` (cả kỳ) | `42 + 38 + 51 + 60 + 75 + 80 + 47 + 39 + 55 + 63 = 550` | `["Ngày 1 đến 10: 550 triệu đồng"]` |
| Cùng doanh thu, `queries = [(3, 4)]` (hai ngày liền nhau) | `51 + 60 = 111` | `["Ngày 3 đến 4: 111 triệu đồng"]` |
| Cùng doanh thu, `queries = []` (danh sách câu hỏi rỗng) | Không có câu trả lời | `[]` |

Kết quả chạy thật tương ứng với các kết quả trên; đã kiểm tra bằng `pytest -q` cùng lệnh chạy kịch bản ở cuối `doanh_thu_ngay.py`.
