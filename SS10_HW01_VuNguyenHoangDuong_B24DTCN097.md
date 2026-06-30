# Bài 1: Phân Tích & Lựa Chọn Chiến Lược Tài Liệu Hóa

## Đáp án lựa chọn

**Chọn: Phương án B – Sử dụng Antigravity (v1.23+) để index toàn bộ project Guai-api và phân tích toàn bộ luồng Checkout.**

---

# Lý do lựa chọn

Phương án B là lựa chọn tối ưu nhất vì tận dụng được đầy đủ khả năng phân tích toàn bộ mã nguồn (repository-level analysis) của Antigravity thay vì chỉ phân tích từng đoạn code riêng lẻ.

### 1. Hiểu được toàn bộ luồng nghiệp vụ

- Logic Checkout không nằm trong một file duy nhất.
- Luồng xử lý trải dài qua nhiều lớp:
  - Controller
  - Service
  - Repository
  - Security Filter
  - JWT Authentication
- Antigravity có khả năng index toàn bộ source code nên AI có thể theo dõi toàn bộ call chain từ API đến Database.

---

### 2. Giữ được đầy đủ Context

Sau khi index project:

- AI biết được mối liên hệ giữa các class.
- Theo dõi được các lời gọi hàm.
- Hiểu dependency injection.
- Hiểu entity và repository liên quan.
- Không cần người dùng copy từng file.

Điều này giúp tránh hiện tượng mất ngữ cảnh (Context Loss).

---

### 3. Sinh tài liệu SRS sát với nghiệp vụ

Prompt:

> Act as a System Analyst...

yêu cầu AI:

- đọc toàn bộ luồng
- tổng hợp nghiệp vụ
- viết theo chuẩn SRS

AI có thể sinh:

- Preconditions
- Main Flow
- Alternate Flow
- Exception Flow

thay vì chỉ giải thích code.

---

### 4. Tiết kiệm thời gian

Chỉ cần:

- Index project một lần
- Đặt prompt

AI sẽ tự:

- tìm Controller
- lần theo Service
- Repository
- Security Filter
- tổng hợp toàn bộ Use Case

Không cần thao tác thủ công nhiều lần.

---

### 5. Phù hợp với dự án lớn

Đối với các project enterprise:

- hàng trăm package
- hàng nghìn file Java

Antigravity vẫn có thể phân tích theo phạm vi toàn dự án.

Đây chính là điểm mạnh được học trong Session 10.

---

# Phân tích nhược điểm của phương án A

## Phương án A

Mở từng file trong VSCode và dùng Github Copilot Chat.

### Ưu điểm

- Dễ sử dụng.
- Có sẵn trong VSCode.
- Phù hợp để giải thích từng đoạn code.

### Nhược điểm

#### 1. Context Loss

Copilot chủ yếu nhìn thấy:

- file hiện tại
- đoạn code được chọn

Nó không biết:

- Service gọi Repository nào.
- JWT Filter hoạt động ra sao.
- API đi qua những lớp nào.

Do đó rất dễ hiểu sai nghiệp vụ tổng thể.

---

#### 2. Không nhìn được toàn bộ Call Flow

Muốn theo dõi:

Controller

↓

Service

↓

Repository

↓

Database

người dùng phải mở từng file.

AI không tự ghép toàn bộ luồng.

---

#### 3. Mất nhiều thời gian

Người dùng phải:

- mở file
- chọn code
- hỏi
- tổng hợp thủ công

Quá trình này lặp đi lặp lại nhiều lần.

---

#### 4. Dễ bỏ sót logic

Nếu quên mở:

- Filter
- Interceptor
- Exception Handler
- Utility

thì tài liệu SRS sẽ không đầy đủ.

---

# Phân tích nhược điểm của phương án C

## Phương án C

Copy thủ công 5 file Java vào ChatGPT/Gemini.

### Ưu điểm

- Không cần cài thêm công cụ.
- Có thể nhận được bản SRS tương đối nhanh.

### Nhược điểm

#### 1. Giới hạn Context Window

ChatGPT/Gemini có giới hạn số lượng token.

Nếu project lớn:

- không thể copy toàn bộ source code.

AI chỉ phân tích được phần được cung cấp.

---

#### 2. Dễ mất quan hệ giữa các file

Việc copy từng file khiến AI:

- không biết dependency thực tế
- không index project
- không biết còn file nào liên quan

Do đó có nguy cơ thiếu nghiệp vụ.

---

#### 3. Không cập nhật theo project

Nếu source code thay đổi:

- phải copy lại toàn bộ.

Không có khả năng đồng bộ trực tiếp với repository.

---

#### 4. Dễ sai khi copy

Người dùng có thể:

- thiếu file
- thiếu method
- thiếu import
- thiếu class

Làm AI hiểu sai logic.

---

# So sánh tổng quan

| Tiêu chí | Phương án A | Phương án B | Phương án C |
|-----------|------------|------------|------------|
| Hiểu toàn bộ project | ❌ | ✅ | ⚠️ |
| Theo dõi Call Flow | ❌ | ✅ | ⚠️ |
| Giữ Context | ❌ | ✅ | ⚠️ |
| Sinh tài liệu SRS đầy đủ | ⚠️ | ✅ | ⚠️ |
| Phù hợp project lớn | ❌ | ✅ | ❌ |
| Tiết kiệm thời gian | ❌ | ✅ | ⚠️ |

---

# Kết luận

**Lựa chọn tối ưu là Phương án B.**

Lý do:

- Antigravity có khả năng index toàn bộ mã nguồn nên AI hiểu đầy đủ mối quan hệ giữa các thành phần của hệ thống.
- Giảm thiểu hiện tượng mất ngữ cảnh (Context Loss).
- Theo dõi được toàn bộ luồng xử lý từ Controller → Service → Repository → Security Filter.
- Sinh tài liệu SRS theo đúng góc nhìn của System Analyst với các mục như Preconditions, Main Flow và Exceptions.
- Phù hợp với các dự án Java lớn có nhiều module và nhiều lớp xử lý nghiệp vụ.