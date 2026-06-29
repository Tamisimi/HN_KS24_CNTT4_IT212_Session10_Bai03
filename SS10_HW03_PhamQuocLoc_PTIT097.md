# BÀI 3: ĐỌC HIỂU CODE & CẬP NHẬT ĐẶC TẢ HỆ THỐNG

## 1. Prompt thiết kế

```text
Hãy đóng vai trò là một System Analyst có kinh nghiệm phân tích hệ thống và xây dựng tài liệu SRS.

Bối cảnh:
Dự án Guai-api đã được index trong Antigravity. Hãy đọc và phân tích class CartService, đặc biệt là phương thức addToCart() dưới đây.

Nhiệm vụ của bạn gồm hai phần:

1. Phân tích mã nguồn và chỉ ra các lỗ hổng logic hoặc các trường hợp nghiệp vụ chưa được xử lý, bao gồm nhưng không giới hạn:
- quantity nhỏ hơn hoặc bằng 0.
- quantity vượt quá số lượng tồn kho của sản phẩm.
- Sản phẩm hết hàng.
- Tổng số lượng trong giỏ sau khi cộng thêm vượt quá tồn kho.
- Các rủi ro khác nếu có.

2. Sau khi phân tích, hãy xây dựng danh sách Business Rules theo chuẩn tài liệu SRS để nhóm phát triển sử dụng khi vá lỗi.

Yêu cầu Business Rules phải bao gồm:
- Rule ID.
- Tên quy tắc.
- Mô tả nghiệp vụ.
- Điều kiện áp dụng.
- Kết quả mong muốn khi điều kiện thỏa mãn.
- Trường hợp ngoại lệ nếu có.

Trình bày bằng tiếng Việt, ngắn gọn, rõ ràng và phù hợp để đưa trực tiếp vào tài liệu SRS.
```

---

# 2. Business Rules do AI đề xuất

```text
BUSINESS RULES

BR-01: Kiểm tra sự tồn tại của sản phẩm
------------------------------------------------
Điều kiện:
- ProductId phải tồn tại trong hệ thống.

Kết quả:
- Nếu không tồn tại thì trả về lỗi "Product not found".
- Không tạo CartItem.

------------------------------------------------

BR-02: Số lượng thêm vào phải hợp lệ
------------------------------------------------
Điều kiện:
- quantity phải lớn hơn 0.

Kết quả:
- Nếu quantity <= 0 thì từ chối thêm vào giỏ hàng.
- Trả về thông báo "Quantity must be greater than zero."

------------------------------------------------

BR-03: Không được vượt quá số lượng tồn kho
------------------------------------------------
Điều kiện:
- quantity yêu cầu phải nhỏ hơn hoặc bằng số lượng tồn kho hiện tại.

Kết quả:
- Nếu vượt quá tồn kho thì từ chối thêm sản phẩm.
- Trả về thông báo "Insufficient stock."

------------------------------------------------

BR-04: Kiểm tra tổng số lượng trong giỏ hàng
------------------------------------------------
Điều kiện:
- Nếu sản phẩm đã tồn tại trong giỏ thì:
  Tổng số lượng = số lượng hiện tại + quantity mới.

Kết quả:
- Nếu tổng số lượng vượt quá tồn kho thì không cập nhật giỏ hàng.
- Trả về thông báo phù hợp cho người dùng.

------------------------------------------------

BR-05: Không cho phép thêm sản phẩm hết hàng
------------------------------------------------
Điều kiện:
- Stock của sản phẩm bằng 0.

Kết quả:
- Không cho phép thêm vào giỏ hàng.
- Hiển thị thông báo "Product is out of stock."

------------------------------------------------

BR-06: Lưu giỏ hàng khi dữ liệu hợp lệ
------------------------------------------------
Điều kiện:
- Tất cả điều kiện kiểm tra đều hợp lệ.

Kết quả:
- Nếu sản phẩm đã tồn tại trong giỏ thì cập nhật số lượng.
- Nếu chưa tồn tại thì tạo CartItem mới.
- Lưu dữ liệu xuống cơ sở dữ liệu.

------------------------------------------------

BR-07: Đảm bảo tính nhất quán dữ liệu
------------------------------------------------
Điều kiện:
- Quá trình cập nhật giỏ hàng xảy ra thành công.

Kết quả:
- Chỉ lưu dữ liệu khi tất cả điều kiện nghiệp vụ đều hợp lệ.
- Không cập nhật dữ liệu nếu phát sinh lỗi kiểm tra.
```

---

# 3. Nhận xét

Qua phân tích đoạn mã `CartService`, có thể thấy phương thức `addToCart()` mới chỉ kiểm tra sản phẩm có tồn tại hay không mà chưa xử lý nhiều điều kiện nghiệp vụ quan trọng.

Các lỗ hổng chính gồm:

* Chưa kiểm tra `quantity` có lớn hơn 0 hay không.
* Chưa kiểm tra số lượng tồn kho của sản phẩm.
* Chưa kiểm tra trường hợp sản phẩm đã hết hàng.
* Chưa kiểm tra tổng số lượng trong giỏ sau khi cộng thêm có vượt quá tồn kho hay không.

Việc bổ sung các Business Rules trên sẽ giúp tài liệu SRS đầy đủ hơn, đồng thời tạo căn cứ để nhóm phát triển sửa mã nguồn và hạn chế các lỗi nghiệp vụ khi hệ thống vận hành thực tế.
