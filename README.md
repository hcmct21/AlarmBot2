# AlarmBot2

## 🚀 Hướng dẫn cài đặt & chạy

### 1. Clone dự án
```bash
git clone https://github.com/tonight386/AlarmBot.git
cd AlarmBot
pip install -r requirements.txt
cp .env.example .env
BOT_TOKEN = 1234567890:ABCDEF...          # Token từ @BotFather
ADMIN_ID = 123456789                      # ID Telegram của bạn
python main.py
docker-compose up --build
Các lệnh cơ bảnLệnh
Mô tả
/start
Khởi động bot
/alarm 7:30 Học bài
Đặt báo thức lúc 7:30
/alarm 8:00 gym T2 T4
Báo thức lúc 8:00 thứ 2 & thứ 4
/list
Xem tất cả báo thức
/delete 1
Xóa báo thức số 1
/help
Hiển thị hướng dẫn

Ví dụ đặt báo thức:/alarm 6:45 Thức dậy tập thể dục
/alarm 22:00 Uống thuốc T2 T3 T5 T7

 Cách sử dụngNhấn /start để bắt đầu
Dùng lệnh /alarm giờ:phút nội_dung để đặt báo thức
Khi đến giờ, bot sẽ gửi tin nhắn kèm nút Snooze (hoãn) và Tắt

 Minh họaAlarmBot Example
List Alarms Tính năng sắp tới (Roadmap)Đặt báo thức theo khoảng thời gian (sau 30 phút nữa)
Hỗ trợ giọng nói (voice command)
Nhóm chung báo thức (family alarm)
Gửi ảnh hoặc sticker khi báo thức
Chế độ báo thức nhiều lần trong ngày

 Đóng gópDự án đơn giản nên rất dễ đóng góp. Bạn có thể:Thêm tính năng mới
Cải thiện giao diện nút bấm
Tối ưu database
Viết test

 LicenseMIT License © 2026 TonightMade with  by TonightAlarmBot – Bot báo thức đơn giản, nhẹ nhàng và luôn đồng hành cùng bạn mỗi ngày! Bạn muốn mình chỉnh theo hướng nào không?Giữ rất đơn giản (chỉ đặt giờ và nội dung)?
Thêm nhắc nhở lặp lại theo chu kỳ (mỗi ngày, mỗi tuần)?
Làm phiên bản đa người dùng (mỗi người có danh sách báo thức riêng)?
Hay thêm giao diện đẹp hơn với nhiều nút bấm?

