## 1️⃣ Chia chuỗi thành các phần có độ dài cố định (biết trước)

```java
public class SplitFixedLength {
    public static void main(String[] args) {
        String str = "abcdefgh12345678ijklmnop";
        
        // Chia mỗi 8 ký tự một lần
        String[] parts = str.split("(?<=\\G.{8})");

        for (String part : parts) {
            System.out.println(part);
        }
        // Output:
        // abcdefgh
        // 12345678
        // ijklmnop
    }
}
```

💡 `(?<=\\G.{8})` nghĩa là: cứ sau mỗi 8 ký tự từ điểm kết thúc lần cắt trước đó, tiến hành cắt tiếp.

---

## 2️⃣ Chia chuỗi thành các phần với độ dài thay đổi (do người dùng nhập)

```java
public class SplitVariableLength {
    public static void main(String[] args) {
        String str = "abcdefgh12345678ijklmnop";
        int length = 5; // bạn có thể thay đổi số này

        // Chia mỗi 'length' ký tự
        String[] parts = str.split("(?<=\\G.{" + length + "})");

        for (String part : parts) {
            System.out.println(part);
        }
        // Output (length = 5):
        // abcde
        // fgh12
        // 34567
        // 8ijkl
        // mnop
    }
}
```

💡 `length` được đưa vào regex để tùy chỉnh độ dài cắt.

---

## 3️⃣ Cách chia không dùng Regex (thuần Java)

```java
import java.util.ArrayList;
import java.util.List;

public class SplitWithoutRegex {
    public static void main(String[] args) {
        String str = "abcdefgh12345678ijklmnop";
        int length = 4;
        List<String> result = new ArrayList<>();

        for (int i = 0; i < str.length(); i += length) {
            result.add(str.substring(i, Math.min(i + length, str.length())));
        }

        result.forEach(System.out::println);
        // Output (length = 4):
        // abcd
        // efgh
        // 1234
        // 5678
        // ijkl
        // mnop
    }
}
```

💡 Cách này dễ đọc hơn, không cần nhớ regex, nhưng code dài hơn.
