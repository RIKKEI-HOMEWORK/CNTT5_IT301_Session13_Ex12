# Phân tích và thiết kế: lượt dùng mã khuyến mãi

## 1. Input / Output

| Hàm / phương thức | Đầu vào (kiểu dữ liệu) | Trả về khi hợp lệ | Trả về trong các bẫy |
|---|---|---|---|
| `add_code(code, max_uses)` | `code: str`, `max_uses: int` | `str`: `"Đã thêm mã <MÃ> (<max_uses> lượt)"` | Mã trùng (kể cả khác hoa/thường hoặc có khoảng trắng): `"Mã đã tồn tại: <MÃ>"`. `max_uses < 1`: `"Số lượt không hợp lệ: <max_uses>"`. |
| `use(customer, code)` | `customer: str`, `code: str` | `str`: `"Áp dụng <MÃ> cho <KH> (còn <còn_lại> lượt)"` | Mã không có: `"Mã không tồn tại: <MÃ>"`. Khách đã dùng mã này (kể cả viết khác kiểu): `"<KH> đã dùng mã <MÃ>"`. Hết lượt (`remaining <= 0`): `"Mã <MÃ> đã hết lượt"`. |
| `remaining(code)` | `code: str` | `int`: số lượt còn lại (`>= 0`) | Mã không tồn tại (sau khi `normalize`): `-1`. |

## 2. Chạy tay use của kịch bản

Ban đầu sau `add_code("XANH50", 2)`: `remaining_uses = {"XANH50": 2}`, `used_pairs = set()`.

| Lệnh | Lượt còn lại XANH50 | Các cặp (khách, mã) đã dùng | Thông báo |
|---|---|---|---|
| `use("KH001", "XANH50")` | `1` | `{("KH001", "XANH50")}` | `Áp dụng XANH50 cho KH001 (còn 1 lượt)` |
| `use("kh001", " xanh50")` | `1` | `{("KH001", "XANH50")}` | `KH001 đã dùng mã XANH50` |
| `use("KH002", "XANH50")` | `0` | `{("KH001", "XANH50"), ("KH002", "XANH50")}` | `Áp dụng XANH50 cho KH002 (còn 0 lượt)` |
| `use("KH003", "XANH50")` | `0` | `{("KH001", "XANH50"), ("KH002", "XANH50")}` | `Mã XANH50 đã hết lượt` |
| `use("KH003", "TET2026")` | `0` | `{("KH001", "XANH50"), ("KH002", "XANH50")}` | `Mã không tồn tại: TET2026` |

## 3. Thiết kế dữ liệu, khóa tuple

- Lưu `self.remaining_uses` bằng **`dict`** (`mã_chuẩn_hóa -> số_lượt_còn_lại`) để kiểm tra mã tồn tại, lấy và trừ lượt trong **$O(1)$ trung bình**.
- Lưu `self.used_pairs` bằng **`set`** chứa các cặp `(khách_chuẩn_hóa, mã_chuẩn_hóa)` để kiểm tra và ghi nhận khách đã dùng mã trong **$O(1)$ trung bình**.
- **Vì sao cặp `(khách, mã)` là `tuple`:** phần tử của `set` phải là kiểu **bất biến và băm được (hashable)**. `list` là kiểu thay đổi được (mutable) nên không thể làm phần tử của `set`; `tuple` gồm hai chuỗi bất biến nên băm được và an toàn làm khóa.

## 4. Thứ tự kiểm tra

Thứ tự bắt buộc trong `use`: (1) mã có tồn tại không -> (2) khách đã dùng mã chưa -> (3) mã còn lượt không.

- **Ví dụ khi đổi thứ tự (2) và (3):** với mã `A` có `1` lượt, `KH1` đã dùng `A` (lượt còn `0`). Khi `KH1` tiếp tục gọi `use("KH1", "A")`:
  - Đúng thứ tự (kiểm tra "đã dùng" trước): trả `"KH1 đã dùng mã A"`.
  - Nếu kiểm tra "hết lượt" trước: trả `"Mã A đã hết lượt"` (sai lý do từ chối trên bảng theo dõi).

## 5. Chi phí nếu dùng list

Nếu lưu danh sách khách đã dùng của một mã bằng `list`, kiểm tra `customer in used_list` phải duyệt tuyến tính: ở yêu cầu thứ $i$ (khi đã có khoảng $k$ khách dùng), chi phí là $O(k)$. Với 100.000 yêu cầu và 60.000 lượt thành công, tổng số phép so sánh xấp xỉ:

$$\frac{60\,000 \times 60\,001}{2} + 40\,000 \times 60\,000 \approx 4{,}2 \times 10^9 \text{ phép so sánh}$$

Con số này lớn hơn rất nhiều so với $O(n)$ trung bình của `set`, dễ vượt quá giới hạn 2 giây.

## 6. Bộ dữ liệu thử

| Đầu vào | Kết quả mong đợi | Kết quả chạy thật |
|---|---|---|
| `add_code("XANH50", 2)` rồi `add_code(" xanh50", 9)` | `"Đã thêm mã XANH50 (2 lượt)"`, `"Mã đã tồn tại: XANH50"`, `remaining("XANH50") == 2` | Khớp |
| `add_code("SANBAY", 0)` | `"Số lượt không hợp lệ: 0"`, `remaining("SANBAY") == -1` | Khớp |
| `use("KH001", "XANH50")` rồi `use("kh001 ", "xanh50")` | Áp dụng lần đầu, lần sau `"KH001 đã dùng mã XANH50"`, không trừ lượt | Khớp |
| Mã 1 lượt: `KH001` dùng xong, `KH002` dùng tiếp | `"Mã XANH50 đã hết lượt"`, `remaining("XANH50") == 0` | Khớp |
| `KH1` dùng `"C"` không tồn tại, dùng `"A"` và `"B"` đều có sẵn | `"Mã không tồn tại: C"`, áp dụng thành công cả `"A"` và `"B"` | Khớp |
| 100.000 yêu cầu, 80.000 khách, mã `"TET"` 60.000 lượt | Xong `< 2s`, đúng `60.000` lần áp dụng, `remaining("TET") == 0`, cuối `"KH019999 đã dùng mã TET"` | Khớp (`~0,23s`) |

**Kịch bản riêng** (mã `TET20` có 2 lượt, 3 khách `KH1`, `KH2`, `KH3` xen kẽ `KH1` dùng lại):
- `add_code("TET20", 2)` -> `Đã thêm mã TET20 (2 lượt)`
- `use("KH1", "TET20")` -> `Áp dụng TET20 cho KH1 (còn 1 lượt)`
- `use("kh1 ", "tet20")` -> `KH1 đã dùng mã TET20`
- `use("KH2", "TET20")` -> `Áp dụng TET20 cho KH2 (còn 0 lượt)`
- `use("KH3", "TET20")` -> `Mã TET20 đã hết lượt`

## 7. Độ phức tạp

Gọi $m$ là số mã khuyến mãi, $u$ là số cặp `(khách, mã)` đã áp dụng thành công.

| Hàm | Thời gian | Bộ nhớ phụ |
|---|---|---|
| `add_code` | $O(1)$ trung bình (kiểm tra & chèn vào `dict`) | $O(1)$ cho mỗi mã mới (tổng `dict` là $O(m)$) |
| `use` | $O(1)$ trung bình (tra cứu `dict`, `set`, trừ lượt, thêm `tuple`) | $O(1)$ cho mỗi lần áp dụng mới (tổng `set` là $O(u)$) |
| `remaining` | $O(1)$ trung bình (`dict.get`) | $O(1)$ |
