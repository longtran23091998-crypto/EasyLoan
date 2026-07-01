# TEST REPORT
## Dự án: EasyLoan - Credit Eligibility System

### Mục tiêu kiểm thử
Kiểm tra hàm `verifyLoanEligibility(user)` sau khi được Refactor bằng Guard Clauses nhằm đảm bảo:

- Chỉ khách hàng đủ điều kiện mới được vay.
- Chặn đúng từng trường hợp vi phạm.
- Không còn lỗi do if-else lồng nhau.
- Hàm dừng ngay khi phát hiện điều kiện không hợp lệ.

---

# Mock Data (AI Generated)

### TC01 - Khách hàng đủ điều kiện

```javascript
const user1 = {
    isActive: true,
    age: 25,
    income: 15000000,
    creditScore: 650,
    hasBadDebt: false
};
```

Expected:

```
Thành công: Đủ điều kiện vay vốn
```

Actual:

```
Thành công: Đủ điều kiện vay vốn
```

Status: ✅ PASS

---

### TC02 - Tài khoản bị khóa

```javascript
const user2 = {
    isActive: false,
    age: 25,
    income: 15000000,
    creditScore: 650,
    hasBadDebt: false
};
```

Expected:

```
Từ chối: Tài khoản đang bị khóa
```

Actual:

```
Từ chối: Tài khoản đang bị khóa
```

Status: ✅ PASS

---

### TC03 - Chưa đủ tuổi

```javascript
const user3 = {
    isActive: true,
    age: 17,
    income: 15000000,
    creditScore: 650,
    hasBadDebt: false
};
```

Expected:

```
Từ chối: Khách hàng chưa đủ tuổi
```

Actual:

```
Từ chối: Khách hàng chưa đủ tuổi
```

Status: ✅ PASS

---

### TC04 - Thu nhập không đủ

```javascript
const user4 = {
    isActive: true,
    age: 25,
    income: 5000000,
    creditScore: 650,
    hasBadDebt: false
};
```

Expected:

```
Từ chối: Thu nhập không đủ điều kiện
```

Actual:

```
Từ chối: Thu nhập không đủ điều kiện
```

Status: ✅ PASS

---

### TC05 - Điểm tín dụng thấp

```javascript
const user5 = {
    isActive: true,
    age: 25,
    income: 15000000,
    creditScore: 550,
    hasBadDebt: false
};
```

Expected:

```
Từ chối: Điểm tín dụng quá thấp
```

Actual:

```
Từ chối: Điểm tín dụng quá thấp
```

Status: ✅ PASS

---

### TC06 - Có nợ xấu

```javascript
const user6 = {
    isActive: true,
    age: 25,
    income: 15000000,
    creditScore: 650,
    hasBadDebt: true
};
```

Expected:

```
Từ chối: Khách hàng đang có nợ xấu
```

Actual:

```
Từ chối: Khách hàng đang có nợ xấu
```

Status: ✅ PASS

---

# Tổng hợp kết quả

| Test Case | Mục đích | Kết quả | Trạng thái |
|-----------|----------|----------|------------|
| TC01 | Đủ điều kiện vay | Thành công | ✅ PASS |
| TC02 | Chặn tài khoản bị khóa | Thành công | ✅ PASS |
| TC03 | Chặn khách hàng dưới 18 tuổi | Thành công | ✅ PASS |
| TC04 | Chặn thu nhập dưới 10 triệu | Thành công | ✅ PASS |
| TC05 | Chặn điểm tín dụng ≤ 600 | Thành công | ✅ PASS |
| TC06 | Chặn khách hàng có nợ xấu | Thành công | ✅ PASS |

---

# Kết luận

- Tổng số Test Case: **6**
- PASS: **6**
- FAIL: **0**

Sau khi Refactor theo nguyên tắc **Guard Clauses**:

- Không còn sử dụng biến trung gian `result`.
- Không còn cấu trúc `if-else` lồng nhiều tầng (Arrow Anti-Pattern).
- Mỗi điều kiện không hợp lệ sẽ **return ngay lập tức**, giúp giảm độ phức tạp của mã nguồn.
- Tất cả các trường hợp chặn khoản vay (tài khoản bị khóa, chưa đủ tuổi, thu nhập thấp, điểm tín dụng thấp và có nợ xấu) đều được xử lý chính xác.
- Hệ thống chỉ phê duyệt khoản vay khi khách hàng đáp ứng đầy đủ tất cả điều kiện theo yêu cầu nghiệp vụ.