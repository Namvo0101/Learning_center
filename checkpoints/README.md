# Full Project Checkpoint · 13/12/2026

- [LPC Research](LPC_Research_Checkpoint.md): kỹ thuật, nguồn, phiên bản và hướng nối việc.
- [Nav English Center](Nav_English_Center_Checkpoint.md): mục tiêu, giáo trình, phương pháp, bước khôi phục.

Bản GitHub công khai không chứa log dự án, thông tin công ty, thông tin xác thực, hồ sơ đánh giá cá nhân hay định danh lịch riêng. Giữ bản Markdown bàn giao riêng ở nơi chỉ chủ sở hữu truy cập. GitHub sao lưu tài liệu, không tự sao lưu bộ nhớ, quyền kết nối hay lịch đang chạy.

## Nguyên tắc chung
1. Lưu sản phẩm trung gian và tiến độ vào file ở mốc có ý nghĩa. Checkpoint ghi đã xong, đang làm, chưa làm, blocker, file/phiên bản, bước kế tiếp.
2. Khi gián đoạn, bảo toàn kết quả và nối checkpoint gần nhất khi hệ thống cho phép; không làm lại từ đầu. Nếu không thể tiếp tục tự động, thông báo người dùng.
3. Chỉ xác nhận hoàn thành sau khi đủ đầu ra và đã rà soát chất lượng; không biến dự kiến thành kết quả.
4. Tách dữ liệu, context, checkpoint, task và báo cáo của hai dự án. Lúc không tương tác ưu tiên LPC; khi đến lớp ưu tiên dạy, sau đó lưu tiến độ rồi quay về LPC nếu có thể. Báo xung đột hạn mức và đề xuất cách giải quyết; không tự hủy việc.

## Khôi phục khi gián đoạn
Mở checkpoint phù hợp, so với Git HEAD và lịch sử mới nhất, lấy bản bàn giao riêng về máy nếu cần nối toàn bộ trạng thái. Nạp đúng một hồ sơ dự án vào cuộc làm việc mới. Kiểm quyền kết nối và Scheduled Tasks trước khi tạo lại; giữ lịch còn chạy, không tạo bản trùng. Nếu không còn tính năng lịch, tiếp tục thủ công bằng phần “Bước tiếp theo”. Không giả định việc đổi gói hoặc đăng ký lại tự chuyển giao lịch, quyền và bộ nhớ. Ghi nhật ký lần nối lại, release (nếu có), file, commit và QA.
