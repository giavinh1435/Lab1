# Lab: Bắt Gói Tin và So Sánh Giao Thức Telnet - SSH

## 1. Mục tiêu bài lab
- Triển khai dịch vụ SSH (OpenSSH Server) trên nền tảng Windows Server.
- Sử dụng PuTTY từ máy Client kết nối an toàn đến SSH Server.
- Dùng Wireshark bắt gói tin trên đường truyền để phân tích quá trình bắt tay và mã hóa của giao thức SSHv2.
- So sánh cơ chế bảo mật giữa giao thức truyền bản rõ (Telnet) và giao thức mã hóa (SSH).

## 2. Môi trường triển khai
- **SSH Server:** Windows Server 2022 (IP: `192.168.23.134`, Port `22/TCP`).
- **Client / Sniffer:** Windows Client / Attacker chạy PuTTY và Wireshark (bắt gói trên card mạng `VMnet8`).

## 3. Các bước thực hiện
1. **Thiết lập OpenSSH Server trên Windows Server:**
   - Cài đặt tính năng `OpenSSH.Server` qua PowerShell.
   - Bật dịch vụ `sshd` tự động khởi động (`Set-Service -Name sshd -StartupType Automatic`).
   - Kích hoạt rule tường lửa mở cổng 22 (`Set-NetFirewallRule -Name 'OpenSSH-Server-In-TCP' -Enabled True`).
2. **Khởi động Wireshark:**
   - Bắt gói trên card mạng `VMware Network Adapter VMnet8`.
   - Áp dụng bộ lọc hiển thị: `tcp.port == 22`.
3. **Kết nối PuTTY:**
   - Kết nối tới IP `192.168.23.134` qua cổng 22.
   - Xác nhận Host Key Fingerprint và đăng nhập bằng tài khoản quản trị/thử nghiệm.
4. **Phân tích gói tin:**
   - Dừng bắt gói trên Wireshark.
   - Kiểm tra các gói `SYN`, `Key Exchange Init`, `Diffie-Hellman Key Exchange` và `Encrypted packet`.
   - Xem dữ liệu phiên qua tính năng `Follow TCP Stream`.

## 4. Kết quả & Đánh giá
- **Bắt tay & Đàm phán khóa:** Các bản tin đầu phiên (bắt tay 3 bước TCP, trao đổi phiên bản và trao đổi khóa đối xứng) hiển thị rõ dạng văn bản.
- **Bảo mật dữ liệu (Payload):** Toàn bộ dữ liệu sau khi thiết lập kênh (username, password, lệnh console) đều bị mã hóa dưới dạng `Encrypted packet`.
- **Kết luận:** 
  - Khác với **Telnet** để lộ toàn bộ tài khoản và thao tác dưới dạng plaintext, **SSH** ngăn chặn hoàn toàn nguy cơ bị nghe lén (sniffing) và tấn công trung gian (Man-in-the-Middle) trên đường truyền mạng.