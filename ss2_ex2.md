Hãy viết một lớp Java tên `VNPayPaymentService` để thực hiện chức năng tạo yêu cầu thanh toán trực tuyến qua VNPay.

Yêu cầu bắt buộc về bảo mật:

1. Tuyệt đối không hardcode API Key, Secret Key, Access Token hoặc bất kỳ thông tin nhạy cảm nào trong mã nguồn.
2. Khóa bí mật VNPay phải được đọc từ biến môi trường bằng `System.getenv()`.
3. Sử dụng biến môi trường có tên `VNPAY_HASH_SECRET`.
4. Khi khởi tạo service, phải kiểm tra giá trị của biến môi trường:

    * Nếu biến môi trường không tồn tại (`null`) hoặc rỗng (`blank`) thì phải ném ra ngoại lệ `IllegalStateException` với thông báo rõ ràng.
5. Mã nguồn phải tuân thủ nguyên tắc bảo mật và sẵn sàng triển khai trong môi trường thực tế.
6. Tạo đầy đủ constructor, phương thức lấy secret key và phương thức tạo URL thanh toán mẫu.
7. Viết mã nguồn Java hoàn chỉnh, có chú thích giải thích các phần quan trọng.


package com.example.payment.vnpay;

import java.net.URLEncoder;
import java.nio.charset.StandardCharsets;

public class VNPayPaymentService {

    /**
     * URL Sandbox của VNPay
     * Có thể chuyển sang biến môi trường nếu triển khai production.
     */
    private static final String VNP_URL =
            "https://sandbox.vnpayment.vn/paymentv2/vpcpay.html";

    /**
     * Secret key được nạp từ Environment Variable.
     * Không hardcode thông tin nhạy cảm trong mã nguồn.
     */
    private final String hashSecret;

    public VNPayPaymentService() {
        this.hashSecret = loadSecretKey();
    }

    /**
     * Đọc Secret Key từ Environment Variable.
     * Ném ngoại lệ nếu biến môi trường không tồn tại hoặc rỗng.
     */
    private String loadSecretKey() {
        String secret = System.getenv("VNPAY_HASH_SECRET");

        if (secret == null || secret.isBlank()) {
            throw new IllegalStateException(
                    "Environment variable VNPAY_HASH_SECRET is missing or empty."
            );
        }

        return secret;
    }

    /**
     * Trả về secret key đã được nạp.
     */
    public String getHashSecret() {
        return hashSecret;
    }

    /**
     * Tạo URL thanh toán VNPay mẫu.
     *
     * @param txnRef    Mã giao dịch
     * @param amount    Số tiền
     * @param orderInfo Nội dung thanh toán
     * @return URL thanh toán
     */
    public String createPaymentUrl(
            String txnRef,
            long amount,
            String orderInfo
    ) {

        String encodedInfo =
                URLEncoder.encode(orderInfo, StandardCharsets.UTF_8);

        return VNP_URL
                + "?vnp_TxnRef=" + txnRef
                + "&vnp_Amount=" + amount
                + "&vnp_OrderInfo=" + encodedInfo;
    }

    /**
     * Ví dụ sử dụng.
     */
    public static void main(String[] args) {

        VNPayPaymentService service =
                new VNPayPaymentService();

        String paymentUrl = service.createPaymentUrl(
                "ORDER001",
                100000,
                "Thanh toan don hang ORDER001"
        );

        System.out.println("Payment URL:");
        System.out.println(paymentUrl);
    }
}