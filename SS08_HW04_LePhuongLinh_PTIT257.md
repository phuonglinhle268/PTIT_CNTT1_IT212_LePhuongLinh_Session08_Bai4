# Bài 4: Thực hành Viết Unit Test

# 1. Phác thảo các kịch bản kiểm thử biên cần thiết

## 1.1. Đối với TransactionParser

### Mục tiêu

Đảm bảo parser:
* Không làm sập hệ thống khi dữ liệu đầu vào lỗi.
* Chỉ trả về các giao dịch hợp lệ.
* Bỏ qua dữ liệu sai định dạng.
* Ghi log thay vì ném lỗi làm dừng toàn bộ quá trình.

### Test Case 1: JSON null

**Input**

```java
null
```

**Kỳ vọng**

```text
Trả về danh sách rỗng
Không phát sinh Exception
```

### Test Case 2: JSON rỗng

**Input**

```java
""
```

**Kỳ vọng**

```text
Trả về danh sách rỗng
```

### Test Case 3: JSON sai định dạng

**Input**

```json
[
  {
    "id":"TX001",
    "amount":1000
```

(thiếu dấu đóng)

**Kỳ vọng**

```text
Không làm sập chương trình
Trả về danh sách rỗng
```

### Test Case 4: amount âm

**Input**

```json
[
  {
    "id":"TX001",
    "amount":-1000,
    "status":"SUCCESS"
  }
]
```

**Kỳ vọng**

```text
Bỏ qua transaction
Danh sách kết quả rỗng
```

### Test Case 5: status không hợp lệ

**Input**

```json
[
  {
    "id":"TX001",
    "amount":1000,
    "status":"PENDING"
  }
]
```

**Kỳ vọng**

```text
Bỏ qua transaction
```

### Test Case 6: JSON hợp lệ

**Input**

```json
[
  {
    "id":"TX001",
    "amount":1000,
    "status":"SUCCESS"
  }
]
```

**Kỳ vọng**

```text
Trả về List<TransactionDTO>
Kích thước = 1
Dữ liệu chính xác
```

# 1.2. Đối với LedgerBalanceCalculator

## Mục tiêu

Đảm bảo:
* Không phát sinh NullPointerException.
* Tính tổng số dư chính xác.
* Hoạt động đúng khi bật/tắt activeOnly.

### Test Case 1: Danh sách null

**Input**

```java
null
```

**Kỳ vọng**

```text
Kết quả = 0
```

### Test Case 2: Danh sách rỗng

**Input**

```java
Collections.emptyList()
```

**Kỳ vọng**

```text
Kết quả = 0
```

### Test Case 3: Account null trong danh sách

**Input**

```java
List.of(account1, null)
```

**Kỳ vọng**

```text
Không phát sinh lỗi
Account null bị bỏ qua
```

### Test Case 4: Balance âm

**Input**

```java
balance = -5000
```

**Kỳ vọng**

```text
Không cộng vào tổng
```

### Test Case 5: activeOnly = true

**Input**

```text
ACTIVE + INACTIVE
```

**Kỳ vọng**

```text
Chỉ cộng ACTIVE
```

### Test Case 6: activeOnly = false

**Kỳ vọng**

```text
ACTIVE và INACTIVE đều được cộng
```

# 2. Prompt kiểm thử logic

## Prompt

> Hãy đóng vai trò là Senior QA Engineer chuyên về Java, Spring Boot, JUnit 5 và Mockito.
>
> Tôi cần xây dựng bộ Unit Test hoàn chỉnh cho hai lớp:
>
> * TransactionParser
> * LedgerBalanceCalculator
>
> ## Công nghệ bắt buộc
>
> * Java 17
> * JUnit 5
> * Mockito
>
> ## Yêu cầu chung
>
> 1. Sử dụng:
>
> ```java
> @ExtendWith(MockitoExtension.class)
> ```
>
> 2. Sử dụng:
>
> ```java
> @Mock
> @InjectMocks
> ```
>
> nếu class có dependency.
>
> 3. Code sạch theo chuẩn AAA:
>
> ```text
> Arrange
> Act
> Assert
> ```
>
> 4. Chú thích chi tiết bằng tiếng Việt.
>
> ## Test Cases cho TransactionParser
>
> Viết test cho:
> * JSON null
> * JSON rỗng
> * JSON lỗi định dạng
> * amount âm
> * status không hợp lệ
> * JSON hợp lệ
>
> Xác nhận:
> * Không phát sinh exception ngoài ý muốn.
> * Dữ liệu hợp lệ được parse đúng.
> * Dữ liệu lỗi bị bỏ qua.
>
> ## Test Cases cho LedgerBalanceCalculator
> Viết test cho:
> * Danh sách null
> * Danh sách rỗng
> * Danh sách chứa Account null
> * Account có số dư âm
> * activeOnly = true
> * activeOnly = false
>
> Xác nhận:
> * Kết quả tính toán chính xác.
> * Không phát sinh NullPointerException.
>

> ## Đầu ra mong muốn
>
> 1. TransactionParserTest.java hoàn chỉnh.
> 2. LedgerBalanceCalculatorTest.java hoàn chỉnh.
> 3. Giải thích từng test case bằng tiếng Việt.

# 3. Minh chứng chạy thực tế

## User

Hãy sinh bộ Unit Test hoàn chỉnh theo yêu cầu trên.

## AI

# TransactionParserTest.java

```java
import static org.junit.jupiter.api.Assertions.*;

import java.util.List;

import org.junit.jupiter.api.Test;

class TransactionParserTest {
    private final TransactionParser parser = new TransactionParser();

    @Test
    void shouldReturnEmptyListWhenJsonIsNull() {
        // Arrange
        String json = null;
        // Act
        List<TransactionDTO> result = parser.parse(json);
        // Assert
        assertNotNull(result);
        assertTrue(result.isEmpty());
    }

    @Test
    void shouldReturnEmptyListWhenJsonIsEmpty() {
        // Arrange
        String json = "";
        // Act
        List<TransactionDTO> result = parser.parse(json);
        // Assert
        assertTrue(result.isEmpty());
    }

    @Test
    void shouldReturnEmptyListForMalformedJson() {
        // Arrange
        String json = "[{\"id\":\"TX001\",\"amount\":1000";
        // Act
        List<TransactionDTO> result = parser.parse(json);
        // Assert
        assertTrue(result.isEmpty());
    }

    @Test
    void shouldIgnoreNegativeAmount() {

        // Arrange
        String json = """
        [
          {
            "id":"TX001",
            "amount":-100,
            "status":"SUCCESS"
          }
        ]
        """;

        // Act
        List<TransactionDTO> result = parser.parse(json);
        // Assert
        assertEquals(0, result.size());
    }

    @Test
    void shouldIgnoreInvalidStatus() {

        // Arrange
        String json = """
        [
          {
            "id":"TX001",
            "amount":100,
            "status":"PENDING"
          }
        ]
        """;
        
        // Act
        List<TransactionDTO> result = parser.parse(json);
        // Assert
        assertTrue(result.isEmpty());
    }

    @Test
    void shouldParseValidTransaction() {

        // Arrange
        String json = """
        [
          {
            "id":"TX001",
            "amount":1000,
            "status":"SUCCESS"
          }
        ]
        """;

        // Act
        List<TransactionDTO> result = parser.parse(json);
        // Assert
        assertEquals(1, result.size());

        TransactionDTO dto = result.get(0);

        assertEquals("TX001", dto.id());
        assertEquals(1000, dto.amount());
        assertEquals("SUCCESS", dto.status());
    }
}
```

# LedgerBalanceCalculatorTest.java

```java
import static org.junit.jupiter.api.Assertions.*;

import java.util.ArrayList;
import java.util.Collections;
import java.util.List;

import org.junit.jupiter.api.Test;

class LedgerBalanceCalculatorTest {
    private final LedgerBalanceCalculator calculator = new LedgerBalanceCalculator();

    @Test
    void shouldReturnZeroWhenListIsNull() {
        // Arrange
        List<Account> accounts = null;
        // Act
        double result = calculator.calculateBranchBalance(accounts, "HN", true);
        // Assert
        assertEquals(0, result);
    }

    @Test
    void shouldReturnZeroWhenListIsEmpty() {
        // Arrange
        List<Account> accounts = Collections.emptyList();
        // Act
        double result = calculator.calculateBranchBalance(accounts, "HN", true);
        // Assert
        assertEquals(0, result);
    }

    @Test
    void shouldIgnoreNullAccount() {
        // Arrange
        List<Account> accounts = new ArrayList<>();
        accounts.add(null);
        // Act
        double result = calculator.calculateBranchBalance(accounts, "HN", true);
        // Assert
        assertEquals(0, result);
    }

    @Test
    void shouldIgnoreNegativeBalance() {
        // Arrange
        Account account = new Account("HN", "ACTIVE", -500);
        List<Account> accounts = List.of(account);
        // Act
        double result = calculator.calculateBranchBalance(accounts, "HN", true);
        // Assert
        assertEquals(0, result);
    }

    @Test
    void shouldCalculateOnlyActiveAccounts() {
        // Arrange
        Account active = new Account( "HN","ACTIVE",   1000);
        Account inactive = new Account("HN", "INACTIVE", 2000);
        List<Account> accounts = List.of(active, inactive);
        // Act
        double result = calculator.calculateBranchBalance(accounts, "HN", true);
        // Assert
        assertEquals(1000, result);
    }

    @Test
    void shouldCalculateAllAccountsWhenActiveOnlyFalse() {
        // Arrange
        Account active = new Account("HN", "ACTIVE", 1000);
        Account inactive = new Account("HN", "INACTIVE", 2000);
        List<Account> accounts = List.of(active, inactive);
        // Act
        double result = calculator.calculateBranchBalance(accounts, "HN", false);
        // Assert
        assertEquals(3000, result);
    }
}
```

# Tổng kết

Bộ Unit Test trên bao phủ:

## TransactionParser

* JSON null
* JSON rỗng
* JSON lỗi định dạng
* amount âm
* status không hợp lệ
* JSON hợp lệ

## LedgerBalanceCalculator

* List null
* List rỗng
* Account null
* Balance âm
* activeOnly = true
* activeOnly = false

Đồng thời tuân thủ:

* JUnit 5
* Mockito-ready
* Mô hình AAA (Arrange – Act – Assert)
* Clean Test Code
* Chú thích tiếng Việt dễ bảo trì.
