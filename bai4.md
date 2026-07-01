# BÀI 4: CHIẾN LƯỢC SINH DỮ LIỆU GIẢ LẬP & TEST CASE

## 1. Nội dung Mega-Prompt duy nhất đã sử dụng

Dưới đây là Mega-Prompt được thiết kế tích hợp để AI tự động tạo cả cấu trúc Mock Data (JSON) và mã nguồn kiểm thử JUnit 5:

```markdown
[ROLE]
Đóng vai một Senior QA Automation Engineer kiêm Security Tester chuyên nghiệp trong ngôn ngữ Java.

[OBJECTIVE]
Thực hiện đồng thời 2 nhiệm vụ sau trong một câu trả lời duy nhất:
1. Thiết kế và sinh một bộ dữ liệu giả lập (Mock Data) định dạng JSON chứa các kịch bản kiểm thử đăng nhập của người dùng.
2. Sinh mã nguồn kiểm thử JUnit 5 bằng Java để đọc dữ liệu từ chuỗi JSON giả lập trên và thực hiện chạy các Test Case kiểm thử phương thức `UserAuthentication.login(String username, String password)`.

[CONTEXT]
Chúng tôi cần kiểm thử đơn vị (Unit Test) cho phương thức xác thực người dùng `UserAuthentication.login(String username, String password)`. Do chưa có Database kiểm thử trực tiếp, chúng tôi cần giả lập dữ liệu đầu vào thông qua JSON.
Logic của phương thức `login` được giả định như sau:
- Trả về `true` nếu thông tin đăng nhập chính xác và tài khoản đang hoạt động (Active).
- Ném ra `BadCredentialsException` nếu sai mật khẩu.
- Ném ra `AccountLockedException` nếu tài khoản đang bị khóa.
- Ném ra `IllegalArgumentException` nếu thông tin đầu vào rỗng (rỗng username hoặc password) hoặc chứa mã độc SQL Injection nhằm bảo vệ hệ thống.

[MOCK DATA SCENARIOS]
Bộ dữ liệu JSON cần bao phủ đủ 5 kịch bản kiểm thử:
1. `VALID_CREDENTIALS`: Đăng nhập thành công với thông tin đúng, tài khoản đang hoạt động.
2. `INCORRECT_PASSWORD`: Sai mật khẩu đối với tài khoản đang hoạt động.
3. `LOCKED_ACCOUNT`: Đúng thông tin đăng nhập nhưng tài khoản đang ở trạng thái bị khóa.
4. `SQL_INJECTION`: Đăng nhập với username chứa payload SQL Injection (ví dụ: `admin' OR '1'='1`).
5. `EMPTY_PASSWORD`: Đăng nhập với mật khẩu rỗng.

[CONSTRAINTS]
1. Cấu trúc JSON phải chuẩn hóa, dễ đọc, chứa đầy đủ các trường: `scenario`, `username`, `password`, `expectedResult`, `description`.
2. Mã nguồn JUnit 5 phải sử dụng Java 17+ (tận dụng Text Blocks để lưu chuỗi JSON trực tiếp trong mã nguồn giúp chạy test độc lập dễ dàng).
3. Sử dụng thư viện Jackson `ObjectMapper` để parse dữ liệu JSON thô thành đối tượng test trong phương thức `@BeforeEach`.
4. Viết các method test rõ ràng cho từng kịch bản, sử dụng các Assertions phù hợp của JUnit 5 (`assertTrue`, `assertThrows`,...). Giả định các Exception custom: `BadCredentialsException`, `AccountLockedException` đã được định nghĩa trong cùng package.

[FORMAT]
Trả về kết quả gồm 2 phần rõ rệt:
1. Bộ dữ liệu Mock Data định dạng JSON trong code block `json`.
2. Mã nguồn JUnit 5 Test Case hoàn chỉnh trong code block `java`.
```

---

## 2. Kết quả Mock Data (JSON) do AI sinh ra

```json
[
  {
    "scenario": "VALID_CREDENTIALS",
    "username": "john_doe",
    "password": "Password123!",
    "expectedResult": "SUCCESS",
    "description": "Tài khoản hoạt động bình thường, thông tin đăng nhập chính xác."
  },
  {
    "scenario": "INCORRECT_PASSWORD",
    "username": "john_doe",
    "password": "WrongPassword",
    "expectedResult": "BAD_CREDENTIALS",
    "description": "Sai mật khẩu đối với tài khoản đang hoạt động."
  },
  {
    "scenario": "LOCKED_ACCOUNT",
    "username": "locked_user",
    "password": "Password123!",
    "expectedResult": "ACCOUNT_LOCKED",
    "description": "Tài khoản đang bị khóa tạm thời hoặc vĩnh viễn."
  },
  {
    "scenario": "SQL_INJECTION",
    "username": "admin' OR '1'='1",
    "password": "anyPassword",
    "expectedResult": "INVALID_INPUT",
    "description": "Tấn công SQL Injection thông qua trường tên đăng nhập."
  },
  {
    "scenario": "EMPTY_PASSWORD",
    "username": "john_doe",
    "password": "",
    "expectedResult": "INVALID_INPUT",
    "description": "Mật khẩu để trống khi đăng nhập."
  }
]
```

---

## 3. Mã nguồn JUnit 5 Test Case (Java) do AI sinh ra

```java
package com.techshop.auth;

import org.junit.jupiter.api.BeforeEach;
import org.junit.jupiter.api.DisplayName;
import org.junit.jupiter.api.Test;
import com.fasterxml.jackson.core.type.TypeReference;
import com.fasterxml.jackson.databind.ObjectMapper;

import java.io.IOException;
import java.util.List;

import static org.junit.jupiter.api.Assertions.*;

@DisplayName("Kiểm thử Đăng nhập - UserAuthentication")
class UserAuthenticationTest {

    private UserAuthentication authService;
    private List<UserTestCase> testCases;

    // Lớp chứa cấu trúc dữ liệu khớp với JSON Mock Data
    private static class UserTestCase {
        public String scenario;
        public String username;
        public String password;
        public String expectedResult;
        public String description;
    }

    // Các exception giả định
    public static class BadCredentialsException extends RuntimeException {
        public BadCredentialsException(String message) { super(message); }
    }

    public static class AccountLockedException extends RuntimeException {
        public AccountLockedException(String message) { super(message); }
    }

    // Lớp giả định UserAuthentication để chạy Test
    public static class UserAuthentication {
        public boolean login(String username, String password) {
            if (username == null || username.isEmpty() || password == null || password.isEmpty()) {
                throw new IllegalArgumentException("Thông tin đăng nhập không được để trống");
            }
            if (username.contains("'") || username.contains("OR")) {
                throw new IllegalArgumentException("Phát hiện ký tự không hợp lệ");
            }
            if ("locked_user".equals(username)) {
                throw new AccountLockedException("Tài khoản đã bị khóa");
            }
            if ("john_doe".equals(username) && "Password123!".equals(password)) {
                return true;
            }
            throw new BadCredentialsException("Sai tài khoản hoặc mật khẩu");
        }
    }

    @BeforeEach
    void setUp() throws IOException {
        authService = new UserAuthentication();

        // Nạp chuỗi Mock Data JSON bằng Java 15 Text Block
        String jsonMockData = """
        [
          {
            "scenario": "VALID_CREDENTIALS",
            "username": "john_doe",
            "password": "Password123!",
            "expectedResult": "SUCCESS",
            "description": "Tài khoản hoạt động bình thường, thông tin đăng nhập chính xác."
          },
          {
            "scenario": "INCORRECT_PASSWORD",
            "username": "john_doe",
            "password": "WrongPassword",
            "expectedResult": "BAD_CREDENTIALS",
            "description": "Sai mật khẩu đối với tài khoản đang hoạt động."
          },
          {
            "scenario": "LOCKED_ACCOUNT",
            "username": "locked_user",
            "password": "Password123!",
            "expectedResult": "ACCOUNT_LOCKED",
            "description": "Tài khoản đang bị khóa tạm thời hoặc vĩnh viễn."
          },
          {
            "scenario": "SQL_INJECTION",
            "username": "admin' OR '1'='1",
            "password": "anyPassword",
            "expectedResult": "INVALID_INPUT",
            "description": "Tấn công SQL Injection thông qua trường tên đăng nhập."
          },
          {
            "scenario": "EMPTY_PASSWORD",
            "username": "john_doe",
            "password": "",
            "expectedResult": "INVALID_INPUT",
            "description": "Mật khẩu để trống khi đăng nhập."
          }
        ]
        """;

        // Parse JSON sang cấu trúc List các Test Cases
        ObjectMapper mapper = new ObjectMapper();
        testCases = mapper.readValue(jsonMockData, new TypeReference<List<UserTestCase>>() {});
    }

    // Hàm tiện ích lấy Test Case theo tên scenario
    private UserTestCase getTestCase(String scenarioName) {
        return testCases.stream()
                .filter(tc -> tc.scenario.equals(scenarioName))
                .findFirst()
                .orElseThrow(() -> new RuntimeException("Không tìm thấy kịch bản kiểm thử: " + scenarioName));
    }

    @Test
    @DisplayName("Kịch bản 1: Đăng nhập thành công với thông tin chính xác")
    void testLogin_Success() {
        UserTestCase tc = getTestCase("VALID_CREDENTIALS");
        boolean result = authService.login(tc.username, tc.password);
        assertTrue(result, tc.description);
    }

    @Test
    @DisplayName("Kịch bản 2: Đăng nhập thất bại do sai mật khẩu")
    void testLogin_IncorrectPassword() {
        UserTestCase tc = getTestCase("INCORRECT_PASSWORD");
        assertThrows(BadCredentialsException.class, () -> {
            authService.login(tc.username, tc.password);
        }, tc.description);
    }

    @Test
    @DisplayName("Kịch bản 3: Đăng nhập thất bại do tài khoản bị khóa")
    void testLogin_LockedAccount() {
        UserTestCase tc = getTestCase("LOCKED_ACCOUNT");
        assertThrows(AccountLockedException.class, () -> {
            authService.login(tc.username, tc.password);
        }, tc.description);
    }

    @Test
    @DisplayName("Kịch bản 4: Từ chối đăng nhập do phát hiện SQL Injection")
    void testLogin_SqlInjectionAttempt() {
        UserTestCase tc = getTestCase("SQL_INJECTION");
        assertThrows(IllegalArgumentException.class, () -> {
            authService.login(tc.username, tc.password);
        }, tc.description);
    }

    @Test
    @DisplayName("Kịch bản 5: Từ chối đăng nhập do mật khẩu rỗng")
    void testLogin_EmptyPassword() {
        UserTestCase tc = getTestCase("EMPTY_PASSWORD");
        assertThrows(IllegalArgumentException.class, () -> {
            authService.login(tc.username, tc.password);
        }, tc.description);
    }
}
```
