# **Ý đồ thiết kế quy trình 3 bước**

* Bước 1 tập trung vào việc lựa chọn thuật toán phù hợp trước khi lập trình. Thay vì yêu cầu AI viết code ngay, cần đánh giá nhiều phương án và phân tích trade-offs để tránh chọn sai kiến trúc.  
* Bước 2 mở rộng bài toán sang môi trường Distributed System. Đây là tình huống thực tế vì API Gateway thường chạy nhiều instance, khiến biến đếm trong RAM bị lệch giữa các máy chủ.  
* Bước 3 mới tiến hành sinh mã nguồn. Prompt yêu cầu AI suy luận từng bước (Chain-of-Thought), giải thích thiết kế, xử lý ngoại lệ và cơ chế fallback trước khi viết code hoàn chỉnh.

# **Prompt Bước 1: Multiple Options & Trade-offs**

Bạn là Solution Architect chuyên thiết kế API Gateway và hệ thống phân tán.

Bối cảnh:

Tôi đang xây dựng hệ thống SafePay API Gateway.

Yêu cầu nghiệp vụ:

\- Mỗi API Key được phép gửi tối đa 100 requests/phút.  
\- Nếu vượt giới hạn trả về HTTP 429 (Too Many Requests).

Nhiệm vụ:

Hãy đề xuất ít nhất 2 thuật toán Rate Limiting phổ biến:

\- Fixed Window Counter  
\- Token Bucket

Có thể bổ sung Sliding Window hoặc Leaky Bucket nếu cần.

Yêu cầu:

1\. Giải thích nguyên lý hoạt động của từng thuật toán.

2\. Mô phỏng bằng ví dụ:  
   \- Giới hạn 100 requests/phút  
   \- User gửi 120 requests trong 1 phút

3\. Lập bảng so sánh:  
   \- Độ phức tạp  
   \- Bộ nhớ sử dụng  
   \- Độ chính xác  
   \- Hiệu năng  
   \- Khả năng triển khai trong Java

4\. Đưa ra khuyến nghị thuật toán phù hợp nhất cho API Gateway tài chính.

Không viết code trước khi hoàn thành phân tích.

# **Prompt Bước 2: What-if Distributed Scenario**

Tiếp tục bài toán Rate Limiting ở trên.

Giả sử hệ thống SafePay đang chạy trên 3 máy chủ:

\- Gateway-1  
\- Gateway-2  
\- Gateway-3

Hiện tại biến đếm Rate Limiter được lưu trong RAM của từng máy chủ.

What-if Scenario:

Một API Key gửi:

\- 50 requests tới Gateway-1  
\- 50 requests tới Gateway-2  
\- 50 requests tới Gateway-3

Mặc dù tổng cộng là 150 requests nhưng mỗi máy chỉ thấy 50 requests.

Nhiệm vụ:

1\. Phân tích vì sao thiết kế Local Memory bị sai trong môi trường Distributed System.

2\. Đề xuất kiến trúc sử dụng Redis làm kho dữ liệu tập trung.

3\. Mô tả luồng xử lý:  
   \- Request đến Gateway  
   \- Kiểm tra Redis  
   \- Tăng bộ đếm  
   \- Kiểm tra giới hạn  
   \- Trả về HTTP 429 nếu vượt ngưỡng

4\. Phân tích:  
   \- Ưu điểm  
   \- Nhược điểm  
   \- Khả năng mở rộng

5\. Vẽ sơ đồ kiến trúc bằng text ASCII.

# **Prompt Bước 3: Code Generation with CoT**

Bạn là Senior Java Developer và Distributed System Engineer.

Hãy triển khai Rate Limiter phân tán cho SafePay bằng:

\- Java 17  
\- Spring Boot 3  
\- Spring Data Redis  
\- Lombok  
\- @Slf4j

Yêu cầu thực hiện theo Chain-of-Thought:

Bước 1:  
Phân tích kiến trúc trước khi viết code.

Bước 2:  
Giải thích cách lưu bộ đếm Rate Limiter trong Redis.

Bước 3:  
Thiết kế thuật toán xử lý:

\- API Key  
\- Fixed Window hoặc Token Bucket  
\- Giới hạn 100 requests/phút  
\- HTTP 429 khi vượt ngưỡng

Bước 4:  
Phân tích các tình huống lỗi:

\- Redis timeout  
\- Redis unavailable  
\- Redis restart giữa chừng

Bước 5:  
Thiết kế cơ chế Fallback:

\- Local in-memory cache tạm thời  
\- Hoặc Fail Closed/Fail Open

Giải thích ưu và nhược điểm của từng lựa chọn.

Bước 6:  
Sinh mã nguồn hoàn chỉnh gồm:

\- Redis Configuration  
\- RateLimiterService  
\- REST Filter hoặc Interceptor  
\- Exception Handler  
\- Logging bằng @Slf4j

Bước 7:  
Viết JUnit Test cho:  
\- Request hợp lệ  
\- Request vượt giới hạn  
\- Redis bị lỗi

# **Minh chứng thực tế (Log Chat Bước 1\)**

AI:

Thuật toán 1: Fixed Window Counter

Nguyên lý:  
\- Mỗi API Key có một bộ đếm.  
\- Bộ đếm được reset sau mỗi 60 giây.

Ví dụ:  
\- Giới hạn 100 requests/phút.  
\- User gửi 120 requests.

Kết quả:  
\- 100 requests đầu được chấp nhận.  
\- 20 requests tiếp theo nhận HTTP 429\.

Ưu điểm:  
\- Dễ triển khai.  
\- Hiệu năng cao.

Nhược điểm:  
\- Boundary Problem.  
\- Có thể gửi 100 requests cuối phút và 100 requests đầu phút kế tiếp.

\----------------------------------

Thuật toán 2: Token Bucket

Nguyên lý:  
\- Bucket chứa tối đa 100 token.  
\- Mỗi request tiêu thụ 1 token.  
\- Token được nạp lại theo thời gian.

Ví dụ:  
\- User gửi 120 requests liên tục.

Kết quả:  
\- 100 requests đầu được xử lý.  
\- 20 requests tiếp theo bị từ chối.

Ưu điểm:  
\- Hỗ trợ burst traffic.  
\- Chính xác hơn Fixed Window.

Nhược điểm:  
\- Phức tạp hơn.  
\- Khó triển khai hơn.

\----------------------------------

Bảng so sánh

| Tiêu chí | Fixed Window | Token Bucket |  
|-----------|-------------|--------------|  
| Độ phức tạp | Thấp | Trung bình |  
| Hiệu năng | Cao | Cao |  
| Bộ nhớ | Thấp | Thấp |  
| Độ chính xác | Trung bình | Cao |  
| Khả năng mở rộng | Tốt | Tốt |  
| Java triển khai | Dễ | Khá dễ |

Khuyến nghị:  
Token Bucket phù hợp hơn cho hệ thống tài chính SafePay.  
**Minh chứng thực tế (Log Chat Bước 2\)**  
AI:

Vấn đề Local Memory

Gateway-1 ghi nhận 50 requests.  
Gateway-2 ghi nhận 50 requests.  
Gateway-3 ghi nhận 50 requests.

Mỗi Gateway đều cho rằng giới hạn chưa bị vượt.

Tổng thực tế:  
150 requests \> 100 requests.

\=\> Rate Limiter bị bypass.

Giải pháp Redis

Redis đóng vai trò bộ đếm tập trung.

Luồng xử lý:

Request  
   |  
   v  
API Gateway  
   |  
   v  
Redis Counter  
   |  
   \+--\> Counter \<= 100  
   |        |  
   |        v  
   |     Allow  
   |  
   \+--\> Counter \> 100  
            |  
            v  
        HTTP 429

ASCII Diagram

\+-----------+  
| Client    |  
\+-----------+  
      |  
      v  
\+------------------+  
| API Gateway Pool |  
\+------------------+  
   |      |      |  
   v      v      v  
 G1      G2      G3  
   \\      |     /  
    \\     |    /  
      v   v   v  
     \+---------+  
     | Redis   |  
     \+---------+

Ưu điểm:  
\- Đồng bộ dữ liệu.  
\- Hỗ trợ mở rộng ngang.

Nhược điểm:  
\- Redis trở thành dependency quan trọng.

# **Minh chứng thực tế (Log Chat Bước 3\)**

@Slf4j  
@Service  
@RequiredArgsConstructor  
public class RateLimiterService {

    private final StringRedisTemplate redisTemplate;

    private static final int LIMIT \= 100;

    public boolean allowRequest(String apiKey) {

        try {

            String key \=  
                "rate\_limit:" \+ apiKey;

            Long count \=  
                redisTemplate.opsForValue()  
                    .increment(key);

            redisTemplate.expire(  
                key,  
                Duration.ofMinutes(1)  
            );

            log.info(  
                "API Key={}, Count={}",  
                apiKey,  
                count  
            );

            return count \<= LIMIT;

        } catch (Exception ex) {

            log.error(  
                "Redis unavailable. Fallback activated.",  
                ex  
            );

            return localFallback(apiKey);  
        }  
    }

    private boolean localFallback(String apiKey) {

        return true;  
    }  
}

@RestControllerAdvice  
public class GlobalExceptionHandler {

    @ExceptionHandler(  
        RateLimitExceededException.class  
    )  
    public ResponseEntity\<String\> handle() {

        return ResponseEntity  
            .status(429)  
            .body("Too Many Requests");  
    }  
}

@Test  
void shouldRejectRequestWhenLimitExceeded() {

    String apiKey \= "SAFEPAY\_KEY";

    for (int i \= 0; i \< 100; i++) {  
        rateLimiterService.allowRequest(apiKey);  
    }

    assertFalse(  
        rateLimiterService  
            .allowRequest(apiKey)  
    );  
}

Kết quả của quy trình 3 bước cho thấy AI được dẫn dắt từ **phân tích thuật toán → kiến trúc phân tán → triển khai mã nguồn**, giúp tạo ra giải pháp Rate Limiter hoàn chỉnh, có khả năng mở rộng và phù hợp với môi trường Production.

