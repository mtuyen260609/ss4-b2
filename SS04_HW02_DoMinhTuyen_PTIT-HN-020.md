# BÀI 2: Tối ưu Prompt

## Prompt sau khi tối ưu

```text
Bạn là một Java Debugger có nhiều năm kinh nghiệm trong việc phân tích Stack Trace, tìm nguyên nhân lỗi và đề xuất giải pháp theo các nguyên tắc Clean Code và OOP.

Tôi đang chạy chương trình Java và gặp lỗi NullPointerException. Dưới đây là mã nguồn và Stack Trace.

Mã nguồn:

import java.util.List;

public class UserManager {

    private List<String> users; // Danh sách chưa được khởi tạo

    public void addUser(String user) {
        users.add(user);
    }

}

Stack Trace:

Exception in thread "main" java.lang.NullPointerException: Cannot invoke "java.util.List.add(Object)" because "this.users" is null
    at UserManager.addUser(UserManager.java:7)
    at Main.main(Main.java:6)

Yêu cầu:

1. Đóng vai trò là chuyên gia gỡ lỗi Java (Java Debugger).
2. Phân tích Stack Trace và xác định chính xác nguyên nhân gốc rễ (Root Cause) của lỗi.
3. Giải thích vì sao lỗi NullPointerException xảy ra.
4. Đề xuất cách sửa an toàn nhất bằng cách khởi tạo danh sách bằng ArrayList.
5. Không phá vỡ tính bao đóng (Encapsulation) của OOP, không chuyển thuộc tính users thành public.
6. Giữ nguyên chức năng của chương trình.
7. Trả về:
   - Giải thích nguyên nhân lỗi.
   - Đoạn mã Java hoàn chỉnh sau khi sửa.
```

---

# Phản hồi của AI

## Giải thích nguyên nhân lỗi

Lỗi `NullPointerException` xảy ra vì thuộc tính `users` chỉ được khai báo nhưng chưa được khởi tạo. Theo mặc định, biến kiểu tham chiếu trong Java sẽ có giá trị `null`. Khi phương thức `addUser()` được gọi, câu lệnh `users.add(user)` cố gắng gọi phương thức `add()` trên một đối tượng `null`, dẫn đến `NullPointerException`.

Dựa vào Stack Trace:

```text
Exception in thread "main" java.lang.NullPointerException:
Cannot invoke "java.util.List.add(Object)"
because "this.users" is null
```

Có thể xác định nguyên nhân gốc rễ (Root Cause) là biến `users` chưa được khởi tạo trước khi sử dụng.

Cách sửa an toàn nhất là khởi tạo danh sách bằng `ArrayList` trong constructor hoặc ngay tại thời điểm khai báo thuộc tính. Cách này vẫn giữ thuộc tính `users` ở phạm vi `private`, đảm bảo nguyên tắc đóng gói (Encapsulation) của lập trình hướng đối tượng.

---

## Mã nguồn Java sau khi sửa

```java
import java.util.ArrayList;
import java.util.List;

public class UserManager {

    private final List<String> users;

    public UserManager() {
        this.users = new ArrayList<>();
    }

    public void addUser(String user) {
        users.add(user);
    }

    public List<String> getUsers() {
        return new ArrayList<>(users);
    }
}
```
