# BÀI 2: Tối ưu Prompt (Giải nghĩa logic code Java)

## Mã nguồn được cung cấp

```java
public class MemberCheck {
    public static String checkLevel(int points) {
        if (points >= 1000) {
            return "VIP";
        }
        return "Standard";
    }
}
```

---

## Prompt sau khi tối ưu

```text
Hãy giải thích ngắn gọn logic của hàm Java trên. Nêu rõ điều kiện rẽ nhánh, giá trị trả về trong từng trường hợp và ý nghĩa nghiệp vụ của các mức thành viên.
```

---

## Phản hồi của AI

```text
Hàm checkLevel(int points) dùng để xác định hạng thành viên dựa trên số điểm tích lũy.

- Nếu points lớn hơn hoặc bằng 1000 thì điều kiện trong câu lệnh if đúng và hàm trả về "VIP".
- Nếu points nhỏ hơn 1000 thì điều kiện sai và hàm trả về "Standard".

Về mặt nghiệp vụ, khách hàng có từ 1000 điểm trở lên được xếp hạng VIP, còn khách hàng dưới 1000 điểm được xếp hạng Standard.
```

---

## Nhận xét

Prompt đã được tối ưu bằng cách yêu cầu AI tập trung vào điều kiện rẽ nhánh, giá trị trả về và ý nghĩa nghiệp vụ. Nhờ đó phản hồi ngắn gọn, đúng trọng tâm và dễ hiểu hơn so với prompt ban đầu.