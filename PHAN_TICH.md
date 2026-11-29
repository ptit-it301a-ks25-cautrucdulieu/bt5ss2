# Phân tích lỗi: kiểm tra tồn kho trước flash sale trên Shopee

Sinh viên thực hiện: **Đỗ Hoàng Sơn**  
Mã sinh viên: **PTIT-HCM-066**  
Môn học: **[IT301A-KS25] Cấu trúc dữ liệu & giải thuật**  

---

## 1. Vì sao gian hàng đủ hàng bị báo SP01; dòng gây IndexError

- **Nguyên nhân gian hàng đủ hàng bị báo SP01:**  
  Trong hàm `first_out_of_stock`, dòng lệnh đầu tiên khởi tạo kết quả:
  ```python
  result = products[0]["code"]
  ```
  Biến `result` được gán mặc định ngay mã của sản phẩm đầu tiên (`SP01`) thay vì gán giá trị mang ý nghĩa "chưa tìm thấy" (như `None`). Khi gian hàng có đủ hàng, tất cả sản phẩm đều có tồn kho > 0 nên điều kiện trong vòng lặp không bao giờ thỏa mãn. Sau khi kết thúc vòng lặp, `result` vẫn giữ nguyên giá trị khởi tạo ban đầu là `"SP01"`, dẫn đến báo cáo sai lệch rằng sản phẩm `SP01` hết hàng dù thực tế kho vẫn còn 12 đơn vị.

- **Dòng gây IndexError với gian hàng rỗng:**  
  Chính dòng lệnh `result = products[0]["code"]` là nguyên nhân gây lỗi khi gian hàng chưa có sản phẩm nào (`products = []`). Khi danh sách rỗng, độ dài danh sách bằng 0, thao tác truy cập chỉ mục phần tử đầu tiên `products[0]` sẽ gây ra ngoại lệ:
  ```plaintext
  IndexError: list index out of range
  ```
  Lỗi này làm sập toàn bộ quy trình kiểm tra tự động trước giờ mở bán flash sale.

---

## 2. Bảng chạy tay trên gian hàng 6 sản phẩm

Danh sách đầu vào:
- SP01 (stock: 12)
- SP02 (stock: 0)
- SP03 (stock: 5)
- SP04 (stock: -2)
- SP05 (stock: 30)
- SP06 (stock: 0)

Khởi tạo ban đầu trong mã cũ: `result = products[0]["code"] = "SP01"`, `checked = 0`.

| Lượt | checked | p["code"] | p["stock"] | result | Ghi chú |
|:---:|:---:|:---:|:---:|:---:|---|
| 1 | 1 | SP01 | 12 | SP01 | 12 == 0 là False, result giữ nguyên |
| 2 | 2 | SP02 | 0 | SP02 | 0 == 0 là True, result cập nhật thành SP02 |
| 3 | 3 | SP03 | 5 | SP02 | 5 == 0 là False, result giữ nguyên |
| 4 | 4 | SP04 | -2 | SP02 | -2 == 0 là False (bỏ sót lỗi bán vượt), result giữ nguyên |
| 5 | 5 | SP05 | 30 | SP02 | 30 == 0 là False, result giữ nguyên |
| 6 | 6 | SP06 | 0 | SP06 | 0 == 0 là True, result bị ghi đè thành SP06 |

- **Vì sao kết quả cuối là SP06:**  
  Do mã nguồn cũ không có cơ chế dừng sớm (`break` hoặc `return`), vòng lặp tiếp tục chạy đến tận phần tử cuối cùng của danh sách. Khi gặp sản phẩm `SP06` ở cuối trang (cũng có `stock == 0`), lệnh `result = p["code"]` được thực thi một lần nữa, ghi đè lên kết quả của `SP02`, khiến hệ thống báo sai sản phẩm hết hàng đầu tiên.

---

## 3. Điều kiện hết hàng đúng

- **Trường hợp bị bỏ sót:**  
  Điều kiện `p["stock"] == 0` chỉ bắt được các sản phẩm có số lượng tồn kho đúng bằng 0. Nó hoàn toàn bỏ sót trường hợp tồn kho mang giá trị âm (`p["stock"] < 0`). Trong nghiệp vụ thương mại điện tử, số lượng tồn kho âm phát sinh khi tốc độ đặt hàng nhanh hơn tốc độ đồng bộ kho (bán vượt tồn kho / overselling), đây là sự cố nghiêm trọng cần phải phát hiện và cảnh báo khẩn cấp nhất.
- **Điều kiện đúng theo nghiệp vụ:**
  ```python
  if p["stock"] <= 0:
  ```

---

## 4. Cách dừng ngay và giá trị trả về khi không gặp

- **Cách dừng ngay khi gặp sản phẩm hết hàng đầu tiên:**  
  Ngay khi điều kiện `p["stock"] <= 0` được thỏa mãn, hàm lập tức trả về kết quả bằng lệnh `return`:
  ```python
  if p["stock"] <= 0:
      return p["code"], checked
  ```
  Việc `return` ngay giúp hàm thoát khỏi vòng lặp và kết thúc tức thì, không kiểm tra thêm bất kỳ sản phẩm nào phía sau.

- **Giá trị trả về khi chạy hết mà không gặp sản phẩm hết hàng:**  
  Nếu vòng lặp duyệt hết toàn bộ danh sách mà không có sản phẩm nào thỏa mãn điều kiện `stock <= 0`, hàm sẽ trả về giá trị biểu thị "không tìm thấy":
  ```python
  return None, checked
  ```

---

## 5. Trường hợp tốt nhất và xấu nhất

| Trường hợp | Khi nào xảy ra | Số sản phẩm đã xét | Độ phức tạp (Big-O) |
|---|---|:---:|:---:|
| **Tốt nhất (Best Case)** | Sản phẩm đầu tiên của gian hàng (`index 0`) bị hết hàng (`stock <= 0`) | $1$ | $O(1)$ |
| **Xấu nhất (Worst Case)** | Sản phẩm hết hàng nằm ở vị trí cuối cùng của trang, hoặc gian hàng đủ hàng (không có sản phẩm hết hàng) | $n$ | $O(n)$ |

- **Trường hợp dùng khi nói độ phức tạp, và lý do:**  
  Khi nói về độ phức tạp của thuật toán trong phân tích kỹ thuật phần mềm, ta luôn sử dụng **trường hợp xấu nhất (Worst-case Analysis)**, ký hiệu bằng $O(n)$.  
  *Lý do:* Trường hợp xấu nhất cung cấp một cận trên (guarantee upper bound) về tài nguyên thời gian thực thi của chương trình. Điều này đảm bảo rằng trong bất kỳ kịch bản bất lợi nào, thuật toán cũng không vượt quá giới hạn tài nguyên cho phép, giúp hệ thống tính toán được ngưỡng thời gian tối đa để đáp ứng yêu cầu khắt khe (hoàn thành quét hàng nghìn shop trước 5 phút mở bán flash sale).

---

## 6. Tổng số sản phẩm phải xét trong đợt kiểm tra 3.000 gian hàng

Giả thiết: Có $3.000$ gian hàng tham gia, mỗi gian hàng có $1.000$ sản phẩm ($n = 1.000$). Đa số gian hàng có sản phẩm hết hàng nằm ngay ở đầu trang.

- **Mã nguồn hiện tại (chưa sửa):**  
  Do không dừng sớm khi gặp lỗi, hàm luôn duyệt qua toàn bộ $1.000$ sản phẩm của mỗi gian hàng.  
  $$\text{Tổng số sản phẩm xét} = 3.000 \times 1.000 = 3.000.000 \text{ sản phẩm}$$
- **Mã nguồn đã sửa (dừng ngay):**  
  Vì hầu hết gian hàng có sản phẩm hết hàng ở ngay đầu trang (trường hợp tốt nhất), hàm dừng ngay sau khi xét $1$ sản phẩm đầu tiên.  
  $$\text{Tổng số sản phẩm xét} \approx 3.000 \times 1 = 3.000 \text{ sản phẩm}$$

=> **Nhận xét hiệu năng:**  
Mã sau khi sửa giảm tải khoảng **$1.000$ lần** số thao tác xử lý (từ $3.000.000$ xuống chỉ còn $3.000$ sản phẩm). Thời gian kiểm tra tổng thể giảm từ vài phút xuống chỉ còn vài chục mili-giây, đảm bảo hệ thống phản hồi tức thì và không làm lỡ giờ mở flash sale.
