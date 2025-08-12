# Xử lý String trong Java

## 1. So sánh chuỗi

### `.equals()` - Phân biệt chữ hoa thường
```java
String a = "Hello";
String b = "hello";
System.out.println(a.equals(b)); // false
```

### `.equalsIgnoreCase()` - Không phân biệt chữ hoa thường
```java
String a = "Hello";
String b = "hello";
System.out.println(a.equalsIgnoreCase(b)); // true
```

---

## 2. Biến đổi chuỗi

### `toUpperCase()`
```java
String a = "hello";
System.out.println(a.toUpperCase()); // HELLO
```

### `toLowerCase()`
```java
String a = "HELLO";
System.out.println(a.toLowerCase()); // hello
```

---

## 3. Tìm một chuỗi bên trong chuỗi khác

### `contains()`
```java
String a = "Java programming";
System.out.println(a.contains("program")); // true
```

### `indexOf()`
```java
String a = "Java programming";
System.out.println(a.indexOf("a")); // 1 (vị trí đầu tiên)
```

---

## 4. String pool
Là vùng nhớ đặc biệt trong heap, chỉ lưu String literal ("chuỗi cố định").
```java
String a = "Hello";
String b = "Hello";
System.out.println(a == b); // true (cùng tham chiếu trong String pool)
```

---

## 5. Heap
Là vùng nhớ của JVM, dùng để lưu các object.
```java
String a = new String("Hello");
String b = new String("Hello");
System.out.println(a == b); // false (khác tham chiếu, dù cùng nội dung)
```

---

## 6. Tách chuỗi

### Tách dựa trên ký tự
```java
String data = "apple;banana;cherry";
String[] fruits = data.split(";");
for (String f : fruits) System.out.println(f);
```

### Tách theo regex
```java
String text = "one1two2three3";
String[] parts = text.split("\d");
for (String p : parts) System.out.println(p);
```

---

## 7. Nối chuỗi

### `String.join()`
```java
String result = String.join(", ", "A", "B", "C");
System.out.println(result); // A, B, C
```

### `StringJoiner`
```java
import java.util.StringJoiner;
StringJoiner sj = new StringJoiner(", ", "[", "]");
sj.add("A").add("B").add("C");
System.out.println(sj); // [A, B, C]
```

### `Collectors.joining()` (Stream API)
```java
import java.util.stream.Collectors;
import java.util.Arrays;
String result = Arrays.asList("A", "B", "C").stream()
                     .collect(Collectors.joining(", "));
System.out.println(result); // A, B, C
```

---

## 8. Cắt chuỗi

### `substring(int start)`
```java
String a = "Hello World";
System.out.println(a.substring(6)); // World
```

### `substring(int start, int end)`
```java
String a = "Hello World";
System.out.println(a.substring(0, 5)); // Hello
```

---

## 9. Đảo ngược chuỗi

### Dùng `StringBuilder`
```java
String a = "Hello";
String reversed = new StringBuilder(a).reverse().toString();
System.out.println(reversed); // olleH
```

### Dùng `StringBuffer`
```java
String a = "Hello";
String reversed = new StringBuffer(a).reverse().toString();
System.out.println(reversed); // olleH
```

---

## 10. Xoá bỏ khoảng trắng

### `trim()`
```java
String a = "   Hello   ";
System.out.println(a.trim()); // "Hello"
```

---

## 11. Thay thế ký tự trong chuỗi

### `replace()`
```java
String a = "Java";
System.out.println(a.replace("a", "o")); // Jovo
```

---

## 12. Chiều dài chuỗi

### `length()`
```java
String a = "Hello";
System.out.println(a.length()); // 5
```

---

## 13. Đếm số lần xuất hiện của chuỗi con hoặc ký tự

### `countMatches()` (Apache Commons Lang)
```java
import org.apache.commons.lang3.StringUtils;
String a = "banana";
System.out.println(StringUtils.countMatches(a, "a")); // 3
```
Hoặc dùng Java thuần:
```java
String a = "banana";
long count = a.chars().filter(ch -> ch == 'a').count();
System.out.println(count); // 3
```
