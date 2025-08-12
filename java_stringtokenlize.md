## 1️⃣ StringTokenizer tách chuỗi theo khoảng trắng (space)

```java
import java.util.StringTokenizer;

public class TokenizerBySpace {
    public static void main(String[] args) {
        StringTokenizer st = new StringTokenizer("apple ball cat dog", " ");
        
        while (st.hasMoreTokens()) {
            System.out.println(st.nextToken());
        }
        // Output:
        // apple
        // ball
        // cat
        // dog
    }
}
```

💡 **" "** là dấu phân tách (delimiter) — ở đây là khoảng trắng.

---

## 2️⃣ StringTokenizer tách chuỗi theo dấu phẩy (comma)

```java
import java.util.StringTokenizer;

public class TokenizerByComma {
    public static void main(String[] args) {
        StringTokenizer st = new StringTokenizer("apple,ball cat,dog", ",");
        
        while (st.hasMoreTokens()) {
            System.out.println(st.nextToken());
        }
        // Output:
        // apple
        // ball cat
        // dog
    }
}
```

💡 Chỉ tách ở dấu **`,`**, phần còn lại giữ nguyên.

---

## 3️⃣ Tách chuỗi theo nhiều ký tự phân tách

```java
import java.util.StringTokenizer;

public class TokenizerMultipleDelimiters {
    public static void main(String[] args) {
        StringTokenizer st = new StringTokenizer("apple,ball cat;dog", ",; ");
        
        while (st.hasMoreTokens()) {
            System.out.println(st.nextToken());
        }
        // Output:
        // apple
        // ball
        // cat
        // dog
    }
}
```

💡 Có thể truyền **nhiều ký tự phân tách** cùng lúc, ví dụ `",; "`.

---

## 4️⃣ Tách và giữ lại ký tự phân tách

```java
import java.util.StringTokenizer;

public class TokenizerWithDelimiters {
    public static void main(String[] args) {
        // true => giữ lại cả dấu phân cách
        StringTokenizer st = new StringTokenizer("apple,ball cat,dog", ",", true);
        
        while (st.hasMoreTokens()) {
            System.out.println(st.nextToken());
        }
        // Output:
        // apple
        // ,
        // ball cat
        // ,
        // dog
    }
}
```

💡 Tham số **true** cho phép giữ lại dấu phân tách như một token riêng.