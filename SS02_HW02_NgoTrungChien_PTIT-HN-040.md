# BÀI 2: Tối ưu Prompt (Bảo mật thông tin nhạy cảm)

## 1. Prompt sau khi tối ưu

Hãy viết cho tôi lớp `VNPayPaymentService` bằng Java để thực hiện thanh toán trực tuyến qua VNPay.

Yêu cầu:

- Không được hardcode API Key, Secret Key hoặc bất kỳ thông tin nhạy cảm nào trong mã nguồn.
- Sử dụng biến môi trường (Environment Variable) để lấy khóa bí mật thông qua `System.getenv("VNPAY_HASH_SECRET")`.
- Nếu biến môi trường không tồn tại, có giá trị `null` hoặc rỗng thì phải ném ra ngoại lệ `IllegalStateException` với thông báo rõ ràng.
- Viết mã nguồn theo nguyên tắc bảo mật tốt nhất.
- Tạo phương thức `getHashSecret()` để lấy khóa bí mật từ biến môi trường.
- Tạo phương thức `createPayment()` minh họa việc sử dụng khóa bí mật trong quá trình xử lý thanh toán.
- Bổ sung chú thích để giải thích các bước quan trọng.

---

## 2. Mã nguồn Java an toàn do AI sinh ra

```java
public class VNPayPaymentService {

    /**
     * Lấy Secret Key từ biến môi trường.
     */
    private String getHashSecret() {
        String hashSecret = System.getenv("VNPAY_HASH_SECRET");

        if (hashSecret == null || hashSecret.trim().isEmpty()) {
            throw new IllegalStateException(
                "Biến môi trường VNPAY_HASH_SECRET chưa được cấu hình."
            );
        }

        return hashSecret;
    }

    /**
     * Tạo yêu cầu thanh toán VNPay.
     */
    public void createPayment() {

        // Lấy khóa bí mật từ môi trường
        String hashSecret = getHashSecret();

        // Ví dụ sử dụng khóa bí mật
        System.out.println("Đang tạo giao dịch VNPay...");

        // TODO:
        // 1. Tạo dữ liệu thanh toán
        // 2. Ký dữ liệu bằng hashSecret
        // 3. Gửi request tới VNPay
        // 4. Xử lý phản hồi

        System.out.println("Thanh toán được xử lý thành công.");
    }

    public static void main(String[] args) {

        VNPayPaymentService service = new VNPayPaymentService();

        try {
            service.createPayment();
        } catch (IllegalStateException e) {
            System.err.println("Lỗi cấu hình: " + e.getMessage());
        }
    }
}
```

## Kết luận

Prompt đã được tối ưu theo nguyên tắc bảo mật bằng cách không gửi API Key thật cho AI. Thay vào đó, khóa bí mật được lấy từ biến môi trường thông qua `System.getenv()`, đồng thời có cơ chế kiểm tra và ném ngoại lệ khi cấu hình bị thiếu để đảm bảo an toàn khi vận hành hệ thống.
