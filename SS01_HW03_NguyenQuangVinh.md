# BÀI 3: Đọc hiểu & Dò lỗi qua Prompt (AI Verification)

## Mã nguồn lỗi ban đầu

```java
public class TaxCalculator {
    public static double calculateVAT(double amount) {
        return amount * 0.1;
    }
}
```

## Prompt mới do sinh viên thiết kế

> "Đoạn code Java dưới đây là hàm tính thuế VAT 10% cho hóa đơn sản phẩm. Tuy nhiên, hàm hiện tại không xử lý trường hợp giá trị hóa đơn đầu vào `amount` là số âm hoặc bằng 0 — đây là lỗi logic nghiệp vụ nghiêm trọng vì không thể tính thuế trên hóa đơn có giá trị không hợp lệ. Hãy chỉ ra lỗi logic này và sửa lại code Java để chặn trường hợp `amount <= 0`, đồng thời ném ra ngoại lệ (`IllegalArgumentException`) kèm thông báo lỗi rõ ràng."
>
> ```java
> public class TaxCalculator {
>     public static double calculateVAT(double amount) {
>         return amount * 0.1;
>     }
> }
> ```

## Phản hồi từ AI sau khi chạy thử prompt

```text
**Lỗi logic được phát hiện:**

Hàm `calculateVAT` hiện tại chấp nhận mọi giá trị `amount`, kể cả số âm và số 0. 
Điều này dẫn đến:
- Nếu amount = -500 → trả về -50.0 (thuế VAT âm — vô nghĩa về mặt nghiệp vụ).
- Nếu amount = 0 → trả về 0.0 (tính thuế trên hóa đơn trống — không hợp lệ).

**Code Java đã sửa:**
```

```java
public class TaxCalculator {
    public static double calculateVAT(double amount) {
        if (amount <= 0) {
            throw new IllegalArgumentException(
                "Giá trị hóa đơn phải lớn hơn 0. Giá trị nhận được: " + amount
            );
        }
        return amount * 0.1;
    }
}
```

```text
**Giải thích thay đổi:**

- Thêm kiểm tra điều kiện `if (amount <= 0)` ngay đầu hàm.
- Nếu amount <= 0, ném ngoại lệ `IllegalArgumentException` kèm thông báo lỗi 
  rõ ràng, giúp người gọi hàm biết chính xác lý do lỗi.
- Nếu amount > 0 (hợp lệ), hàm tiếp tục tính thuế VAT 10% như bình thường.
- Cách xử lý này tuân thủ nguyên tắc "fail fast" — phát hiện và báo lỗi sớm 
  thay vì trả về kết quả sai.
```
