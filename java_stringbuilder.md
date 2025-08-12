StringBuilder: Phù hợp cho việc nối chuỗi hoặc chỉnh sửa chuỗi.

StringBuffer: Dùng khi cần phiên bản thread-safe của StringBuilder.

Formatter: Dùng khi cần định dạng chuỗi phức tạp.

StringJoiner: Dùng để nối chuỗi có dấu phân cách rõ ràng.

## 1️⃣ StringBuilder (nối chuỗi nhanh, không thread-safe)

```java
public class StringBuilderExample {
    public static void main(String[] args) {
        int one = 1;
        String color = "red";

        StringBuilder sb = new StringBuilder();
        sb.append("One")       // Thêm chuỗi "One"
          .append(one)         // Thêm số 1
          .append(", Color=")  // Thêm chuỗi ", Color="
          .append(color)       // Thêm chuỗi "red"
          .append('\n');       // Thêm ký tự xuống dòng

        System.out.print(sb);
        // Output: One1, Color=red
    }
}
```

💡 Dùng khi cần nối chuỗi nhiều lần và không cần đồng bộ giữa nhiều luồng.

---

## 2️⃣ StringBuffer (giống StringBuilder nhưng thread-safe)

```java
public class StringBufferExample {
    public static void main(String[] args) {
        int one = 1;
        String color = "red";

        StringBuffer sb = new StringBuffer();
        sb.append("One")
          .append(one)
          .append(", Color=")
          .append(color)
          .append('\n');

        System.out.print(sb);
        // Output: One1, Color=red
    }
}
```

💡 Dùng khi nhiều luồng cùng truy cập và chỉnh sửa một chuỗi.

---

## 3️⃣ Formatter (định dạng chuỗi như printf)

```java
import java.util.Formatter;

public class FormatterExample {
    public static void main(String[] args) {
        int one = 1;
        String color = "red";

        Formatter f = new Formatter();
        f.format("One=%d, Color=%s%n", one, color);
        System.out.print(f);

        // Cách ngắn gọn hơn với String.format()
        System.out.print(String.format("One=%d, Color=%s%n", one, color));

        // Output (cả 2 cách):
        // One=1, Color=red
    }
}
```

💡 Dùng khi cần format dữ liệu vào chuỗi với template.

---

## 4️⃣ StringJoiner (nối chuỗi có phân cách)

```java
import java.util.StringJoiner;

public class StringJoinerExample {
    public static void main(String[] args) {
        StringJoiner sj = new StringJoiner(", ", "[", "]"); 
        // ", " là dấu phân cách
        // "[" và "]" là prefix & suffix

        sj.add("A");
        sj.add("B");
        sj.add("C");

        System.out.println(sj);
        // Output: [A, B, C]
    }
}
```

💡 Dùng để nối danh sách chuỗi với phân cách và bao ngoài.


