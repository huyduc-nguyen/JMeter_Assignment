# BÁO CÁO BÀI TẬP KIỂM THỬ HIỆU NĂNG VỚI JMETER

**Sinh viên thực hiện:** Nguyễn Đức Huy
**Mã sinh viên:** BIT230198
**Môn học:** Đảm bảo chất lượng và Kiểm thử phần mềm

## 1. Giới thiệu
Bài tập thực hiện cấu hình và chạy kiểm thử hiệu năng cho website `www.wikipedia.org` sử dụng công cụ Apache JMeter.

## 2. Các kịch bản kiểm thử (Thread Groups)
Hệ thống được kiểm thử qua 3 kịch bản chính:
* **Kịch bản 1 (Cơ bản):** 10 người dùng, lặp lại 5 lần (Loop Count: 5).
* **Kịch bản 2 (Tải nặng):** 50 người dùng, thời gian tăng tải (Ramp-up) là 50 giây.
* **Kịch bản 3 (Tùy chỉnh):** 20 người dùng, chạy liên tục trong vòng 60 giây (Duration: 60s).

## 3. Cấu hình kỹ thuật quan trọng
Để vượt qua cơ chế chặn robot của Wikipedia (Lỗi 403 Forbidden), kịch bản đã được bổ sung:
* **HTTP Header Manager:** Thêm `User-Agent` giả lập trình duyệt Chrome.
* **HTTP Request Defaults:** Cấu hình Server `www.wikipedia.org` với Port `443`.

## 4. Kết quả đạt được
Dựa trên dữ liệu chạy thực tế:
* **Tỉ lệ lỗi (Error %):** 0.00% (Tất cả yêu cầu đều thành công).
* **Thời gian phản hồi (Response Time):** Trung bình dao động từ 1250ms - 2050ms.
* **Trạng thái:** Website chịu tải tốt dưới các điều kiện kịch bản đã thiết lập.
