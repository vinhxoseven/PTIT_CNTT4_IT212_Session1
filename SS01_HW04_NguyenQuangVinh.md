# BÀI 4: Phân tích & Lựa chọn (Tối ưu hóa hiệu năng)

## Mã nguồn chưa tối ưu

```java
import java.util.List;

public class NumberFinder {
    public static boolean hasLargeNumber(List<Integer> numbers) {
        for (int i = 0; i < numbers.size(); i++) {
            if (numbers.get(i) > 100) {
                return true;
            }
        }
        return false;
    }
}
```

## Đáp án: **Prompt 2**

> "Hãy chuyển đổi hàm Java duyệt mảng bằng vòng lặp for dưới đây sang sử dụng Java Stream API để code ngắn gọn và dễ bảo trì hơn. Giải thích lý do tối ưu."

## Lý do chọn Prompt 2

Prompt 2 đáp ứng đầy đủ tiêu chuẩn thiết kế prompt theo Lesson 2 — có **mục tiêu rõ ràng** (chuyển sang Java Stream API), **ràng buộc cụ thể** (code ngắn gọn, dễ bảo trì), và **yêu cầu đầu ra bổ sung** (giải thích lý do tối ưu). Nhờ đó, AI hiểu chính xác cần làm gì và trả về kết quả đúng hướng, tập trung vào đúng kỹ thuật tối ưu mà người dùng mong muốn.

## Lý do Prompt 1 chưa tốt

Prompt 1 — *"Tối ưu hóa code Java này giúp tôi chạy nhanh hơn"* — mắc hai vấn đề chính:

1. **Thiếu mục tiêu cụ thể:** "Chạy nhanh hơn" là yêu cầu mơ hồ, không chỉ rõ cần tối ưu theo hướng nào (giảm độ phức tạp thuật toán, dùng Stream API, dùng parallel processing, hay cách khác). AI có thể trả về nhiều phương án không liên quan đến nhu cầu thực tế.

2. **Thiếu ràng buộc và ngữ cảnh:** Prompt không đề cập đến mục đích thực sự là làm code *ngắn gọn và dễ bảo trì hơn*. Thực tế, hàm này đã có độ phức tạp O(n) tối ưu về mặt hiệu năng — vấn đề cần giải quyết là về *phong cách code* (code style), không phải tốc độ chạy.
