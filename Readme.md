 
Lý Gia Vinh
1150080041
Lab 1: Bắt gói tin Telnet - SSH
 Các bước thực hiện
1. Thiết lập OpenSSH Server trên Windows Server:
-Cài đặt tính năng `OpenSSH.Server` qua PowerShell.
-Bật dịch vụ `sshd` tự động khởi động (`Set-Service -Name sshd -StartupType Automatic`).
-Kích hoạt rule tường lửa mở cổng 22 (`Set-NetFirewallRule -Name 'OpenSSH-Server-In-TCP' -Enabled True`).
2. Khởi động Wireshark:
-Bắt gói trên card mạng `VMware Network Adapter VMnet8`.
 -Áp dụng bộ lọc hiển thị: `tcp.port == 22`.
3. Kết nối PuTTY:
-Kết nối tới IP `192.168.23.134` qua cổng 22.
-Xác nhận Host Key Fingerprint và đăng nhập bằng tài khoản quản trị/thử nghiệm.
4. Phân tích gói tin:
-Dừng bắt gói trên Wireshark.
-Kiểm tra các gói `SYN`, `Key Exchange Init`, `Diffie-Hellman Key Exchange` và `Encrypted packet`.
-Xem dữ liệu phiên qua tính năng `Follow TCP Stream`.

Kết quả & Đánh giá
 Các bản tin đầu phiên (bắt tay 3 bước TCP, trao đổi phiên bản và trao đổi khóa đối xứng) hiển thị rõ dạng văn bản.
Bảo mật dữ liệu (Payload): Toàn bộ dữ liệu sau khi thiết lập kênh (username, password, lệnh console) đều bị mã hóa dưới dạng `Encrypted packet`.
Kết luận
 Khác với Telnet để lộ toàn bộ tài khoản và thao tác dưới dạng plaintext, SSH ngăn chặn hoàn toàn nguy cơ bị nghe lén (sniffing) và tấn công trung gian (Man-in-the-Middle) trên đường truyền mạng.