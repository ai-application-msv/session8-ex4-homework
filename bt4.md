Phác thảo kịch bản kiểm thử biên
Đối với TransactionParser
JSON rỗng → kết quả phải là danh sách trống.

JSON lỗi định dạng → ném ngoại lệ hoặc log lỗi, không crash.

JSON chứa amount âm → bỏ qua giao dịch, log lỗi.

JSON hợp lệ → parse thành TransactionDTO đúng dữ liệu.

Đối với LedgerBalanceCalculator
Danh sách Account null → trả về 0, log cảnh báo.

Danh sách rỗng → trả về 0, log cảnh báo.

Danh sách chứa account null hoặc số dư âm → bỏ qua, không cộng vào tổng.

Kiểm thử activeOnly = true → chỉ tính account có status = ACTIVE.

Kiểm thử activeOnly = false → tính tất cả account hợp lệ.

Nội dung Prompt kiểm thử logic
Prompt:

"Bạn là Senior QA Engineer. Nhiệm vụ: viết unit test cho TransactionParser và LedgerBalanceCalculator.
[Công nghệ] Sử dụng JUnit 5 kết hợp Mockito để mock dependencies.
[Test Cases]

TransactionParser: kiểm thử JSON rỗng, JSON lỗi định dạng, JSON chứa amount âm, JSON hợp lệ.

LedgerBalanceCalculator: kiểm thử danh sách null, danh sách rỗng, danh sách chứa account null hoặc số dư âm, kiểm thử activeOnly true/false.
[Ràng buộc] Code JUnit 5 sạch, sử dụng @Mock, @InjectMocks, có chú thích tiếng Việt giải thích từng test case.
[Output] Sinh ra class test hoàn chỉnh."

import org.junit.jupiter.api.Test;
import org.junit.jupiter.api.Assertions;
import org.junit.jupiter.api.extension.ExtendWith;
import org.mockito.InjectMocks;
import org.mockito.Mock;
import org.mockito.junit.jupiter.MockitoExtension;

import java.util.Arrays;
import java.util.Collections;
import java.util.List;

@ExtendWith(MockitoExtension.class)
public class SecureBankUnitTest {

    @InjectMocks
    private TransactionParser transactionParser;

    @InjectMocks
    private LedgerBalanceCalculator ledgerBalanceCalculator;

    // ---------------- TransactionParser Tests ----------------

    @Test
    void testEmptyJsonString() {
        String json = "[]";
        List<TransactionDTO> result = transactionParser.parseTransactions(json);
        Assertions.assertTrue(result.isEmpty(), "JSON rỗng phải trả về danh sách trống");
    }

    @Test
    void testInvalidJsonFormat() {
        String json = "[{id: 'TX1', amount: 100}]"; // thiếu dấu ngoặc kép đúng chuẩn
        List<TransactionDTO> result = transactionParser.parseTransactions(json);
        Assertions.assertTrue(result.isEmpty(), "JSON lỗi định dạng phải trả về danh sách trống");
    }

    @Test
    void testNegativeAmountJson() {
        String json = "[{\"id\":\"TX1\",\"amount\":-500,\"status\":\"SUCCESS\",\"transactionDate\":\"2026-07-13T10:00:00\"}]";
        List<TransactionDTO> result = transactionParser.parseTransactions(json);
        Assertions.assertTrue(result.isEmpty(), "Amount âm phải bị bỏ qua");
    }

    @Test
    void testValidJson() {
        String json = "[{\"id\":\"TX2\",\"amount\":1000,\"status\":\"SUCCESS\",\"transactionDate\":\"2026-07-13T10:00:00\"}]";
        List<TransactionDTO> result = transactionParser.parseTransactions(json);
        Assertions.assertEquals(1, result.size(), "JSON hợp lệ phải parse thành 1 TransactionDTO");
        Assertions.assertEquals("TX2", result.get(0).id());
    }

    // ---------------- LedgerBalanceCalculator Tests ----------------

    @Test
    void testNullAccountList() {
        double total = ledgerBalanceCalculator.calculateTotalBalance(null, "HCM", true);
        Assertions.assertEquals(0, total, "Danh sách null phải trả về 0");
    }

    @Test
    void testEmptyAccountList() {
        double total = ledgerBalanceCalculator.calculateTotalBalance(Collections.emptyList(), "HCM", true);
        Assertions.assertEquals(0, total, "Danh sách rỗng phải trả về 0");
    }

    @Test
    void testAccountWithNegativeBalance() {
        Account acc = new Account("HCM", "ACTIVE", -100);
        double total = ledgerBalanceCalculator.calculateTotalBalance(Arrays.asList(acc), "HCM", true);
        Assertions.assertEquals(0, total, "Số dư âm không được cộng vào tổng");
    }

    @Test
    void testActiveOnlyTrue() {
        Account acc1 = new Account("HCM", "ACTIVE", 500);
        Account acc2 = new Account("HCM", "INACTIVE", 1000);
        double total = ledgerBalanceCalculator.calculateTotalBalance(Arrays.asList(acc1, acc2), "HCM", true);
        Assertions.assertEquals(500, total, "activeOnly=true chỉ tính account ACTIVE");
    }

    @Test
    void testActiveOnlyFalse() {
        Account acc1 = new Account("HCM", "ACTIVE", 500);
        Account acc2 = new Account("HCM", "INACTIVE", 1000);
        double total = ledgerBalanceCalculator.calculateTotalBalance(Arrays.asList(acc1, acc2), "HCM", false);
        Assertions.assertEquals(1500, total, "activeOnly=false tính cả ACTIVE và INACTIVE");
    }
}

// ---------------- Mock Account class ----------------
class Account {
    private String branch;
    private String status;
    private double balance;

    public Account(String branch, String status, double balance) {
        this.branch = branch;
        this.status = status;
        this.balance = balance;
    }

    public String getBranch() { return branch; }
    public String getStatus() { return status; }
    public double getBalance() { return balance; }
}
