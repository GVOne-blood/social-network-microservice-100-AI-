# Social Network Microservices

Đây là dự án mạng xã hội mini được xây dựng bằng kiến trúc microservices sử dụng Spring Boot và Spring Cloud.

## 🏗️ Kiến trúc hệ thống

### Các Microservices:

1. **Eureka Server (Port 8761)**
   - Service Discovery - Quản lý và phát hiện các service
   - Tất cả các service khác sẽ đăng ký với Eureka

2. **API Gateway (Port 8080)**
   - Điểm vào duy nhất cho tất cả request từ client
   - Routing request đến các service phù hợp
   - Authentication và Authorization

3. **Config Server (Port 8888)**
   - Quản lý cấu hình tập trung cho tất cả services

4. **User Service (Port 8081)**
   - Quản lý người dùng (đăng ký, đăng nhập, profile)
   - JWT authentication
   - Database: MySQL (social_network_users)

5. **Post Service (Port 8082)**
   - Quản lý bài viết (tạo, sửa, xóa, like, comment)
   - Database: MySQL (social_network_posts)

6. **Friend Service (Port 8083)**
   - Quản lý kết bạn (gửi lời mời, chấp nhận, hủy kết bạn)
   - Database: MySQL (social_network_friends)

7. **Notification Service (Port 8084)**
   - Quản lý thông báo
   - Sử dụng Kafka cho real-time notifications
   - Database: MySQL (social_network_notifications)

## 🛠️ Công nghệ sử dụng

- **Backend**: Java 17, Spring Boot 3.2.1
- **Microservices**: Spring Cloud 2023.0.0
- **Database**: MySQL 8.0
- **Message Broker**: Apache Kafka
- **API Documentation**: SpringDoc OpenAPI (Swagger)
- **Build Tool**: Maven 3.9.9

## 📋 Yêu cầu hệ thống

Trước khi chạy dự án, bạn cần cài đặt:

1. **Java JDK 17+** ✅ (Đã có)
2. **Maven 3.6+** ✅ (Đã có)
3. **MySQL 8.0+** ❌ (Cần cài đặt)
4. **Apache Kafka** ❌ (Cần cài đặt)
5. **IntelliJ IDEA** (Đã có)

## 🚀 Cách chạy dự án

### 1. Cài đặt MySQL
- Download và cài đặt MySQL từ: https://dev.mysql.com/downloads/installer/
- Tạo user root với password: root

### 2. Cài đặt Kafka
- Download Kafka từ: https://kafka.apache.org/downloads
- Giải nén và chạy:
  ```bash
  # Start Zookeeper
  bin/windows/zookeeper-server-start.bat config/zookeeper.properties
  
  # Start Kafka
  bin/windows/kafka-server-start.bat config/server.properties
  ```

### 3. Build toàn bộ project
```bash
mvn clean install
```

### 4. Chạy các services theo thứ tự:

1. **Eureka Server**
   ```bash
   cd eureka-server
   mvn spring-boot:run
   ```
   Truy cập: http://localhost:8761

2. **Config Server**
   ```bash
   cd config-server
   mvn spring-boot:run
   ```

3. **API Gateway**
   ```bash
   cd api-gateway
   mvn spring-boot:run
   ```

4. **User Service**
   ```bash
   cd user-service
   mvn spring-boot:run
   ```

5. **Các services khác** (Post, Friend, Notification)
   ```bash
   cd [service-name]
   mvn spring-boot:run
   ```

## 📊 Database Schema

### User Service Database
- **users**: Thông tin người dùng
  - id, username, email, password, profile info...

### Post Service Database
- **posts**: Bài viết
  - id, user_id, content, images, created_at...
- **comments**: Bình luận
- **likes**: Lượt thích

### Friend Service Database
- **friendships**: Quan hệ bạn bè
- **friend_requests**: Lời mời kết bạn

### Notification Service Database
- **notifications**: Thông báo
  - id, user_id, type, content, read_status...

## 🔧 Import vào IntelliJ IDEA

1. Mở IntelliJ IDEA
2. File → Open → Chọn thư mục `social-network-microservices`
3. Import as Maven Project
4. Đợi IntelliJ index và download dependencies

## 📚 API Documentation

Sau khi chạy các services, bạn có thể truy cập Swagger UI:
- User Service: http://localhost:8081/swagger-ui.html
- Post Service: http://localhost:8082/swagger-ui.html
- Friend Service: http://localhost:8083/swagger-ui.html
- Notification Service: http://localhost:8084/swagger-ui.html

## 🔐 Authentication

Hệ thống sử dụng JWT cho authentication:
1. Register/Login qua User Service
2. Nhận JWT token
3. Gửi token trong header cho các request tiếp theo:
   ```
   Authorization: Bearer <token>
   ```

## 🎯 Các bước tiếp theo

1. Implement các entities và repositories cho mỗi service
2. Tạo các REST controllers
3. Implement business logic
4. Thêm security configuration
5. Implement inter-service communication với Feign
6. Setup Kafka cho notification service
7. Viết unit tests và integration tests
# social-network-microservice-100-AI-
