# PHÂN TÍCH BÀI 4 - THIẾT LẬP LOGBACK ĐA MÔI TRƯỜNG

## 1. Vấn đề hiện tại

Ứng dụng đang dùng cấu hình logging mặc định. Khi chạy trên môi trường thật, nếu chỉ in log ra console thì rất khó truy vết lỗi sau khi ứng dụng tắt hoặc server restart.

Ngoài ra, nếu ghi log ra file nhưng không có cơ chế tự động cắt file, nén file và xóa log cũ, hệ thống có thể làm đầy ổ cứng server.

## 2. Môi trường Dev

Môi trường Dev là môi trường lập trình viên dùng để phát triển và debug.

Mục tiêu chính:

- Dễ quan sát log ngay trên console.
- Cần log chi tiết để debug nhanh.
- Có thể dùng mức log DEBUG để xem nhiều thông tin hơn.
- Không bắt buộc lưu log lâu dài ra file.

Cấu hình phù hợp:

- Dùng ConsoleAppender.
- Log level: DEBUG.
- In log trực tiếp ra màn hình terminal hoặc IntelliJ Console.

## 3. Môi trường Prod

Môi trường Prod là môi trường thật cho người dùng sử dụng.

Mục tiêu chính:

- Log phải được lưu lại để điều tra lỗi sau này.
- Không nên in quá nhiều log DEBUG vì có thể gây nặng hệ thống và làm rối file log.
- Cần tự động xoay vòng log để tránh đầy ổ cứng.
- Cần giữ log trong một khoảng thời gian hợp lý.

Cấu hình phù hợp:

- Dùng RollingFileAppender.
- Log level: INFO.
- Ghi log vào file `logs/app.log`.
- Khi file vượt quá 10MB thì tự động cắt file.
- File log cũ được nén lại.
- Chỉ giữ log tối đa 30 ngày.

## 4. So sánh Dev và Prod

| Tiêu chí | Dev | Prod |
|---|---|---|
| Mục đích | Debug nhanh khi lập trình | Theo dõi và truy vết lỗi thật |
| Nơi ghi log | Console | File |
| Mức log | DEBUG | INFO |
| Lưu trữ lâu dài | Không cần thiết | Cần |
| Rotation | Không cần | Cần cắt file khi vượt 10MB |
| Retention | Không cần | Giữ tối đa 30 ngày |

## 5. Kết luận

Môi trường Dev ưu tiên sự tiện lợi khi debug, nên log được in trực tiếp ra console ở mức DEBUG.

Môi trường Prod ưu tiên tính ổn định và khả năng truy vết lâu dài, nên log được ghi ra file, tự động cắt/nén khi vượt 10MB và chỉ giữ trong 30 ngày để tránh đầy ổ cứng.
2. File logback-spring.xml

Tạo file này tại:

src/main/resources/logback-spring.xml

Nội dung hoàn chỉnh:

<?xml version="1.0" encoding="UTF-8"?>

<configuration>

    <!-- Thư mục lưu log -->
    <property name="LOG_PATH" value="logs"/>

    <!-- Tên file log chính -->
    <property name="LOG_FILE" value="${LOG_PATH}/app.log"/>

    <!-- Format log dùng chung -->
    <property name="LOG_PATTERN"
              value="%d{yyyy-MM-dd HH:mm:ss.SSS} %-5level [%thread] %logger{36} - %msg%n"/>

    <!-- ===================== -->
    <!-- PROFILE DEV -->
    <!-- ===================== -->
    <springProfile name="dev">

        <appender name="CONSOLE" class="ch.qos.logback.core.ConsoleAppender">
            <encoder>
                <pattern>${LOG_PATTERN}</pattern>
            </encoder>
        </appender>

        <!-- Dev cần log chi tiết để debug -->
        <root level="DEBUG">
            <appender-ref ref="CONSOLE"/>
        </root>

    </springProfile>

    <!-- ===================== -->
    <!-- PROFILE PROD -->
    <!-- ===================== -->
    <springProfile name="prod">

        <appender name="ROLLING_FILE" class="ch.qos.logback.core.rolling.RollingFileAppender">

            <!-- File log hiện tại -->
            <file>${LOG_FILE}</file>

            <encoder>
                <pattern>${LOG_PATTERN}</pattern>
                <charset>UTF-8</charset>
            </encoder>

            <!-- Cắt file khi quá 10MB, nén file cũ, giữ tối đa 30 ngày -->
            <rollingPolicy class="ch.qos.logback.core.rolling.SizeAndTimeBasedRollingPolicy">

                <!-- Tên file log sau khi được cắt và nén -->
                <fileNamePattern>${LOG_PATH}/app.%d{yyyy-MM-dd}.%i.log.gz</fileNamePattern>

                <!-- Mỗi file tối đa 10MB -->
                <maxFileSize>10MB</maxFileSize>

                <!-- Giữ log tối đa 30 ngày -->
                <maxHistory>30</maxHistory>

            </rollingPolicy>
        </appender>

        <!-- Prod chỉ ghi INFO trở lên: INFO, WARN, ERROR -->
        <root level="INFO">
            <appender-ref ref="ROLLING_FILE"/>
        </root>

    </springProfile>

</configuration>
3. Cách bật profile khi chạy
Chạy môi trường Dev

Trong application.properties:

spring.profiles.active=dev

Hoặc chạy bằng command:

java -jar app.jar --spring.profiles.active=dev

Khi đó log sẽ in ra console với mức DEBUG.

Chạy môi trường Prod

Trong application.properties:

spring.profiles.active=prod

Hoặc chạy bằng command:

java -jar app.jar --spring.profiles.active=prod

Khi đó log sẽ được ghi vào:

logs/app.log

Khi file vượt quá 10MB, Logback sẽ tự cắt file và nén thành dạng:

logs/app.2026-05-28.0.log.gz
logs/app.2026-05-28.1.log.gz

Các file log cũ hơn 30 ngày sẽ được tự động xóa.

4. Kết luận ngắn

Cấu hình trên đáp ứng đúng yêu cầu:

Dev  → ConsoleAppender, DEBUG
Prod → RollingFileAppender, app.log, 10MB/file, giữ 30 ngày, INFO