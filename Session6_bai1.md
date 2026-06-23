1. Phân tích bối cảnh và lý do cần thiết kế Prompt đa chiều

Trong hệ thống thương mại điện tử SpeedyCart, giỏ hàng (Shopping Cart) là thành phần có tần suất truy cập cực lớn. Mỗi thao tác thêm, xóa hoặc cập nhật số lượng sản phẩm đều tạo ra các yêu cầu đọc/ghi liên tục.

Nếu toàn bộ dữ liệu giỏ hàng được ghi trực tiếp xuống SQL Database thì sẽ phát sinh:

Tăng tải cho Database Server.
Gia tăng độ trễ phản hồi.
Dễ xảy ra nghẽn cổ chai (Bottleneck).
Khó mở rộng khi số lượng người dùng tăng cao.

Do đó cần thiết kế một Prompt đa chiều nhằm buộc AI:

Đề xuất nhiều phương án công nghệ khác nhau.
Phân tích ưu nhược điểm (Trade-offs).
Xem xét các tình huống sự cố thực tế (What-if Scenario).
Đưa ra giải pháp đảm bảo dữ liệu.
Sinh mã nguồn triển khai thực tế bằng Java Spring Boot.

Điều này giúp kết quả AI không chỉ dừng ở mức lý thuyết mà còn có giá trị ứng dụng thực tiễn.

2. Prompt tối ưu được thiết kế

Bạn là một Chuyên gia Kiến trúc Hệ thống (Senior System Architect) với hơn 15 năm kinh nghiệm thiết kế hệ thống thương mại điện tử quy mô lớn.

Bối cảnh

Hệ thống SpeedyCart đang gặp vấn đề hiệu năng ở chức năng Shopping Cart.

Hiện tại dữ liệu giỏ hàng được lưu trực tiếp vào SQL Database. Do số lượng thao tác thêm/xóa/cập nhật sản phẩm rất lớn nên Database trở thành nút thắt cổ chai, làm tăng độ trễ toàn hệ thống.

Nhiệm vụ

Hãy phân tích và đề xuất giải pháp lưu trữ tối ưu cho dữ liệu giỏ hàng tạm thời.

Yêu cầu 1 – Multiple Options

Đề xuất tối thiểu 3 phương án lưu trữ:

SQL Database
Redis In-Memory Cache
Client-side Session/Cookie

Có thể bổ sung thêm phương án khác nếu phù hợp.

Yêu cầu 2 – Trade-offs

Lập bảng so sánh chi tiết các phương án theo các tiêu chí:

Tốc độ đọc
Tốc độ ghi
Tính đồng nhất dữ liệu
Khả năng chịu lỗi
Nguy cơ mất dữ liệu
Khả năng mở rộng
Độ phức tạp triển khai
Chi phí vận hành

Sau bảng, hãy kết luận phương án nào phù hợp nhất cho SpeedyCart.

Yêu cầu 3 – What-if Scenario

Phân tích tình huống:

"Cụm Redis Cluster đột ngột bị crash hoặc mất điện."

Giải thích:

Điều gì xảy ra với dữ liệu giỏ hàng?
Rủi ro nào xuất hiện?
Redis Persistence (RDB và AOF) hoạt động như thế nào?
Ưu và nhược điểm của RDB.
Ưu và nhược điểm của AOF.
Nên kết hợp RDB + AOF như thế nào?

Đề xuất kiến trúc chống mất dữ liệu bằng:

Redis Cluster
Redis Persistence
Fallback lưu xuống SQL Database
Cơ chế khôi phục dữ liệu sau sự cố
Yêu cầu 4 – Architecture Recommendation

Vẽ sơ đồ kiến trúc bằng ASCII Diagram thể hiện:

Client
→ Application Server
→ Redis
→ SQL Database

và mô tả luồng dữ liệu.

Yêu cầu 5 – Implementation

Cung cấp mã nguồn Java Spring Boot hoàn chỉnh:

Maven Dependency Redis
application.yml
RedisConfig.java
Bean RedisTemplate<String,Object>
Serializer JSON
Connection Factory
Các cấu hình an toàn được khuyến nghị
Định dạng đầu ra
Executive Summary
Bảng so sánh công nghệ
Phân tích What-if Scenario
Kiến trúc đề xuất
Source code Java Spring Boot
Kết luận cuối cùng

Trình bày rõ ràng bằng Markdown.

3. Minh chứng chạy thực tế (Ví dụ phản hồi AI)
Executive Summary

Đối với dữ liệu Shopping Cart có tần suất đọc/ghi rất lớn, Redis là lựa chọn phù hợp nhất nhờ khả năng xử lý dữ liệu trong bộ nhớ với độ trễ chỉ vài mili giây. Tuy nhiên Redis cần được cấu hình Persistence và cơ chế Fallback để tránh mất dữ liệu khi xảy ra sự cố.

Bảng so sánh công nghệ
Tiêu chí	SQL Database	Redis Cache	Session/Cookie
Tốc độ đọc	Trung bình	Rất nhanh	Rất nhanh
Tốc độ ghi	Trung bình	Rất nhanh	Rất nhanh
Đồng nhất dữ liệu	Cao	Trung bình	Thấp
Chịu lỗi	Cao	Trung bình	Phụ thuộc client
Nguy cơ mất dữ liệu	Thấp	Trung bình	Cao
Mở rộng	Trung bình	Cao	Cao
Độ phức tạp	Thấp	Trung bình	Thấp
Chi phí vận hành	Trung bình	Trung bình	Thấp
Kết luận

Mô hình tối ưu:

Redis + SQL Database Backup

Trong đó:

Redis xử lý toàn bộ thao tác realtime.
SQL lưu dữ liệu dự phòng.
Đảm bảo tốc độ và độ an toàn dữ liệu.
What-if Scenario
Tình huống

Redis Cluster bị crash hoặc mất điện.

Hậu quả

Nếu Redis chỉ chạy trong RAM:

Toàn bộ dữ liệu Shopping Cart bị mất.
Người dùng phải thêm sản phẩm lại.
Trải nghiệm khách hàng giảm mạnh.
Redis RDB

RDB tạo Snapshot dữ liệu định kỳ.

Ví dụ:

save 900 1
save 300 10
save 60 10000

Ưu điểm:

Khôi phục nhanh.
File nhỏ.

Nhược điểm:

Có thể mất dữ liệu từ lần snapshot gần nhất đến lúc crash.
Redis AOF

AOF ghi lại mọi lệnh thay đổi dữ liệu.

appendonly yes
appendfsync everysec

Ưu điểm:

Mất dữ liệu rất ít.
Khôi phục chính xác hơn.

Nhược điểm:

File lớn hơn.
Tốn I/O hơn.
Khuyến nghị

Kết hợp:

RDB + AOF

để vừa khôi phục nhanh vừa giảm mất dữ liệu.

Fallback SQL

Khi cập nhật giỏ hàng:

Update Redis
      ↓
Ghi bất đồng bộ xuống SQL

Nếu Redis crash:

Khôi phục từ SQL
→ Nạp lại Redis
Kiến trúc đề xuất
+------------+
|   Client   |
+------------+
      |
      v
+------------------+
| Spring Boot API  |
+------------------+
      |
      +------------------+
      |                  |
      v                  v
+-----------+      +------------+
|   Redis   |      | SQL Server |
+-----------+      +------------+
      |
      v
Shopping Cart
Luồng xử lý
Người dùng thêm sản phẩm.
API ghi vào Redis.
Ghi bất đồng bộ xuống SQL.
Khi Redis mất dữ liệu:
Đọc từ SQL.
Khôi phục Redis.
Người dùng tiếp tục sử dụng bình thường.
Maven Dependency
<dependency>
    <groupId>org.springframework.boot</groupId>
    <artifactId>spring-boot-starter-data-redis</artifactId>
</dependency>
application.yml
spring:
  data:
    redis:
      host: localhost
      port: 6379
      timeout: 5000
      password: yourPassword
RedisConfig.java
@Configuration
public class RedisConfig {

    @Bean
    public RedisConnectionFactory redisConnectionFactory() {

        RedisStandaloneConfiguration config =
                new RedisStandaloneConfiguration();

        config.setHostName("localhost");
        config.setPort(6379);
        config.setPassword("yourPassword");

        return new LettuceConnectionFactory(config);
    }

    @Bean
    public RedisTemplate<String, Object> redisTemplate(
            RedisConnectionFactory connectionFactory) {

        RedisTemplate<String, Object> template =
                new RedisTemplate<>();

        template.setConnectionFactory(connectionFactory);

        GenericJackson2JsonRedisSerializer serializer =
                new GenericJackson2JsonRedisSerializer();

        template.setKeySerializer(
                new StringRedisSerializer());

        template.setValueSerializer(serializer);

        template.setHashKeySerializer(
                new StringRedisSerializer());

        template.setHashValueSerializer(serializer);

        template.afterPropertiesSet();

        return template;
    }
}
Ví dụ Service sử dụng Redis
@Service
@RequiredArgsConstructor
public class CartService {

    private final RedisTemplate<String, Object> redisTemplate;

    public void saveCart(String userId, Object cart) {

        redisTemplate.opsForValue()
                .set("cart:" + userId,
                     cart,
                     Duration.ofHours(24));
    }

    public Object getCart(String userId) {

        return redisTemplate.opsForValue()
                .get("cart:" + userId);
    }
}