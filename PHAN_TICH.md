# Phân tích lỗi: gom chuyến theo quận

## 1. Chạy tay kịch bản (mã hiện tại)

Trên mã hiện tại với `districts = ["Ba Đình", "Cầu Giấy", "Hai Bà Trưng"]`:

| Chuyến | groups sau chuyến |
|---|---|
| Khởi tạo `dict.fromkeys(districts, [])` | `{'Ba Đình': [], 'Cầu Giấy': [], 'Hai Bà Trưng': []}` (3 khóa trỏ cùng 1 list) |
| `("CX101", "Ba Đình")` | Cả 3 khóa cùng là `['CX101']` |
| `("CX102", "Cầu Giấy")` | Cả 3 khóa cùng là `['CX101', 'CX102']` |
| `("CX103", "Ba Đình")` | Cả 3 khóa cùng là `['CX101', 'CX102', 'CX103']` |
| `("CX104", "Long Biên")` | 3 khóa vẫn là `['CX101', 'CX102', 'CX103']`; `'Khác': ['CX104']` |
| `("CX105", "Cầu Giấy")` | Cả 3 khóa cùng là `['CX101', 'CX102', 'CX103', 'CX105']`; `'Khác': ['CX104']` |
| `("CX106", "Ba Đình")` | Cả 3 khóa cùng là `['CX101', 'CX102', 'CX103', 'CX105', 'CX106']`; `'Khác': ['CX104']` |
| `("CX107", "Gia Lâm")` | 3 khóa vẫn như trên; `'Khác': ['CX107']` (ghi đè mất `'CX104'`) |

- **Số đối tượng `list` khác nhau trong `groups` sau 7 chuyến:** chỉ có **2** đối tượng `list` (`len({id(v) for v in groups.values()}) == 2`), vì `id(groups["Ba Đình"]) == id(groups["Cầu Giấy"]) == id(groups["Hai Bà Trưng"])` (dùng chung 1 list) và 1 list riêng cho `"Khác"`.

## 2. Vì sao các quận dùng chung list

- `dict.fromkeys(districts, [])` chỉ tạo **một** đối tượng `[]` duy nhất rồi gán cùng tham chiếu đó làm giá trị cho mọi khóa trong `districts`. Do đó khi `append` vào list của `"Ba Đình"`, list của `"Cầu Giấy"` và `"Hai Bà Trưng"` cũng thay đổi theo.
- Sửa phần khởi tạo bằng dict comprehension để mỗi khóa có một list rỗng độc lập:

```python
groups = {district: [] for district in districts}
```

## 3. Lỗi của khóa "Khác"

- Dòng `groups["Khác"] = [code]` (dòng 13) tạo list mới `[code]` và **gán đè** lên `groups["Khác"]` mỗi khi gặp chuyến ở quận ngoài danh sách, nên chỉ giữ lại chuyến cuối cùng (`CX107`).
- Sửa bằng `groups.setdefault("Khác", []).append(code)` (hoặc `if "Khác" not in groups: groups["Khác"] = []; groups["Khác"].append(code)`).
- **Hai cách có cùng độ phức tạp không?** **Có**, cả hai đều tốn **`O(1)`** trung bình cho mỗi chuyến (tra cứu băm trong `dict` và `append` vào cuối list).

## 4. max(groups, key=len) so sánh gì

- Khi duyệt `max(groups, key=len)`, Python truyền từng **khóa** (chuỗi tên quận) vào hàm `len`, tức là so sánh **độ dài tên quận** chứ không phải số chuyến: `"Ba Đình"` (`7`), `"Cầu Giấy"` (`8`), `"Hai Bà Trưng"` (`12`), `"Khác"` (`4`). Vì `"Hai Bà Trưng"` dài nhất (`12` ký tự) nên bị chọn nhầm là "đông nhất".
- Viết lại `busiest` bằng một vòng lặp so sánh `len(codes)` với dấu `>` để khi bằng nhau luôn giữ quận đứng trước:

```python
def busiest(groups):
    if not groups:
        return None
    best_district = None
    best_count = -1
    for district, codes in groups.items():
        if len(codes) > best_count:
            best_count = len(codes)
            best_district = district
    return best_district
```

## 5. Quy tắc khi bằng nhau

- Nếu đổi `>` thành `>=` trong `busiest`, khi hai quận có số chuyến bằng nhau và lớn nhất, quận đứng **sau** sẽ ghi đè `best_district` và được chọn thay vì quận đứng trước.
- Đặc tả cần quy tắc rõ ràng cho trường hợp bằng nhau để kết quả nhất quán giữa mọi cài đặt và khớp với quy ước ưu tiên cột đứng trước của bảng điều phối.

## 6. Độ phức tạp

Với `n` chuyến (`len(trips)`) và `k` quận theo dõi (`len(districts)`):
- Khởi tạo `{district: [] for district in districts}` tốn **`O(k)`**.
- Duyệt qua `n` chuyến: mỗi lần kiểm tra `district in groups` trên `dict` tốn **`O(1)`** trung bình và `append` tốn **`O(1)`** khấu hao -> cả vòng lặp tốn **`O(n)`**.
- Tổng độ phức tạp của `group_by_district` sau khi sửa là **`O(n + k)`**.
- **Vì sao không kiểm tra `district in districts`?** `districts` là `list` có `k` phần tử, nên `district in districts` phải duyệt tuyến tính tốn `O(k)` ở mỗi chuyến, làm cả hàm tăng thành **`O(n * k)`** thay vì `O(n + k)`.

## 7. Thứ tự khóa

- Từ Python 3.7 trở lên, `dict` luôn giữ nguyên **thứ tự chèn khóa**.
- Trong `group_by_district`, các quận của `districts` được chèn vào `groups` trước theo đúng thứ tự đầu vào; khóa `"Khác"` chỉ được tạo thêm sau đó khi gặp chuyến ngoài danh sách đầu tiên, nên `"Khác"` **tự nhiên luôn nằm ở cuối** mà không cần sắp xếp.

## 8. Bộ dữ liệu thử

| Dữ liệu | Kết quả mong đợi | Sau khi sửa |
|---|---|---|
| Không có chuyến: `trips=[]`, `districts=["Ba Đình", "Cầu Giấy"]` | `{'Ba Đình': [], 'Cầu Giấy': []}`, `busiest` -> `'Ba Đình'` | `{'Ba Đình': [], 'Cầu Giấy': []}`, `'Ba Đình'` |
| Mọi chuyến ngoài danh sách: `[("CX1","Long Biên"),("CX2","Gia Lâm")]`, `["Ba Đình"]` | `{'Ba Đình': [], 'Khác': ['CX1', 'CX2']}` | `{'Ba Đình': [], 'Khác': ['CX1', 'CX2']}` |
| Danh sách quận rỗng: `[("CX1","Ba Đình")]`, `[]` | `{'Khác': ['CX1']}` | `{'Khác': ['CX1']}` |
| Hai quận bằng số chuyến: `{"Tây Hồ": ["A","B"], "Hoàn Kiếm": ["C","D"]}` | `busiest` -> `'Tây Hồ'` (đứng trước) | `'Tây Hồ'` |
| Quận tên dài nhất nhưng ít chuyến nhất: `{"Hai Bà Trưng": ["A"], "Đống Đa": ["B","C"]}` | `busiest` -> `'Đống Đa'` | `'Đống Đa'` |
