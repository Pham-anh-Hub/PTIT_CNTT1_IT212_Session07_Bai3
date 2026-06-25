
#       BÀI TẬP 3

## 1. Lỗi Clean Code trong code ban đầu
* Tên biến khó hiểu: `f`, `out`, `r`, `l`, `t`, `p`.
* Một phương thức làm quá nhiều việc: đọc file, xử lý đơn hàng, tính tiền, ghi file, in log → vi phạm SRP.
* Dùng `throws Exception` quá chung chung.
* Không kiểm tra `null`, rỗng, số cột CSV.
* Một dòng sai định dạng tiền có thể làm chương trình dừng.
* Đóng file thủ công, dễ bị rò rỉ tài nguyên khi có lỗi.
* Hardcode `"COMPLETED"`, `100`, `"Total"`, `"Order ID"`.
* Dùng `System.out.println()` thay vì logging.

---

## 2. Chuỗi Prompt Refinement Chain

### Vòng 1 — Robustness

```
Hãy refactor class ReportGenerator theo hướng Robustness.

Yêu cầu:
- Kiểm tra input file path và output file path không null/rỗng.
- Bỏ qua dòng CSV rỗng hoặc không đủ 3 cột.
- Xử lý NumberFormatException: amount sai thì bỏ qua dòng đó.
- Xử lý IOException rõ ràng, không dùng throws Exception chung chung.
- Dùng try-with-resources để tự động đóng file.
- Giữ nguyên nghiệp vụ: chỉ lấy order COMPLETED và amount > 100.
- Trả về mã Java hoàn chỉnh và giải thích ngắn gọn.
```

### Vòng 2 — Clean Code & SRP

```
Tiếp tục refactor kết quả vòng trước theo Clean Code và SRP.

Yêu cầu:
- Tách các class:
  + OrderFileReader: đọc file CSV.
  + OrderProcessor: lọc order và tính tổng tiền.
  + ReportFileWriter: ghi file báo cáo.
  + ReportGenerator: điều phối luồng xử lý.
- Tạo class Order gồm orderId, amount, status.
- Tạo class ReportResult gồm totalAmount và danh sách orderId.
- Đổi tên biến, phương thức rõ nghĩa theo CamelCase.
- Giảm if lồng nhau bằng guard clause hoặc stream.
- Trả về toàn bộ mã Java hoàn chỉnh.
```

### Vòng 3 — Logging & Context Tuning

```
Tiếp tục cải tiến mã Java theo chuẩn doanh nghiệp.

Yêu cầu:
- Dùng Lombok @Slf4j thay cho System.out.println.
- Log khi đọc file, bỏ qua dòng lỗi, ghi file và khi hoàn thành.
- Tạo ReportConfiguration chứa:
  + completedStatus
  + minimumAmount
  + totalLabel
  + orderIdLabel
- Không hardcode "COMPLETED", 100, "Total", "Order ID".
- Truyền cấu hình qua constructor.
- Hỗ trợ Java 17.
- Trả về dependency Lombok, mã nguồn hoàn chỉnh và class Main chạy thử.
```


## 3. Mã nguồn sau tối ưu

```
// ReportConfiguration.java
import lombok.Value;

@Value
public class ReportConfiguration {
    String completedStatus;
    double minimumAmount;
    String totalLabel;
    String orderIdLabel;
}
```

```
// Order.java
import lombok.Value;

@Value
public class Order {
    String orderId;
    double amount;
    String status;
}
```

```
// ReportResult.java
import lombok.Value;
import java.util.List;

@Value
public class ReportResult {
    double totalAmount;
    List<String> orderIds;
}
```

```
// OrderFileReader.java
import lombok.extern.slf4j.Slf4j;

import java.io.IOException;
import java.nio.file.Files;
import java.nio.file.Path;
import java.util.ArrayList;
import java.util.List;

@Slf4j
public class OrderFileReader {

    public List<Order> readOrders(Path inputPath) throws IOException {
        if (inputPath == null) {
            throw new IllegalArgumentException("Input path must not be null");
        }

        List<Order> orders = new ArrayList<>();

        try (var reader = Files.newBufferedReader(inputPath)) {
            String line;
            int lineNumber = 0;

            while ((line = reader.readLine()) != null) {
                lineNumber++;

                if (line.isBlank()) {
                    continue;
                }

                String[] columns = line.split(",");

                if (columns.length < 3) {
                    log.warn("Skipping invalid line {}", lineNumber);
                    continue;
                }

                try {
                    orders.add(new Order(
                            columns[0].trim(),
                            Double.parseDouble(columns[1].trim()),
                            columns[2].trim()
                    ));
                } catch (NumberFormatException exception) {
                    log.warn("Invalid amount at line {}", lineNumber);
                }
            }
        }

        return orders;
    }
}
```

```
// OrderProcessor.java
import java.util.List;

public class OrderProcessor {

    public ReportResult process(
            List<Order> orders,
            ReportConfiguration configuration
    ) {
        List<Order> validOrders = orders.stream()
                .filter(order -> configuration.getCompletedStatus()
                        .equalsIgnoreCase(order.getStatus()))
                .filter(order -> order.getAmount() > configuration.getMinimumAmount())
                .toList();

        double totalAmount = validOrders.stream()
                .mapToDouble(Order::getAmount)
                .sum();

        List<String> orderIds = validOrders.stream()
                .map(Order::getOrderId)
                .toList();

        return new ReportResult(totalAmount, orderIds);
    }
}
```

```
// ReportFileWriter.java
import lombok.extern.slf4j.Slf4j;

import java.io.IOException;
import java.nio.file.Files;
import java.nio.file.Path;

@Slf4j
public class ReportFileWriter {

    public void write(
            Path outputPath,
            ReportResult reportResult,
            ReportConfiguration configuration
    ) throws IOException {
        if (outputPath == null) {
            throw new IllegalArgumentException("Output path must not be null");
        }

        try (var writer = Files.newBufferedWriter(outputPath)) {
            writer.write(configuration.getTotalLabel() + ": " + reportResult.getTotalAmount());
            writer.newLine();

            for (String orderId : reportResult.getOrderIds()) {
                writer.write(configuration.getOrderIdLabel() + ": " + orderId);
                writer.newLine();
            }
        }

        log.info("Report written successfully: {}", outputPath);
    }
}
```

```
// ReportGenerator.java
import lombok.RequiredArgsConstructor;
import lombok.extern.slf4j.Slf4j;

import java.io.IOException;
import java.nio.file.Path;
import java.util.List;

@Slf4j
@RequiredArgsConstructor
public class ReportGenerator {

    private final OrderFileReader orderFileReader;
    private final OrderProcessor orderProcessor;
    private final ReportFileWriter reportFileWriter;
    private final ReportConfiguration configuration;

    public void generate(Path inputPath, Path outputPath) {
        try {
            List<Order> orders = orderFileReader.readOrders(inputPath);

            ReportResult reportResult = orderProcessor.process(
                    orders,
                    configuration
            );

            reportFileWriter.write(
                    outputPath,
                    reportResult,
                    configuration
            );

            log.info("Report generation completed");
        } catch (IOException exception) {
            log.error("Failed to generate report", exception);
        }
    }
}
```

```
// Main.java
import java.nio.file.Path;

public class Main {

    public static void main(String[] args) {
        ReportConfiguration configuration = new ReportConfiguration(
                "COMPLETED",
                100.0,
                "Total",
                "Order ID"
        );

        ReportGenerator reportGenerator = new ReportGenerator(
                new OrderFileReader(),
                new OrderProcessor(),
                new ReportFileWriter(),
                configuration
        );

        reportGenerator.generate(
                Path.of("orders.csv"),
                Path.of("report.txt")
        );
    }
}
```

```
<!-- pom.xml -->
<dependency>
    <groupId>org.projectlombok</groupId>
    <artifactId>lombok</artifactId>
    <version>1.18.38</version>
    <scope>provided</scope>
</dependency>
```
