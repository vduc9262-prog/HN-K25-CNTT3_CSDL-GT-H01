# BÀI LÀM PHA 1 – HACKATHON 01

- **Mã đề:** 09
- **Họ tên: Vũ Hàn Thiên Đức
- **Lớp: CNTT3**
- **Link repository:https://github.com/vduc9262-prog/HN-K25-CNTT3_CSDL-GT-H01.git
- **Hệ điều hành (Windows/macOS): Window**
- **Phiên bản Python (gõ `python --version`): 3.15.2**

## 4.1. Phân tích độ phức tạp

| Hàm           | Độ phức tạp thời gian (xấu nhất) | Lý do (một câu)                                                                |
| -------------- | --------------------------------------- | --------------------------------------------------------------------------------- |
| tim_khach_tiem | O(n)                                    | duyệt tất cả mã của khách tiêm để tìm không thì trả về None         |
| loc_trung      | O(n)                                    |                                                                                   |
| goi_het        | O(n)                                    | Gọi hết tất cả từng lượt khách ở đầu danh sách chờ vào phòng tiêm |

## 4.2. Hàng khách tiêm chờ tiêm

> Chấm trực tiếp trên file vaxpoint/hang_doi.py. Đánh dấu `[x]` vào các mục đã làm để tự kiểm tra.

- [X] enqueue
- [X] dequeue (gồm trường hợp hàng rỗng và lấy phần tử cuối cùng)
- [X] size

## 4.3. Lịch tiêm có nút Hoàn tác

> Chấm trực tiếp trên file vaxpoint/lich_tiem.py.

- [X] huy_tiem
- [X] hoan_tac

## 4.4. Nút Làm lại

> Chấm trực tiếp trên file vaxpoint/lich_tiem.py.

- [X] hoan_tac đẩy thao tác vào _lam_lai
- [X] lam_lai
- [X] dat_tiem, huy_tiem xoá hết các thao tác chờ làm lại

## 4.5. Đệ quy

> Mục a và phần sửa hàm ở mục b chấm trực tiếp trên file vaxpoint/de_quy.py.

### b) Mã làm hàm la_doi_xung lỗi

```text
chuỗi rỗng
```

### b) Tên lỗi Python báo

```text
IndexError: string index out of range
```

### b) Nguyên nhân

Với chuỗi rỗng, điều kiện `len(ma) == 1` không đúng nên chương trình tiếp tục truy cập `ma[0]` và `ma[-1]`. Vì chuỗi rỗng không có ký tự nào nên Python phát sinh `IndexError`. Sửa trường hợp cơ sở thành `len(ma) <= 1` để chuỗi rỗng và chuỗi một ký tự đều trả về True.
