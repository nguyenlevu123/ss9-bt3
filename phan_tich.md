# Phân tích: Tại sao Parameterized Logging ({}) tối ưu hơn dùng dấu + ?

* Khi dùng phép nối chuỗi (+), Java sẽ tạo và ghép chuỗi trước khi gọi logger.
* Việc ghép chuỗi vẫn diễn ra ngay cả khi log level hiện tại không được bật, gây lãng phí CPU và bộ nhớ.
* Với Parameterized Logging ({}), SLF4J chỉ thực hiện việc format chuỗi khi log level tương ứng được bật.
* Giúp giảm chi phí xử lý không cần thiết và tăng hiệu năng cho hệ thống có nhiều log.
* Đồng thời giúp code ngắn gọn, dễ đọc và thống nhất trong toàn bộ dự án.
