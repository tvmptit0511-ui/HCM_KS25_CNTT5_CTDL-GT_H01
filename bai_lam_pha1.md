# BÀI LÀM PHA 1 – HACKATHON 01

- **Mã đề:** 08
- **Họ tên:** Trần Văn Mỹ
- **Lớp:** CNTT5
- **Link repository:**
- **Hệ điều hành (Windows/macOS):** Windows
- **Phiên bản Python (gõ `python --version`):** Python 3.14.0

## 4.1. Phân tích độ phức tạp

| Hàm | Độ phức tạp thời gian (xấu nhất) | Lý do (một câu) |
|---|---|---|
| tim_don_giat |O(n) |Vòng for duyệt tối đa n phần tử , mỗi lần sánh O(1)|
| loc_trung | O(n^2)|VÒng for chạy n lần, mỗi lần 'in' trên list kết quả quét tối đa n phần tử  |
| goi_het | O(n^2)| Vòng lặp gọi pop(0) n lần , mỗi lần dồn cả list O(n)  |

## 4.2. Hàng đơn giặt chờ giặt

> Chấm trực tiếp trên file cleanpro/hang_doi.py. Đánh dấu `[x]` vào các mục đã làm để tự kiểm tra.

- [x] enqueue
- [x] dequeue (gồm trường hợp hàng rỗng và lấy phần tử cuối cùng)
- [x] size

## 4.3. Lịch nhận đồ có nút Hoàn tác

> Chấm trực tiếp trên file cleanpro/lich_nhan.py.

- [x] huy_nhan
- [x] hoan_tac

## 4.4. Nút Làm lại

> Chấm trực tiếp trên file cleanpro/lich_nhan.py.

- [x] hoan_tac đẩy thao tác vào _lam_lai
- [x] lam_lai
- [x] dat_nhan, huy_nhan xoá hết các thao tác chờ làm lại

## 4.5. Đệ quy

> Mục a và phần sửa hàm ở mục b chấm trực tiếp trên file cleanpro/de_quy.py.

### b) Mã làm hàm la_doi_xung lỗi

```text
mã gây lỗi: CPPC

```

### b) Tên lỗi Python báo

```text
Tên lỗi: IndexError
```

### b) Nguyên nhân

(Viết 1-2 câu – xoá dòng này)
