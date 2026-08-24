# Bài 2: Dò lỗi & tối ưu Code tích hợp SDK Tracing

## 1. Phân tích đoạn code cũ

Đoạn code hiện tại tồn tại **3 nhóm vấn đề chính: quản lý secret, rò rỉ dữ liệu nhạy cảm và thiếu định danh tracing**.

### 1.1. Hardcode Langfuse API Key

Trong `LangfuseConfig`:

```java
return new LangfuseClient(
    "pk-lf-1234567890abcdef",
    "sk-lf-0987654321fedcba",
    "https://cloud.langfuse.com"
);
```

Đây là lỗi bảo mật nghiêm trọng.

Secret key được lưu trực tiếp trong source code dẫn đến các rủi ro:

* Secret có thể bị commit lên Git.
* Người có quyền đọc source code có thể lấy được Secret Key.
* Secret có thể xuất hiện trong source archive hoặc CI/CD artifact.
* Khi key bị lộ phải sửa source và deploy lại.
* Khó quản lý nhiều môi trường `dev/staging/production`.

Đặc biệt, **Secret Key tuyệt đối không nên được coi là configuration thông thường**. Trong production nên lấy giá trị từ environment variable hoặc Secret Manager; `application.yml` chỉ nên tham chiếu đến biến môi trường.

---

### 1.2. Rò rỉ PII và dữ liệu giao dịch

Code cũ gửi trực tiếp:

```java
.input("User " + user + " chuyển tiền cho " + toAccount + " số tiền " + amount)
```

và:

```java
trace.output(
    "Thành công chuyển khoản "
    + amount
    + " từ "
    + user
    + " sang "
    + toAccount
);
```

Telemetry vì vậy có thể chứa:

* Tên/người dùng.
* Số tài khoản nguồn.
* Số tài khoản đích.
* Giá trị giao dịch.

Đây là **data leakage qua observability layer**.

Điểm quan trọng là tracing không nên trở thành một kênh lưu trữ toàn bộ dữ liệu nghiệp vụ.

Thay vì:

```text
Trace
 └── User Nguyễn Văn A
     Account 123456789
     Amount 50,000,000
```

nên chuyển thành:

```text
Trace
 ├── userId: user-8f31...
 ├── sessionId: session-92ab...
 ├── fromAccount: ****6789
 ├── toAccount: ****4321
 └── amount: [REDACTED]
```

---

### 1.3. Thiếu `userId` và `sessionId`

Code chỉ tạo:

```java
.name("bank-transfer")
```

nhưng không gắn định danh người dùng và phiên làm việc.

Điều này khiến việc truy vấn Langfuse khó khăn:

```text
User A
  ├── Trace ?
  ├── Trace ?
  └── Trace ?

User B
  ├── Trace ?
  └── Trace ?
```

Không có `userId`/`sessionId`, hệ thống khó trả lời:

* User nào thực hiện giao dịch?
* Các trace nào thuộc cùng một session?
* Một session có bao nhiêu giao dịch?
* Có lỗi xảy ra liên tiếp trong cùng session hay không?

Theo mô hình Langfuse:

```text
Session
   |
   +---- Trace 1
   |
   +---- Trace 2
   |
   +---- Trace 3
```

vì vậy cần gắn `sessionId` nhất quán cho các trace trong cùng phiên.

---

### 1.4. Không có cơ chế xử lý lỗi tracing

Code cũ giả định việc gửi telemetry luôn thành công.

Trong production, tracing **không được phép làm giao dịch ngân hàng thất bại**.

Nguyên tắc cần áp dụng:

```text
Bank Transfer
      |
      +------ Business Logic
      |
      +------ Telemetry
                  |
               FAIL
                  |
                  v
        Transfer vẫn tiếp tục
```

Nếu Langfuse unavailable, giao dịch vẫn phải được xử lý theo logic nghiệp vụ.

---

### 1.5. Field injection

Code cũ sử dụng:

```java
@Autowired
private LangfuseClient langfuseClient;
```

Nên chuyển sang **constructor injection**:

```java
public TransferService(LangfuseClient langfuseClient) {
    this.langfuseClient = langfuseClient;
}
```

Lợi ích:

* Dependency rõ ràng.
* Dễ unit test.
* Object immutable hơn.
* Tránh dependency injection ngầm.

---

# 2. Thiết kế sau khi refactor

Kiến trúc đề xuất:

```text
Environment / Secret Manager
             |
             v
       application.yml
             |
             v
    LangfuseProperties
             |
             v
       LangfuseConfig
             |
             v
      LangfuseClient
             |
             v
       TransferService
             |
       +-----+-----+
       |           |
       v           v
  PII Masking   Trace
       |           |
       +-----+-----+
             |
             v
          Langfuse
```

Nguyên tắc:

> **Secret không nằm trong Java source và không commit secret thật vào Git.**

---

# 3. `application.yml`

```yaml
langfuse:
  host: ${LANGFUSE_HOST:http://localhost:3000}
  public-key: ${LANGFUSE_PUBLIC_KEY}
  secret-key: ${LANGFUSE_SECRET_KEY}
```

Trong production, các giá trị nhạy cảm được inject từ environment:

```text
LANGFUSE_PUBLIC_KEY=pk-lf-xxxx
LANGFUSE_SECRET_KEY=sk-lf-xxxx
```

Ví dụ:

```bash
export LANGFUSE_PUBLIC_KEY="pk-lf-xxxxxxxx"
export LANGFUSE_SECRET_KEY="sk-lf-xxxxxxxx"
```

Không nên viết:

```yaml
langfuse:
  secret-key: sk-lf-0987654321fedcba
```

rồi commit file lên Git.

---

# 4. `LangfuseProperties.java`

Để sử dụng `@ConfigurationProperties`, tạo class cấu hình riêng:

```java
package com.rikkeipay.config;

import lombok.Getter;
import lombok.Setter;
import org.springframework.boot.context.properties.ConfigurationProperties;

@Getter
@Setter
@ConfigurationProperties(prefix = "langfuse")
public class LangfuseProperties {

    private String host;
    private String publicKey;
    private String secretKey;
}
```

Class này ánh xạ:

```yaml
langfuse:
  host: ...
  public-key: ...
  secret-key: ...
```

thành:

```java
properties.getHost();
properties.getPublicKey();
properties.getSecretKey();
```

---

# 5. `LangfuseConfig.java` sau refactor

```java
package com.rikkeipay.config;

import io.langfuse.client.LangfuseClient;
import org.springframework.boot.context.properties.EnableConfigurationProperties;
import org.springframework.context.annotation.Bean;
import org.springframework.context.annotation.Configuration;

@Configuration
@EnableConfigurationProperties(LangfuseProperties.class)
public class LangfuseConfig {

    @Bean
    public LangfuseClient langfuseClient(
            LangfuseProperties properties) {

        return new LangfuseClient(
                properties.getPublicKey(),
                properties.getSecretKey(),
                properties.getHost()
        );
    }
}
```

### Điểm cải thiện

Code không còn:

```java
"pk-lf-..."
"sk-lf-..."
```

mà lấy configuration thông qua:

```java
LangfuseProperties
```

Luồng configuration:

```text
Environment Variable
        ↓
application.yml
        ↓
@ConfigurationProperties
        ↓
LangfuseProperties
        ↓
LangfuseConfig
        ↓
LangfuseClient
```

---

# 6. PII Masking

Không nên gửi trực tiếp số tài khoản lên Langfuse.

Có thể sử dụng một utility riêng:

```java
package com.rikkeipay.service;

import org.springframework.stereotype.Component;

@Component
public class PiiMaskingService {

    public String maskAccount(String account) {

        if (account == null || account.isBlank()) {
            return "UNKNOWN";
        }

        if (account.length() <= 4) {
            return "****";
        }

        return "****" + account.substring(account.length() - 4);
    }

    public String maskUser(String user) {

        if (user == null || user.isBlank()) {
            return "UNKNOWN";
        }

        if (user.length() <= 2) {
            return "**";
        }

        return user.charAt(0)
                + "***"
                + user.charAt(user.length() - 1);
    }

    public String maskAmount(double amount) {
        return "[REDACTED]";
    }
}
```

Ví dụ:

```text
Nguyễn Văn A
        ↓
N***A

123456789
        ↓
****6789

50,000,000
        ↓
[REDACTED]
```

Trong production, với dữ liệu tài chính, có thể chọn **không ghi amount vào trace** thay vì chỉ masking.

---

# 7. `TransferService.java` sau refactor

Một phiên bản phù hợp với yêu cầu bài:

```java
package com.rikkeipay.service;

import io.langfuse.client.LangfuseClient;
import io.langfuse.client.model.Trace;
import org.springframework.stereotype.Service;

@Service
public class TransferService {

    private final LangfuseClient langfuseClient;
    private final PiiMaskingService piiMaskingService;

    public TransferService(
            LangfuseClient langfuseClient,
            PiiMaskingService piiMaskingService) {

        this.langfuseClient = langfuseClient;
        this.piiMaskingService = piiMaskingService;
    }

    public void processTransfer(
            String user,
            String sessionId,
            String fromAccount,
            String toAccount,
            double amount) {

        String maskedUser = piiMaskingService.maskUser(user);
        String maskedFromAccount =
                piiMaskingService.maskAccount(fromAccount);
        String maskedToAccount =
                piiMaskingService.maskAccount(toAccount);

        try {

            Trace trace = langfuseClient.trace(
                    new Trace()
                            .name("bank-transfer")
                            .userId(maskedUser)
                            .sessionId(sessionId)
                            .input(
                                    "Transfer request: "
                                            + "from="
                                            + maskedFromAccount
                                            + ", to="
                                            + maskedToAccount
                            )
            );

            System.out.println("Processing transfer...");

            // Business logic xử lý giao dịch
            boolean success = true;

            if (success) {

                trace.output(
                        "Transfer completed successfully. "
                                + "from="
                                + maskedFromAccount
                                + ", to="
                                + maskedToAccount
                );

            } else {

                trace.output(
                        "Transfer failed. "
                                + "from="
                                + maskedFromAccount
                                + ", to="
                                + maskedToAccount
                );
            }

        } catch (Exception tracingException) {

            /*
             * Langfuse chỉ là telemetry.
             * Lỗi tracing không được làm transaction thất bại.
             */
            System.err.println(
                    "Langfuse tracing failed: "
                            + tracingException.getMessage()
            );
        }
    }
}
```

---

# 8. Luồng xử lý sau refactor

```text
Request Transfer
       |
       v
+---------------------+
| TransferService     |
+----------+----------+
           |
           v
    PII Masking
           |
     +-----+------+
     |            |
     v            v
 userId       account
 masked       masked
     |            |
     +-----+------+
           |
           v
      Create Trace
           |
    +------+------+
    |             |
    v             v
userId       sessionId
    |             |
    +------+------+
           |
           v
       Langfuse
           |
      Trace stored
```

---

# 9. Ví dụ dữ liệu trước và sau

### Code cũ

```text
User Nguyễn Văn A chuyển tiền cho 123456789 số tiền 50000000
```

Đây là telemetry chứa quá nhiều thông tin nhạy cảm.

### Code mới

```text
Transfer request:
from=****6789,
to=****4321
```

Metadata định danh:

```text
userId   = N***A
sessionId = session-8f92...
```

Như vậy Langfuse vẫn có thể phục vụ **tracing và correlation**, nhưng không cần lưu toàn bộ PII.

---

# 10. Một điểm quan trọng về `userId`

Có thể dùng:

```java
.userId(maskedUser)
```

nhưng trong hệ thống production tốt hơn nên dùng **một internal identifier không chứa PII**, ví dụ:

```text
user-8f92a1c4
```

thay vì:

```text
Nguyễn Văn A
```

Do đó kiến trúc tốt hơn là:

```text
Customer
   |
   v
Internal User ID
user-8f92a1c4
   |
   +----> Langfuse userId
```

Langfuse chỉ cần identifier để correlation; không cần biết tên thật của khách hàng.

Tương tự:

```text
sessionId = session-20260824-a82f
```

có thể được sử dụng để gom các trace thuộc cùng một phiên.

---

# 11. So sánh trước và sau refactor

| Vấn đề               | Code cũ               | Code mới                                         |
| -------------------- | --------------------- | ------------------------------------------------ |
| API Key              | Hardcode              | `ConfigurationProperties` + Environment Variable |
| Secret trong Git     | Có nguy cơ            | Không cần commit secret                          |
| User ID              | Không có              | Có                                               |
| Session ID           | Không có              | Có                                               |
| Account              | Plain-text            | Mask                                             |
| Amount               | Plain-text            | Không ghi vào telemetry                          |
| PII                  | Rò rỉ                 | Được masking/redaction                           |
| Dependency Injection | Field injection       | Constructor injection                            |
| Tracing failure      | Có thể ảnh hưởng flow | Được cô lập                                      |
| Trace correlation    | Kém                   | Tốt                                              |
| Production security  | Không đạt             | Phù hợp hơn                                      |

---

# 12. Kết luận

Đoạn code ban đầu mắc **ba lỗi nghiêm trọng nhất**:

1. **Hardcode Langfuse Secret Key** → có nguy cơ compromise credentials.
2. **Gửi PII và dữ liệu giao dịch dạng plain-text vào telemetry** → vi phạm nguyên tắc data minimization và tạo thêm một kênh rò rỉ dữ liệu.
3. **Không có `userId` và `sessionId`** → không thể correlation trace theo người dùng và phiên giao dịch.

Sau refactor, kiến trúc đạt được:

```text
Secret
  ↓
Environment
  ↓
application.yml
  ↓
@ConfigurationProperties
  ↓
LangfuseClient
  ↓
TransferService
  ↓
PII Masking
  ↓
userId + sessionId + sanitized trace
  ↓
Langfuse
```

**Nguyên tắc cốt lõi:** Langfuse chỉ nên nhận **telemetry tối thiểu cần thiết để observability**, không phải bản sao của dữ liệu giao dịch ngân hàng.
