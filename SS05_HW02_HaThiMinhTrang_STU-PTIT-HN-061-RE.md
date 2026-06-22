### 1. Nội dung Prompt sau khi tối ưu (Áp dụng cấu trúc 5 thành phần & 3 kỹ thuật nâng cao)

```text
Vai trò: Hãy đóng vai trò là một Kiến trúc sư Hệ thống (System Architect) chuyên về các hệ thống phân tán cường độ cao sử dụng hệ sinh thái Java/Spring Boot.

Ngữ cảnh: Hệ thống của chúng tôi là một ứng dụng FinTech/E-commerce với tập người dùng lớn. Chúng tôi cần xây dựng một dịch vụ gửi thông báo (Notification Service) đa kênh qua Email và SMS cho khoảng 1 triệu người dùng khi có sự kiện khuyến mãi lớn diễn ra. Nếu xử lý đồng bộ (Synchronous), hệ thống sẽ lập tức bị nghẽn (Timeout) hoặc sập kết nối. Chúng tôi bắt buộc phải chuyển sang kiến trúc xử lý bất đồng bộ (Asynchronous processing).

Mục tiêu & Quy trình thực hiện:
1. (Multiple Options): Hãy đề xuất ít nhất 3 phương án kiến trúc khác nhau trong Java/Spring Boot để giải quyết bài toán xử lý bất đồng bộ này (Ví dụ: sử dụng bộ nhớ cục bộ, sử dụng hệ thống hàng đợi tin nhắn chuyên dụng, hoặc cơ chế chạy ngầm định kỳ).
2. (Trade-offs Analysis): Hãy lập một bảng so sánh chi tiết giữa 3 phương án này dựa trên các tiêu chí: Độ phức tạp khi triển khai, Khả năng chịu tải (Scalability), Nguy cơ mất mát dữ liệu (Data Loss) khi sập nguồn, và Mức độ tiêu thụ tài nguyên máy chủ.
3. (Phân tích giả định - What-if Scenario): Chuyện gì sẽ xảy ra (What-if) với từng phương án trên nếu có một kịch bản khắc nghiệt xảy ra: Hệ thống kích hoạt gửi thông báo đồng loạt cho 1 triệu người dùng chỉ trong vòng 1 giây, hoặc nhà mạng SMS/Email API đột ngột chặn/ngắt kết nối trong 30 phút? Đề xuất giải pháp khắc phục bằng cấu trúc hoặc mã nguồn Java tương ứng.

Định dạng đầu ra: Câu trả lời bằng tiếng Việt, phân chia cấu trúc rõ ràng bằng bảng biểu và cung cấp khối mã nguồn Java minh họa cấu trúc tối ưu nhất.
```

---

### 2. [MINH CHỨNG]

#### Phương án đề xuất từ System Architect (AI Phản hồi):

##### 1. Đề xuất 3 phương án kiến trúc (Multiple Options)

- **Phương án 1: Sử dụng `@Async` kết hợp ThreadPoolTaskExecutor (Cục bộ trong bộ nhớ)** - Tận dụng bộ nhớ RAM của chính ứng dụng Spring Boot để đẩy tác vụ vào hàng đợi nội bộ (`LinkedBlockingQueue`).
- **Phương án 2: Sử dụng Message Queue độc lập (Apache Kafka hoặc RabbitMQ)** - Đẩy toàn bộ yêu cầu thông báo thành các bản tin sự kiện vào hàng đợi phân tán, các Worker Java sẽ tiêu thụ (Consume) dữ liệu tuần tự.
- **Phương án 3: Sử dụng Database Staging Table kết hợp Spring Batch / Scheduler** - Ghi tạm trạng thái thông báo vào một bảng trung gian (`notification_staging`), sau đó dùng Job chạy ngầm quét theo lô (Batch Processing) để gửi đi.

##### 2. Bảng so sánh và đánh đổi (Trade-offs Analysis)

| Tiêu chí so sánh | Phương án 1: `@Async` (In-Memory) | Phương án 2: Message Queue (Kafka/RabbitMQ) | Phương án 3: Database + Spring Batch |

| **Độ phức tạp triển khai** | Rất thấp (Chỉ cần bật `@EnableAsync`) | Cao (Phải thiết lập, vận hành cụm Cluster MQ độc lập) | Trung bình (Tạo bảng CSDL và viết cấu hình Job) |
| **Khả năng chịu tải** | Thấp (Bị giới hạn bởi dung lượng RAM vật lý của Server) | Cực kỳ cao (Hỗ trợ mở rộng theo chiều ngang vô hạn) | Trung bình đến Cao (Bị giới hạn bởi I/O IOPS của Database) |
| **Nguy cơ mất dữ liệu** | **Rất cao** (Nếu Server đột ngột sập/Restart, toàn bộ hàng đợi trong RAM sẽ mất sạch) | **Rất thấp** (Tin nhắn được lưu vết xuống đĩa cứng bền vững - Persistence) | **Không có** (Dữ liệu đã nằm an toàn trong ACID Database) |
| **Mức độ tiêu tốn RAM/CPU** | Trung bình đến Cao khi hàng đợi phình to | Thấp cho Web Server, chuyển tải trọng sang cụm MQ | Cao cho DB Server do liên tục thực hiện các lệnh đọc/ghi |

##### 3. Phân tích giả định (What-if Scenario) và Giải pháp mã nguồn

- **Kịch bản 1: 1 triệu yêu cầu đẩy vào trong 1 giây:**
  - Với **Phương án 1 (`@Async`)**: Hàng đợi RAM bị quá tải (Out of Memory - OOM Error), sập Web Server ngay lập tức.
  - Với **Phương án 3 (Database)**: DB bị khóa bảng (Table Lock), gây nghẽn toàn bộ luồng giao dịch khác.
  - Với **Phương án 2 (Kafka)**: Hoạt động hoàn hảo. Kafka hoạt động như một hồ chứa đệm, hứng trọn 1 triệu tin nhắn ổn định mà không làm ảnh hưởng tới Web API.
- **Kịch bản 2: Bên thứ ba (SMS/Email Gateway) chết trong 30 phút:**
  - Giải pháp bắt buộc là phải cấu hình cơ chế **Retry + Dead Letter Queue (DLQ)**.

Dưới đây là cấu trúc mã nguồn tối ưu chuẩn công nghiệp sử dụng **Phương án 2 (Spring Kafka)** tích hợp cơ chế tự động thử lại (Retry) và cấu hình xử lý lỗi bằng Dead Letter Topic (DLT) để chống mất mát dữ liệu khi hệ thống bên ngoài gặp sự cố:

```java
import org.apache.kafka.clients.consumer.ConsumerRecord;
import org.slf4j.Logger;
import org.slf4j.LoggerFactory;
import org.springframework.kafka.annotation.DltHandler;
import org.springframework.kafka.annotation.KafkaListener;
import org.springframework.kafka.annotation.RetryableTopic;
import org.springframework.kafka.retrytopic.TopicSuffixingStrategy;
import org.springframework.kafka.support.KafkaHeaders;
import org.springframework.messaging.handler.annotation.Header;
import org.springframework.retry.annotation.Backoff;
import org.springframework.stereotype.Service;

import java.io.Serializable;

@Service
public class NotificationConsumerService {

    private static final Logger log = LoggerFactory.getLogger(NotificationConsumerService.class);

    /**
     * Lắng nghe và tiêu thụ tin nhắn gửi thông báo bất đồng bộ từ Kafka Topic.
     * * KỸ THUẬT PHÒNG VỆ (What-if):
     * Nếu Email/SMS Gateway chết, hệ thống tự động thử lại 3 lần, mỗi lần cách nhau 5 giây
     * (thời gian giãn cách tăng dần theo hệ số multiplier). Nếu sau 3 lần vẫn lỗi,
     * tin nhắn tự động chuyển sang "Dead Letter Topic" (notification-topic-dlt) để bảo toàn dữ liệu.
     */
    @RetryableTopic(
            attempts = "3",
            backoff = @Backoff(delay = 5000, multiplier = 2.0),
            topicSuffixingStrategy = TopicSuffixingStrategy.SUFFIX_ATTEMPT_NUMBER,
            include = { Exception.class }
    )
    @KafkaListener(topics = "notification-topic", groupId = "smartcheck-notification-group")
    public void consumeNotificationEvent(NotificationEvent event, @Header(KafkaHeaders.RECEIVED_TOPIC) String topic) {
        log.info("Đang xử lý gửi thông báo bất đồng bộ từ topic: {}, Giao dịch ID: {}", topic, event.getNotificationId());

        // Giả lập gọi sang bên thứ 3 (Email/SMS API Gateway)
        boolean isSuccess = callExternalGateway(event);

        if (!isSuccess) {
            log.error("Lỗi kết nối mạng Gateway bên thứ 3 cho ID: {}. Kích hoạt cơ chế Retry!", event.getNotificationId());
            throw new RuntimeException("External Network Gateway Timeout");
        }

        log.info("Gửi thông báo thành công cho người dùng: {}", event.getUserId());
    }

    /**
     * Hàm xử lý khi tác vụ đã thất bại hoàn toàn sau tất cả các lượt thử lại (Dead Letter Queue Handler).
     * Ngăn chặn tuyệt đối việc mất mát dữ liệu 1 triệu người dùng.
     */
    @DltHandler
    public void handleDeadLetterQueue(NotificationEvent event, @Header(KafkaHeaders.RECEIVED_TOPIC) String dltTopic) {
        log.error("CRITICAL ERROR: Tin nhắn thông báo ID {} đã thất bại sau 3 lần retry. Đã đẩy vào DLQ: {}. Cần kỹ sư can thiệp thủ công!",
                event.getNotificationId(), dltTopic);
        // Tiến hành lưu vào CSDL chuyên biệt để hậu kiểm hoặc bắn alert Slack/Telegram cho đội Devops
        saveToFailedDatabase(event);
    }

    private boolean callExternalGateway(NotificationEvent event) {
        // Logic nghiệp vụ kết nối HTTP REST Client tới SendGrid/Twilio...
        return false; // Giả lập Gateway đang lỗi để kiểm thử cơ chế phục hồi hệ thống
    }

    private void saveToFailedDatabase(NotificationEvent event) {
        // Logic lưu vết báo cáo lỗi
    }

    // DTO mẫu đại diện cho sự kiện thông báo dữ liệu lớn
    public static class NotificationEvent implements Serializable {
        private String notificationId;
        private String userId;
        private String channel; // EMAIL hoặc SMS
        private String content;

        // Getters and Setters đầy đủ
        public String getNotificationId() { return notificationId; }
        public void setNotificationId(String notificationId) { this.notificationId = notificationId; }
        public String getUserId() { return userId; }
        public void setUserId(String userId) { this.userId = userId; }
        public String getChannel() { return channel; }
        public void setChannel(String channel) { this.channel = channel; }
        public String getContent() { return content; }
        public void setContent(String content) { this.content = content; }
    }
}
```
