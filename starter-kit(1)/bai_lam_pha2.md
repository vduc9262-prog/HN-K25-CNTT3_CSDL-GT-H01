# BÀI LÀM PHA 2 – HACKATHON 01

- **Mã đề:** 09
- **Họ tên: Vũ Hàn Thiên Đức**
- **Lớp: CNTT3**
- **Link repository:[github.com/vduc9262-prog/HN-K25-CNTT3_CSDL-GT-H01.git](https://github.com/vduc9262-prog/HN-K25-CNTT3_CSDL-GT-H01.git)**
- **Công cụ AI đã dùng (ChatGPT/Claude/Gemini): ChatGPT**
- **Link trò chuyện (Share), mỗi cuộc trò chuyện một dòng:[chatgpt.com/s/t_6b29e50254f0819189e14d9abae9ad33](https://chatgpt.com/s/t_6b29e50254f0819189e14d9abae9ad33)**

## 4.6. Khách tiêm rời hàng chờ

> Chấm trực tiếp trên file vaxpoint/hang_doi.py (phương thức roi_hang).

- [X] roi_hang

## 4.7. Kiểm thử roi_hang với pytest

> Hai hàm test chấm trực tiếp trên file vaxpoint/test_roi_hang.py.

### Kết quả chạy python -m pytest -q test_roi_hang.py

```text
2 passed
```

## 4.8. Kiểm chứng và phân tích

### a) Kết quả chạy python kiem_chung.py

```text

TH1. Hàng rỗng, gọi roi_hang("VX-111")
   roi_hang trả False; to_list() = []; size() = 0; head is None: True; tail is None: True

TH2. Hàng chỉ có VX-111, khách tiêm đó rời hàng
   roi_hang trả True; to_list() = []; size() = 0; head is None: True; tail is None: True

TH3. Hàng VX-111, VX-222, VX-333; khách tiêm cuối rời hàng, sau đó thêm VX-444
   roi_hang trả True; to_list() = ['VX-111', 'VX-222']; size() = 2; head is None: False; tail is None: False
   Sau khi thêm VX-444: to_list() = ['VX-111', 'VX-222', 'VX-444']; size() = 3; head is None: False; tail is None: False

TH4. Hàng VX-111, VX-222; gọi roi_hang("VX-999") (không có trong hàng)
   roi_hang trả False; to_list() = ['VX-111', 'VX-222']; size() = 2; head is None: False; tail is None: False
```

| Trường hợp                                                          | Đúng/Sai so với Mục 4.6 | Nếu Sai: chỗ sai |
| ---------------------------------------------------------------------- | --------------------------- | ------------------ |
| TH1. Hàng rỗng                                                       | đúng                      |                    |
| TH2. Hàng chỉ có 1 khách tiêm, khách tiêm đó rời hàng       | đúng                      |                    |
| TH3. Khách tiêm cuối rời hàng, sau đó thêm 1 khách tiêm mới | đúng                      |                    |
| TH4. Mã tiêm chủng không có trong hàng                           | đúng                     |                    |

### b) Độ phức tạp của roi_hang

| Bước                                                              | Độ phức tạp (xấu nhất) | Lý do (một câu)                                                        |
| ------------------------------------------------------------------- | ---------------------------- | ------------------------------------------------------------------------- |
| Tìm node có giá trị value                                       | O(n)                         | Phải duyệt tối đa n node để tìm hoặc kết luận không tồn tại. |
| Gỡ node khỏi hàng (đã biết node đó và node đứng trước) | O(n)                         | Chỉ cần thay đổi một số liên kết next và cập nhật head/tail.   |

Đổi sang danh sách liên kết đôi, độ phức tạp của cả roi_hang có giảm không? Vì sao?

Không. Độ phức tạp của cả roi_hang vẫn là O(n) vì vẫn phải duyệt danh sách để tìm node có giá trị value. Danh sách liên kết đôi chỉ giúp thao tác gỡ node thuận tiện hơn khi đã biết node cần xóa, chứ không làm giảm thời gian tìm kiếm.
