# BÀI 2: Tối ưu Prompt (Giải nghĩa logic code Java)

## Mã nguồn mẫu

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

## Prompt thô ban đầu

> "giải thích code này cho tôi"

## Prompt sau khi tối ưu

> "Hãy giải thích ngắn gọn hàm `checkLevel` trong đoạn code Java sau: liệt kê từng điều kiện rẽ nhánh (`if`, `else`/default), giá trị đầu vào `points` tương ứng với mỗi nhánh, và ý nghĩa nghiệp vụ của từng giá trị trả về (`"VIP"`, `"Standard"`)."

## Phản hồi từ AI sau khi chạy thử prompt đã tối ưu

```text
Hàm checkLevel(int points) nhận vào một tham số points (điểm tích lũy của khách hàng) 
và trả về hạng thành viên dưới dạng chuỗi String. Logic rẽ nhánh như sau:

1. Nhánh if (points >= 1000):
   - Điều kiện: Điểm tích lũy từ 1000 trở lên.
   - Giá trị trả về: "VIP".
   - Ý nghĩa nghiệp vụ: Khách hàng có điểm tích lũy đủ cao (≥ 1000) được xếp hạng 
     thành viên VIP — hạng ưu tiên, thường đi kèm các quyền lợi đặc biệt.

2. Nhánh default (không vào if):
   - Điều kiện: Điểm tích lũy dưới 1000 (points < 1000).
   - Giá trị trả về: "Standard".
   - Ý nghĩa nghiệp vụ: Khách hàng chưa đạt ngưỡng điểm VIP sẽ được xếp hạng 
     Standard — hạng thành viên thường, chưa có quyền lợi ưu tiên.

Tóm lại, hàm này phân loại khách hàng thành 2 hạng dựa trên ngưỡng 1000 điểm: 
đạt từ 1000 điểm trở lên là VIP, dưới 1000 là Standard.
```
