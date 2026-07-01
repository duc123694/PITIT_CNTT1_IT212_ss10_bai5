# Bài 5: Khởi Tạo Workflow SRS Hoàn Chỉnh

## 1. Phân tích & Thiết kế nghiệp vụ

### Mục tiêu
Xây dựng chức năng **AI Product Recommendation** giúp hệ thống tự động gợi ý các sản phẩm liên quan khi người dùng đang xem chi tiết một sản phẩm, dựa trên lịch sử mua hàng và hành vi của người dùng.

### Input
- User ID
- Product ID đang xem
- Purchase History của người dùng
- Product Catalog
- Inventory Status
- Product Category
- Product Tags

### Output
- Danh sách sản phẩm được gợi ý.
- Recommendation Score.
- Lý do gợi ý (cùng danh mục, đã mua sản phẩm tương tự, khách hàng khác cũng mua...).

### Luồng xử lý (ASCII)

```text
                User mở trang Product Detail
                          │
                          ▼
              Lấy ProductID đang xem
                          │
                          ▼
         Kiểm tra người dùng đã đăng nhập?
               ┌──────────┴──────────┐
               │                     │
             Có                    Không
               │                     │
               ▼                     ▼
    Lấy Purchase History      Chỉ dùng Product Category
               │                     │
               └──────────┬──────────┘
                          ▼
       AI Recommendation Engine phân tích
       - Purchase History
       - Category
       - Tags
       - Similar Products
       - Inventory
                          │
                          ▼
      Xếp hạng Recommendation Score
                          │
                          ▼
     Loại bỏ sản phẩm hết hàng hoặc chính sản phẩm đang xem
                          │
                          ▼
          Trả về Top N sản phẩm gợi ý
```

---

# 2. Workflow Prompt

## Prompt 1 – Phân tích nghiệp vụ

```text
Act as a Senior Business Analyst.

Tôi đang xây dựng module AI Product Recommendation cho hệ thống Shop AI.

Yêu cầu ban đầu từ khách hàng:

"Khi người dùng xem một sản phẩm, hệ thống tự động gợi ý các sản phẩm liên quan dựa trên lịch sử mua hàng."

Đừng viết tài liệu ngay.

Hãy phân tích:

- Business Goal
- Stakeholders
- Actors
- Assumptions
- Business Process
- Business Rules
- Edge Cases
- Risks

Nếu còn thiếu thông tin hãy đưa ra Assumption thay vì tự suy diễn.
```

---

## Prompt 2 – Sinh tài liệu SRS

```text
Act as a Senior System Analyst.

Dựa trên phần phân tích trước, hãy xây dựng tài liệu SRS cho module AI Product Recommendation.

Bao gồm:

1. Module Overview

2. Use Case Description
- UC ID
- Use Case Name
- Actors
- Preconditions
- Trigger
- Main Flow
- Alternative Flow
- Exception Flow
- Postconditions

3. Functional Requirements
- FR-ID
- Description
- Priority
- Validation

4. Business Rules

5. Input Specification

6. Output Specification

7. Error Handling

8. Acceptance Criteria

Viết theo chuẩn IEEE 29148.
```

---

## Prompt 3 – Sinh Data Dictionary

```text
Tiếp tục.

Hãy tạo Data Dictionary sơ bộ cho module AI Product Recommendation.

Bao gồm các Entity:

- User
- Product
- PurchaseHistory
- Recommendation
- RecommendationLog

Mỗi bảng cần:

- Field Name
- Data Type
- Description
- Nullable
- Example

Đề xuất Primary Key và Foreign Key nếu phù hợp.
```

---

# 3. Minh chứng chạy thực tế (Text Log)

## User

```text
Act as a Senior Business Analyst.

Tôi đang xây dựng module AI Product Recommendation cho hệ thống Shop AI.

Yêu cầu:

"Khi người dùng xem một sản phẩm, hệ thống tự động gợi ý các sản phẩm liên quan dựa trên lịch sử mua hàng."

Hãy phân tích Business Goal, Actors, Business Rules và Edge Cases.
```

## AI

```text
Business Goal
- Tăng tỷ lệ chuyển đổi (Conversion Rate).
- Tăng giá trị đơn hàng trung bình (Average Order Value).
- Cá nhân hóa trải nghiệm mua sắm.

Actors
- Customer.
- Recommendation Engine.
- Admin.

Business Rules
- Không gợi ý chính sản phẩm đang xem.
- Không gợi ý sản phẩm hết hàng.
- Ưu tiên sản phẩm cùng danh mục.
- Nếu người dùng chưa có lịch sử mua hàng thì hiển thị sản phẩm bán chạy hoặc sản phẩm nổi bật.

Edge Cases
- User chưa đăng nhập.
- Purchase History rỗng.
- Product không tồn tại.
- Product đã ngừng kinh doanh.
- Không đủ số lượng sản phẩm để gợi ý.
```

---

## User

```text
Tiếp tục.

Hãy sinh tài liệu SRS gồm Use Case Description, Functional Requirements và Data Dictionary.
```

## AI

```text
Use Case: UC-REC-001

Tên:
Recommend Related Products

Functional Requirements

FR-001
Hệ thống tự động gợi ý sản phẩm khi người dùng mở trang Product Detail.

FR-002
Phân tích lịch sử mua hàng của người dùng.

FR-003
Tính Recommendation Score cho từng sản phẩm.

FR-004
Loại bỏ sản phẩm hết hàng khỏi danh sách gợi ý.

FR-005
Không gợi ý chính sản phẩm mà người dùng đang xem.

FR-006
Trả về Top N sản phẩm có điểm Recommendation Score cao nhất.

Data Dictionary

User
- user_id
- full_name
- role

Product
- product_id
- product_name
- category_id
- inventory

PurchaseHistory
- purchase_id
- user_id
- product_id
- purchase_date

Recommendation
- recommendation_id
- product_id
- score

RecommendationLog
- log_id
- user_id
- recommended_product_id
- created_at
```

## Kết luận

Workflow trên thực hiện đầy đủ quy trình:

1. Phân tích yêu cầu thô từ khách hàng.
2. Xác định nghiệp vụ và các Edge Cases.
3. Sinh tài liệu SRS (Use Case + Functional Requirements).
4. Sinh Data Dictionary sơ bộ.
5. Có minh chứng Text Log để chứng minh quá trình tương tác với Antigravity/LLM.