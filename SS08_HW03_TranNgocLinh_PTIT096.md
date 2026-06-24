# BÀI 3: Thực hành Refactor & Nâng cấp Giao dịch (Refinement Process - Robustness & Logging)

### 1. Phân tích các lỗi vi phạm Clean Code của mã nguồn ban đầu
Đoạn mã `LedgerBalanceCalculator` mắc phải những lỗi thiết kế nghiêm trọng:
- **Arrow Anti-pattern (If-else lồng nhau sâu):** Đây là lỗi phổ biến nhất, mã nguồn bị đẩy dạt sang bên phải (cấu trúc hình mũi tên), gây khó khăn cực lớn cho việc đọc hiểu và theo dõi luồng logic. Việc kiểm tra điều kiện lồng nhau khiến code trở nên rối rắm, dễ sót các nhánh điều kiện.
- **Tên biến tối nghĩa:** Các biến `calc`, `list`, `a`, `t` không thể hiện được mục đích hay ngữ cảnh dữ liệu. Đặc biệt là `a` (Account) và `t` (total) làm code thiếu tính "tự giải thích" (Self-documenting).
- **Thiếu kiểm soát luồng:** Hàm không có cơ chế xử lý ngoại lệ (Exception Handling) hay kiểm tra dữ liệu đầu vào. Nếu một đối tượng `Account` có giá trị `null` ở các thuộc tính quan trọng như `branch` hay `status`, chương trình sẽ ngay lập tức bị ném ra `NullPointerException`.
- **Hard-coded Logic:** Trạng thái tài khoản `"ACTIVE"` bị hard-code trực tiếp trong phương thức, nếu sau này ngân hàng thêm các trạng thái mới (như `PENDING`, `CLOSED`), ta phải sửa code rất rủi ro.
- **Không có Logging:** Hệ thống hoàn toàn mù mờ. Khi kết quả tính toán sai (ví dụ: tổng số dư âm hoặc bằng 0 bất thường), không có cách nào truy vết để biết lỗi xảy ra tại đâu trong danh sách tài khoản.

---

### 2. Thiết kế Chuỗi Prompt Cải tiến đầu ra gồm 3 vòng liên tiếp

#### ■ Lượt Prompt 1: Vòng 1 (Robustness & Clean Code - Guard Clauses)
```text
[Vai trò] Hãy đóng vai trò là một Senior Java Developer chuyên nghiệp.
[Bối cảnh] Tôi có class `LedgerBalanceCalculator` đang sử dụng cấu trúc if-else lồng nhau quá sâu, gây khó khăn cho việc bảo trì.
[Nhiệm vụ] Hãy refactor đoạn code trên theo Vòng 1:
1. Loại bỏ toàn bộ cấu trúc if-else lồng nhau bằng kỹ thuật 'Guard Clauses' (Return early) hoặc 'Continue' trong vòng lặp.
2. Đổi tên biến (calc -> calculateBranchBalance, list -> accountList, a -> account, t -> totalBalance) để làm rõ nghĩa.
3. Luôn luôn kiểm tra null cho đầu vào list và các đối tượng account để đảm bảo tính bền vững (Robustness).
Hãy trình bày mã đã refactor gọn gàng nhất có thể.
```

#### ■ Lượt Prompt 2: Vòng 2 (Maintainability & OOP - Stream API)
```text
[Nhiệm vụ] Tiếp tục tối ưu code ở Vòng 1. Hãy nâng cấp theo Vòng 2:
1. Chuyển đổi toàn bộ logic tính toán sang sử dụng Java 17 Stream API để code trở nên tường minh, mô tả "Cái gì" thay vì "Làm thế nào".
2. Giả sử class này hoạt động trong môi trường Spring Boot Service, hãy bổ sung annotation `@Transactional(readOnly = true)` để tối ưu hóa truy vấn cơ sở dữ liệu.
3. Đảm bảo logic nghiệp vụ được giữ nguyên, nhưng cấu trúc phải ngắn gọn, hiện đại.
```

#### ■ Lượt Prompt 3: Vòng 3 (Logging & Context Tuning - Tích hợp Lombok)
```text
[Nhiệm vụ] Đây là vòng cuối cùng để đưa mã nguồn lên chuẩn Production:
1. Tích hợp thư viện Lombok bằng cách sử dụng `@Slf4j` để thay thế mọi System.out.println (nếu có).
2. Ghi log chi tiết tại các mốc: Tổng số tài khoản được duyệt qua (INFO), và Tổng tiền tính toán được sau khi hoàn tất (INFO).
3. Sử dụng Hằng số (Constants) cho trạng thái `"ACTIVE"` và `"BRANCH"` để tránh hardcode trong mã.
4. Trả về kết quả sau cùng trong khối code markdown hoàn chỉnh.
```

---

### 3. Mã nguồn Java hoàn chỉnh sau tối ưu (Kết quả Vòng 3)

```java
import lombok.extern.slf4j.Slf4j;
import org.springframework.stereotype.Service;
import org.springframework.transaction.annotation.Transactional;
import java.util.List;
import java.util.Objects;

@Slf4j
@Service
public class LedgerBalanceCalculator {

    private static final String STATUS_ACTIVE = "ACTIVE";

    /**
     * Tính tổng số dư các tài khoản hoạt động của một chi nhánh
     */
    @Transactional(readOnly = true)
    public double calculateBranchBalance(List<Account> accountList, String targetBranch, boolean activeOnly) {
        if (accountList == null || accountList.isEmpty()) {
            log.warn("Account list là null hoặc rỗng cho chi nhánh: {}", targetBranch);
            return 0.0;
        }

        List<Account> filteredAccounts = accountList.stream()
                .filter(Objects::nonNull)
                .filter(account -> targetBranch.equals(account.getBranch()))
                .filter(account -> !activeOnly || STATUS_ACTIVE.equals(account.getStatus()))
                .filter(account -> account.getBalance() > 0)
                .toList();

        double totalBalance = filteredAccounts.stream()
                .mapToDouble(Account::getBalance)
                .sum();

        log.info("Đã duyệt qua {} tài khoản hợp lệ. Tổng số dư chi nhánh {}: {}", 
                filteredAccounts.size(), targetBranch, totalBalance);

        return totalBalance;
    }
}
```
