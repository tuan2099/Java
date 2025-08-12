## 📌 **Các phương thức của `StringBuffer` và ví dụ**

### 1. `append(String s)` – Thêm chuỗi vào cuối

```java
StringBuffer sb = new StringBuffer("Hello");
sb.append(" World");
System.out.println(sb); // Hello World
```

---

### 2. `insert(int offset, String s)` – Chèn chuỗi vào vị trí chỉ định

```java
StringBuffer sb = new StringBuffer("HelloWorld");
sb.insert(5, " ");
System.out.println(sb); // Hello World
```

---

### 3. `replace(int startIndex, int endIndex, String str)` – Thay thế chuỗi con

```java
StringBuffer sb = new StringBuffer("I love Java");
sb.replace(7, 11, "Python");
System.out.println(sb); // I love Python
```

---

### 4. `delete(int startIndex, int endIndex)` – Xóa chuỗi con

```java
StringBuffer sb = new StringBuffer("Java is fun");
sb.delete(5, 8);
System.out.println(sb); // Java fun
```

---

### 5. `reverse()` – Đảo ngược chuỗi

```java
StringBuffer sb = new StringBuffer("Java");
sb.reverse();
System.out.println(sb); // avaJ
```

---

### 6. `capacity()` – Lấy dung lượng bộ nhớ hiện tại

```java
StringBuffer sb = new StringBuffer();
System.out.println(sb.capacity()); // 16 (mặc định)
```

---

### 7. `ensureCapacity(int minimumCapacity)` – Đảm bảo dung lượng tối thiểu

```java
StringBuffer sb = new StringBuffer();
sb.ensureCapacity(50);
System.out.println(sb.capacity()); // >= 50
```

---

### 8. `charAt(int index)` – Lấy ký tự tại vị trí

```java
StringBuffer sb = new StringBuffer("Java");
System.out.println(sb.charAt(2)); // v
```

---

### 9. `length()` – Độ dài chuỗi

```java
StringBuffer sb = new StringBuffer("Java");
System.out.println(sb.length()); // 4
```

---

### 10. `substring(int beginIndex)` – Lấy chuỗi con từ vị trí

```java
StringBuffer sb = new StringBuffer("Hello World");
System.out.println(sb.substring(6)); // World
```

---

### 11. `substring(int beginIndex, int endIndex)` – Lấy chuỗi con trong khoảng

```java
StringBuffer sb = new StringBuffer("Hello World");
System.out.println(sb.substring(0, 5)); // Hello
```




