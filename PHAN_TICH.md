# Phân tích và thiết kế: bảng kê bưu phẩm Viettel Post

## 1. Quy ước dữ liệu

- `make_offices()` trả 3 bưu cục theo thứ tự:
  - Cầu Giấy: `07:10 VP1001`, `08:40 VP1004`, `10:05 VP1007`
  - Hà Đông: `07:10 VP1002`, `09:00 VP1005`
  - Long Biên: `06:55 VP1003`, `08:40 VP1006`, `11:30 VP1008`
- Một bưu cục là tuple `(tên_bưu_cục, list_bưu_phẩm)`.
- Một bưu phẩm là tuple `(giờ_nhận, mã_bưu_phẩm)`.
- Danh sách của từng bưu cục đã xếp tăng theo giờ. Nếu cùng giờ trong cùng bưu cục, thứ tự hiện có được giữ.
- Giờ nhập dạng `"HH:MM"`, từ `06:00` đến `21:00`; chuỗi zero-padded nên so sánh chuỗi đúng thứ tự giờ.
- Mã hợp lệ: `VP` + đúng 4 chữ số; nhập hoa/thường khác nhau đều chuẩn hóa thành chữ hoa.
- Mã không được trùng ở mọi bưu cục.
- Hàm nghiệp vụ không `input()`/`print()`; lỗi được ném bằng `ValueError`.
- Giao diện CLI in `Lỗi: <thông báo>` khi bắt `ValueError`.

## 2. Input / Output từng chức năng và bẫy

### Chức năng 1: Xem các bưu cục

**Input**

- Người dùng chọn menu `"1"`.
- `offices` là danh sách bưu cục hiện tại trong bộ nhớ.

**Output thường**

- In theo số thứ tự:
  `"1. Cầu Giấy: 3 bưu phẩm"`
  `"2. Hà Đông: 2 bưu phẩm"`
  `"3. Long Biên: 3 bưu phẩm"`

**Bẫy / Output đặc biệt**

- Sau khi nhận thêm bưu phẩm, số bưu phẩm của bưu cục đó tăng.
- Không có bưu cục: không có dòng nào để in.
- Chức năng này không thay đổi dữ liệu.

### Chức năng 2: Nhận bưu phẩm

**Input**

- `office_text`: số bưu cục, đếm từ 1.
- `code`: mã bưu phẩm.
- `time_text`: giờ nhận.
- `add_parcel(offices, office_text, code, time_text)` nhận cả ba giá trị.

**Output thường**

- Trả `(mã_đã_chuẩn_hóa, tên_bưu_cục)`.
- Giao diện in:
  `"Đã nhận VP1009 tại bưu cục Hà Đông"`.
- Bưu phẩm mới được thêm vào cuối danh sách bưu cục đã chọn.

**Thứ tự kiểm tra lỗi**

1. Số bưu cục:
   - Không phải số nguyên, `"0"`, `">k"` hoặc rỗng:
     `ValueError("Bưu cục phải từ 1 đến <k>")`.
   - Ví dụ `"9"` khi chỉ có 3 bưu cục, dù mã `"bad"` và giờ `"99:99"`, vẫn báo bưu cục sai.
2. Mã:
   - Không đúng dạng `VP` + 4 chữ số:
     `ValueError("Mã bưu phẩm phải có dạng VP và 4 chữ số")`.
   - Ví dụ `"VT2000"` sai dạng.
3. Mã trùng:
   - Mã đã có ở bất kỳ bưu cục:
     `ValueError("Mã bưu phẩm đã có: <mã_đã_chuẩn_hóa>")`.
   - Ví dụ nhập `"vp1008"` báo `"Mã bưu phẩm đã có: VP1008"`.
4. Giờ:
   - Không đúng `HH:MM`, ngoài `06:00..21:00`:
     `ValueError("Giờ phải có dạng HH:MM từ 06:00 đến 21:00")`.
   - Ví dụ `"21:30"` sai.
5. Giờ không được sớm hơn bưu phẩm cuối:
   - `time < parcels[-1][0]`:
     `ValueError("Giờ nhận không được sớm hơn bưu phẩm cuối của bưu cục (<giờ_cuối>)")`.
   - Ví dụ Long Biên cuối `11:30`, nhập `11:00` báo
     `"Giờ nhận không được sớm hơn bưu phẩm cuối của bưu cục (11:30)"`.

**Bẫy**

- Giờ bằng giờ cuối được phép, vì điều kiện chỉ cấm giờ sớm hơn.
- Bưu cục rỗng: không có giờ cuối để kiểm tra, nên giờ hợp lệ được thêm.
- Mã trùng phải kiểm tra ở mọi bưu cục, không chỉ bưu cục đang nhận.
- Khi một bước lỗi, không thêm bưu phẩm và không thay đổi danh sách.
- Khi thành công, chỉ danh sách bưu cục được chọn thay đổi.

### Chức năng 3: Xem bảng kê chung

**Input**

- Người dùng chọn menu `"3"`.
- `merge_all(offices)` nhận danh sách bưu cục hiện tại.

**Output thường**

- Trả `(rows, comparisons)`:
  - `rows`: list mới gồm tất cả bưu phẩm đã trộn theo giờ.
  - `comparisons`: tổng số phép so sánh thời gian của các lần `merge_two`.
- Giao diện in từng dòng bằng `show_rows()`, rồi:
  `"Tổng <n> bưu phẩm, <c> phép so sánh"`.

**Dữ liệu mẫu**

Kết quả theo giờ:

```text
06:55 VP1003
07:10 VP1001
07:10 VP1002
08:40 VP1004
08:40 VP1006
09:00 VP1005
10:05 VP1007
11:30 VP1008
```

Các bưu phẩm cùng 07:10 lấy Cầu Giấy trước Hà Đông, vì Cầu Giấy đứng trước trong `offices`.
Các bưu phẩm cùng 08:40 lấy Cầu Giấy trước Long Biên.

**Bẫy**

- `offices=[]`: trả `([], 0)`.
- Mọi bưu cục rỗng: trả `([], 0)`.
- Một bưu cục:
  - trả list mới, không phải chính list của bưu cục.
  - `comparisons == 0`, vì không có hai list để so sánh.
- Không sửa dữ liệu bưu cục; `merge_all()` chỉ đọc từng danh sách.
- `merge_two()` trả list mới; `merge_all()` không dùng `sort()`/`sorted()`.

### Chức năng 4: Xem bưu phẩm trong khung giờ

**Input**

- `start_text`: giờ bắt đầu.
- `end_text`: giờ kết thúc.
- `in_window(offices, start_text, end_text)` kiểm tra hai giờ rồi tạo bảng kê chung.

**Output thường**

- Trả list các tuple `(giờ, mã)` có:
  `start <= giờ <= end`.
- Hai đầu khung giờ tính cả hai đầu.
- Giao diện dùng `show_rows()` để in.

**Bẫy**

- Giờ bắt đầu/kết thúc sai định dạng hoặc ngoài phạm vi:
  `ValueError("Giờ phải có dạng HH:MM từ 06:00 đến 21:00")`.
- `start > end`:
  `ValueError("Giờ bắt đầu không được muộn hơn giờ kết thúc")`.
- Không có bưu phẩm trong khoảng:
  in `"Không có bưu phẩm trong khung giờ này"`.
- `07:10` đến `07:10` trả `VP1001`, `VP1002`, theo thứ tự bảng kê chung.
- `12:00` đến `20:00` không có bưu phẩm.
- `in_window()` không sửa `offices`.

### Chức năng 5: Thoát

**Input**

- Người dùng nhập `"5"`.

**Output**

- In `"Tạm biệt!"` rồi kết thúc vòng lặp.

**Bẫy**

- Menu nhập `"0"`, `"6"`, `""`, `"abc"`:
  in `"Lựa chọn không hợp lệ, vui lòng nhập số từ 1 đến 5."` rồi hiện lại menu.
- Lỗi dữ liệu ở chức năng 2/4:
  in `Lỗi: <thông báo>` rồi quay lại menu chính, không dừng chương trình.
- EOF khi không còn input:
  in `"Tạm biệt!"` để tránh chương trình dừng vì `EOFError`.

## 3. Luồng chương trình

### Mã giả: menu chính

```text
offices ← make_offices()
lặp vô hạn:
    show_menu()
    choice ← đọc một dòng, strip()

    nếu choice == "1":
        với number, (office_name, parcels) trong offices:
            print(number + ". " + office_name + ": " + len(parcels) + " bưu phẩm")

    nếu choice == "2":
        office_text ← đọc bưu cục
        code ← đọc mã
        time_text ← đọc giờ
        thử:
            parcel_code, office_name ← add_parcel(...)
            print("Đã nhận " + parcel_code + " tại bưu cục " + office_name)
        bắt ValueError as error:
            print("Lỗi: " + str(error))

    nếu choice == "3":
        rows, comparisons ← merge_all(offices)
        show_rows(rows)
        print("Tổng " + len(rows) + " bưu phẩm, " + comparisons + " phép so sánh")

    nếu choice == "4":
        start_text ← đọc giờ bắt đầu
        end_text ← đọc giờ kết thúc
        thử:
            rows ← in_window(offices, start_text, end_text)
            nếu rows rỗng:
                print("Không có bưu phẩm trong khung giờ này")
            nếu không:
                show_rows(rows)
        bắt ValueError as error:
            print("Lỗi: " + str(error))

    nếu choice == "5":
        print("Tạm biệt!")
        thoát vòng lặp

    nếu choice khác:
        print("Lựa chọn không hợp lệ, vui lòng nhập số từ 1 đến 5.")
```

### Mã giả: `add_parcel`

```text
thử:
    office_number ← int(office_text.strip())
bắt ValueError:
    ném ValueError("Bưu cục phải từ 1 đến " + k)
nếu office_number < 1 hoặc office_number > k:
    ném ValueError("Bưu cục phải từ 1 đến " + k)

normalized_code ← code.strip().upper()
nếu không đúng VP + 4 chữ số:
    ném ValueError("Mã bưu phẩm phải có dạng VP và 4 chữ số")
nếu normalized_code đã có ở bất kỳ bưu cục:
    ném ValueError("Mã bưu phẩm đã có: " + normalized_code)

time ← check_time(time_text)
parcels ← offices[office_number - 1][1]
nếu parcels không rỗng và time < parcels[-1][0]:
    ném ValueError("Giờ nhận không được sớm hơn bưu phẩm cuối của bưu cục (" + parcels[-1][0] + ")")

parcels.append((time, normalized_code))
trả (normalized_code, office_name)
```

### Mã giả: `merge_two`

```text
result ← []
left_index ← 0
right_index ← 0
comparisons ← 0

trong khi left_index < len(left) và right_index < len(right):
    comparisons ← comparisons + 1
    nếu left[left_index][0] <= right[right_index][0]:
        result.append(left[left_index])
        left_index ← left_index + 1
    nếu không:
        result.append(right[right_index])
        right_index ← right_index + 1

result.extend(left[left_index:])
result.extend(right[right_index:])
trả (result, comparisons)
```

### Mã giả: `merge_all`

```text
result ← []
total_comparisons ← 0

với (_, parcels) trong offices:
    result, comparisons ← merge_two(result, parcels)
    total_comparisons ← total_comparisons + comparisons

trả (result, total_comparisons)
```

`merge_all()` bắt đầu từ list rỗng. Bưu cục đầu tiên được trộn vào rỗng, sau đó từng bưu cục tiếp theo được trộn vào kết quả hiện có. Danh sách bưu cục không bị sửa.

### Mã giả: `in_window`

```text
start ← check_time(start_text)
end ← check_time(end_text)
nếu start > end:
    ném ValueError("Giờ bắt đầu không được muộn hơn giờ kết thúc")

rows, _ ← merge_all(offices)
trả [parcel for parcel in rows nếu start <= parcel[0] <= end]
```

## 4. Lưu đồ `merge_all`

```text
                 ┌──────────────────────┐
                 │ result = [], count=0 │
                 └──────────┬───────────┘
                            │
                            ▼
                  ┌─────────────────┐
                  │ còn bưu cục?    │──── Không ──► trả (result, count)
                  └────────┬────────┘
                           │ Có
                           ▼
            ┌──────────────────────────────┐
            │ lấy parcels của bưu cục kế │
            └──────────────┬───────────────┘
                           ▼
          ┌──────────────────────────────────┐
          │ merged, c = merge_two(result, parcels) │
          └──────────────┬───────────────────┘
                         ▼
           ┌─────────────────────────────┐
           │ result = merged             │
           │ count = count + c           │
           └──────────────┬──────────────┘
                          │
                          └────────► quay lại “còn bưu cục?”
```

Trong lưu đồ, `merge_two`:

```text
result=[], i=0, j=0
        │
        ▼
 i<len(left) và j<len(right)? ── Không ──► chép phần còn lại của left/right
        │ Có                                    rồi trả result/comparisons
        ▼
 comparisons++
        │
        ▼
 left[i].time <= right[j].time? ── Có ──► chép left[i], i++
        │ Không
        ▼
 chép right[j], j++
        │
        └────────► quay lại điều kiện while
```

## 5. Chạy tay `merge_all` trên dữ liệu mẫu

### Bước 0: bắt đầu

```text
result = []
total_comparisons = 0
```

### Bưu cục 1: Cầu Giấy

```text
left = []
right = [("07:10","VP1001"), ("08:40","VP1004"), ("10:05","VP1007")]
```

`left` rỗng nên `merge_two` không có phép so sánh nào. Kết quả:

```text
[("07:10","VP1001"), ("08:40","VP1004"), ("10:05","VP1007")]
```

Sau bưu cục 1:

```text
total_comparisons = 0
```

### Bưu cục 2: Hà Đông

`left` là kết quả Cầu Giấy; `right` là Hà Đông:

```text
left: 07:10 VP1001, 08:40 VP1004, 10:05 VP1007
right: 07:10 VP1002, 09:00 VP1005
```

Các phép so sánh:

1. `07:10 <= 07:10` đúng → lấy left `VP1001`.
2. `08:40 <= 07:10` sai → lấy right `VP1002`.
3. `08:40 <= 09:00` đúng → lấy left `VP1004`.
4. `10:05 <= 09:00` sai → lấy right `VP1005`.
5. Left còn `10:05`, right hết; không cần so sánh, chép `VP1007`.

Sau bưu cục 2:

```text
result = [
  07:10 VP1001,
  07:10 VP1002,
  08:40 VP1004,
  09:00 VP1005,
  10:05 VP1007
]
total_comparisons = 0 + 4 = 4
```

### Bưu cục 3: Long Biên

`left` là kết quả 5 phần tử; `right` là:

```text
06:55 VP1003, 08:40 VP1006, 11:30 VP1008
```

Các phép so sánh:

1. `07:10 <= 06:55` sai → lấy right `VP1003`.
2. `07:10 <= 08:40` đúng → lấy left `VP1001`.
3. `07:10 <= 08:40` đúng → lấy left `VP1002`.
4. `08:40 <= 08:40` đúng → lấy left `VP1004`.
5. `09:00 <= 08:40` sai → lấy right `VP1006`.
6. `09:00 <= 11:30` đúng → lấy left `VP1005`.
7. `10:05 <= 11:30` đúng → lấy left `VP1007`.
8. Right còn `11:30`; left hết; không cần so sánh, chép `VP1008`.

Sau bưu cục 3:

```text
result = [
  06:55 VP1003,
  07:10 VP1001,
  07:10 VP1002,
  08:40 VP1004,
  08:40 VP1006,
  09:00 VP1005,
  10:05 VP1007,
  11:30 VP1008
]
total_comparisons = 4 + 7 = 11
```

Kết quả cuối và số phép so sánh sau từng bưu cục:

```text
Sau bưu cục 0: result=[], count=0
Sau bưu cục 1: 3 phần tử, count=0
Sau bưu cục 2: 5 phần tử, count=4
Sau bưu cục 3: 8 phần tử, count=11
```

## 6. Vì sao `<=` và thứ tự trộn bảo đảm cùng giờ

`merge_two` chỉ so sánh giờ:

```python
if left[left_index][0] <= right[right_index][0]:
    take_left()
else:
    take_right()
```

Điều kiện `<=` có nghĩa: khi giờ bằng nhau, lấy phần tử của `left` trước. Không dùng `<`, vì `<` khi bằng giờ sẽ lấy `right`, làm thứ tự cùng giờ bị đảo.

Trong `merge_all`, `result` luôn là kết quả các bưu cục đã trộn trước; bưu cục mới là `right`.

- Bưu cục đứng trước trong `offices` được đưa vào `result` trước.
- Bưu cục mới đứng sau được đưa vào `right`.
- Khi cùng giờ, `<=` lấy `left` trước.
- Vì vậy bưu phẩm của bưu cục đứng trước trong danh sách đi trước.

Ví dụ:

```text
Cầu Giấy 07:10 VP1001
Hà Đông  07:10 VP1002
```

Khi trộn Cầu Giấy vào `result`, Hà Đông là `right`. `07:10 <= 07:10` đúng nên `VP1001` được lấy trước `VP1002`.

Tương tự Cầu Giấy `08:40 VP1004` và Long Biên `08:40 VP1006`: Cầu Giấy đã nằm trong `left/result`, Long Biên là `right`, nên `VP1004` đi trước `VP1006`.

Nếu đổi `<=` thành `<`, cùng giờ sẽ lấy `right`, làm bưu cục sau đi trước. Nếu đổi thứ tự trộn và đưa bưu cục sau vào `left`, quy tắc cùng giờ cũng đổi.

## 7. Chi phí chép khi có k bưu cục, mỗi bưu cục m bưu phẩm

Giả sử có `k` bưu cục, mỗi bưu cục có `m` bưu phẩm.

Trộn lần lượt:

```text
result rỗng + bưu cục 1: chép m phần tử
result m + bưu cục 2: chép 2m phần tử
result 2m + bưu cục 3: chép 3m phần tử
...
result (k-1)m + bưu cục k: chép km phần tử
```

Tổng phần tử được chép:

```text
m + 2m + 3m + ... + km
= m(1 + 2 + ... + k)
= m·k(k+1)/2
≈ k²·m/2
```

Đây là cỡ `O(k²m)`, còn có thể viết `O(kN)` với `N=k·m`.

Lý do:

- `merge_two` tạo list mới.
- Sau mỗi lần trộn, `result.extend(left[left_index:])` và
  `result.extend(right[right_index:])` chép các phần tử còn lại vào list mới.
- Kết quả trước đó có kích thước tăng dần, nên các lần sau phải chép lại rất nhiều phần tử đã có.
- `merge_all` không dùng `sort()`/`sorted()` nhưng trộn lần lượt vẫn tốn O(k²m) phần tử chép.

### Gợi ý cách trộn khác tốn ít hơn

**Trộn cân bằng theo cặp (balanced pairwise merge):**

- Trộn từng cặp bưu cục thành các list cỡ `2m`.
- Trộn từng cặp list vừa tạo thành list cỡ `4m`.
- Tiếp tục như vậy theo tầng cho đến khi còn một list.
- Mỗi phần tử chỉ được chép qua O(log k) tầng, nên tổng chép cỡ `O(km log k)`.

**Hoặc trộn k chiều bằng heap:**

- Chỉ giữ một phần tử đầu của mỗi bưu cục trong heap.
- Mỗi lần lấy phần tử nhỏ nhất/đúng thứ tự, rồi đưa phần tử kế tiếp của chính bưu cục đó vào heap.
- Tổng chép vào bảng kê cỡ `O(km)`, và mỗi phần tử cần O(log k) thao tác heap, nên cỡ `O(km log k)`.

Hai gợi ý trên chỉ mô tả; bài hiện tại yêu cầu trộn lần lượt, nên code vẫn dùng `merge_all` theo đúng yêu cầu.
