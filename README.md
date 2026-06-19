# Báo cáo Kiểm thử Hiệu năng với JMeter

**Công cụ sử dụng:** Apache JMeter  
**Mục đích:** Đánh giá hiệu năng và sức chịu tải của ứng dụng Web và API thông qua việc mô phỏng lượng lớn người dùng truy cập đồng thời.

---

## Phần 1: Kiểm tra hiệu năng trang web (Web Performance Testing)

### 1. Mục tiêu
* Sử dụng JMeter để tạo kịch bản kiểm tra mô phỏng nhiều người dùng cùng lúc truy cập vào trang web đọc bài viết công nghệ: `https://viblo.asia/newest`.
* Chạy kịch bản, thu thập dữ liệu và ghi lại kết quả qua các Listeners.
* Phân tích kết quả (thời gian phản hồi, tỷ lệ lỗi, thông lượng) để đánh giá khả năng đáp ứng của máy chủ web.

### 2. Kịch bản kiểm tra
* **Thread Group (Nhóm người dùng mô phỏng):**
    * **Number of Threads (users):** 150 (Mô phỏng 150 người dùng)
    * **Ramp-up period (seconds):** 15 (Tất cả 150 người dùng sẽ bắt đầu truy cập trong vòng 15 giây, trung bình 10 người/giây)
    * **Loop Count:** Infinite
    * **Duration:** 60 giây
* **HTTP Request:**
    * **Protocol:** https
    * **Server Name or IP:** `viblo.asia`
    * **Path:** `/newest`
    * **Method:** GET
    * **Content encoding:** UTF-8
* **Listeners (Bộ thu thập kết quả):**
    * View Results Tree
    * Aggregate Report

### 3. Kết quả kiểm tra (Hình ảnh minh họa)

<img width="1516" height="841" alt="image" src="https://github.com/user-attachments/assets/aea3dec6-234a-4b19-8969-c6b9379d6f82" />
*Hình 1: Chi tiết các yêu cầu trong View Results Tree*

<img width="1515" height="850" alt="image" src="https://github.com/user-attachments/assets/62a999bf-72a6-47c9-8150-bdc625d25624" />
*Hình 2: Bảng thống kê tổng hợp Aggregate Report*

### 4. Phân tích kết quả kiểm tra
* **Tổng số yêu cầu (Samples):** 36666
* **Số lượng yêu cầu thành công:** 15.94%
* **Số lượng yêu cầu thất bại (Error %):** 84.06%
* **Thời gian phản hồi trung bình (Average):** 214 ms
* **Thời gian phản hồi trung vị (Median):** 118 ms
* **Thời gian phản hồi percentile 90 (90% Line):** 464 ms
* **Thông lượng (Throughput):** Khoảng 601.6 yêu cầu/giây

### 5. Kết luận
Dựa trên kết quả đo lường, trang web `viblo.asia` không thể xử lý trọn vẹn mức tải với 150 người dùng truy cập liên tục, tạo ra hơn 36,000 requests trong 60 giây. Tỷ lệ lỗi rất cao (lên tới 84.06%), cho thấy phần lớn các yêu cầu đã bị máy chủ từ chối. 

Mặc dù thời gian phản hồi trung bình khá nhanh (214 ms) và thông lượng cao (601.6 request/giây), nhưng kết hợp với tỷ lệ lỗi lớn, có thể kết luận rằng máy chủ của Viblo đã kích hoạt các cơ chế bảo mật (như Rate Limiting hoặc chặn IP) để phòng chống tấn công từ chối dịch vụ (DDoS) từ phía JMeter. Do đó, trang web có cơ chế bảo vệ hệ thống tốt, nhưng không phản hồi kết quả như mong đợi dưới áp lực ép tải lớn từ một nguồn IP duy nhất.

---

## Phần 2: Kiểm tra hiệu năng API (API Performance Testing)

### 1. Mục tiêu
* Sử dụng JMeter để kiểm thử sức chịu tải của một RESTful API lấy danh sách người dùng: `https://reqres.in/api/users?page=2`.
* Chạy kịch bản để đánh giá tốc độ trả về dữ liệu định dạng JSON của hệ thống API.
* Đưa ra kết luận về độ tin cậy và tốc độ của API.

### 2. Kịch bản kiểm tra
* **Thread Group:**
    * **Number of Threads (users):** 300 (Tăng số lượng thread để ép tải hệ thống API)
    * **Ramp-up period (seconds):** 10
    * **Loop Count:** Infinite
    * **Duration:** 60 giây
* **HTTP Request:**
    * **Protocol:** https
    * **Server Name or IP:** `reqres.in`
    * **Path:** `/api/users?page=2`
    * **Method:** GET
    * **Content encoding:** UTF-8
* **Listeners:**
    * View Results Tree
    * Aggregate Report

### 3. Kết quả kiểm tra (Hình ảnh minh họa)

 <img width="1507" height="850" alt="image" src="https://github.com/user-attachments/assets/d51ff62d-5ea0-472c-8dce-f0ee860e4ebf" />
*Hình 3: Kết quả trả về định dạng JSON của API trong View Results Tree*

<img width="1513" height="852" alt="image" src="https://github.com/user-attachments/assets/f7c0c250-1fb0-491d-80e0-7e925673a0b9" />
*Hình 4: Bảng thống kê tổng hợp hiệu năng API trong Aggregate Report*

### 4. Phân tích kết quả kiểm tra
* **Tổng số yêu cầu (Samples):** 83314
* **Số lượng yêu cầu thành công:** 0%
* **Số lượng yêu cầu thất bại (Error %):** 100%
* **Thời gian phản hồi trung bình (Average):** 197 ms
* **Thời gian phản hồi trung vị (Median):** 189 ms
* **Thời gian phản hồi percentile 90 (90% Line):** 347 ms
* **Thông lượng (Throughput):** Khoảng 1379.2 yêu cầu/giây

### 5. Kết luận
Kịch bản kiểm thử API `reqres.in` với 300 luồng người dùng đã thất bại hoàn toàn với tỷ lệ lỗi tuyệt đối (Error 100%). Hệ thống đã từ chối toàn bộ 83,314 yêu cầu được gửi đến.

Nguyên nhân không phải do máy chủ bị sập, mà do thông lượng tạo ra quá lớn (hơn 1379 request/giây) khiến hệ thống API Gateway của Reqres ngay lập tức phát hiện dấu hiệu spam/DDoS và chặn hoàn toàn kết nối. Điều này được minh chứng qua việc thời gian phản hồi trung bình cực kỳ thấp (chỉ 197 ms) — máy chủ từ chối request ngay ở "vòng gửi xe" chứ không hề mất thời gian truy xuất cơ sở dữ liệu. Kết luận, API có giới hạn truy cập (Rate Limit) rất nghiêm ngặt, việc thực hiện Stress Test với số lượng luồng khổng lồ như vậy là không khả thi nếu không có sự cho phép từ phía quản trị viên hệ thống.
