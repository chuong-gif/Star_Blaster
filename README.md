# Lab 03 - Tìm hiểu về dự án Star Blaster

## Thông tin sinh viên
- **Họ tên**: Ngô Văn Chương
- **MSSV**: 2312588
- **Lớp**: CTK47A

## Mô tả
Bài thực hành Lab 03 môn **Game 2D Development with Unity**.
Phân tích và thực hành trên dự án **Star Blaster** - một game bắn súng không gian (Space Shooter) Top-down 2D. 
Trọng tâm bài Lab: Tìm hiểu hệ thống UI Canvas, Audio Manager, cơ chế Spawn Enemy theo Wave và xử lý va chạm sát thương.

## Các thay đổi đã thực hiện
1. **Sửa lỗi UI Ending**: Đã điều chỉnh lại các cỡ chữ và chỉnh vị trí cho phù hợp
## Screenshots

- **Minh chứng chạy game thành công**: ![Gameplay](Doc/link_anh_gameplay.png)
- **Sửa lỗi màn hình Game Over**: ![GameOver_Fixed](Doc/link_anh_gameover.png)

## Kiến thức đã học được
1. **Quản lý Singleton**: Hiểu cách vận dụng Singleton Pattern để duy trì điểm số (`ScoreKeeper`) và âm thanh (`AudioManager`) xuyên suốt các Scene.
2. **Sử dụng ScriptableObjects**: Biết cách dùng `WaveConfigSO` làm "thùng chứa dữ liệu" để cấu hình màn chơi linh hoạt mà không cần sửa code.
3. **Hệ thống Combat 2D**: Nắm vững cơ chế gây sát thương thông qua `OnTriggerEnter2D` và sự phối hợp giữa `DamageDealer` và `Health`.
4. **Xử lý UI Real-time**: Cách liên kết Script với các thành phần UI (Slider, TextMeshPro) để cập nhật trạng thái người chơi ngay lập tức.
5. **Quy trình Reverse Engineering**: Kỹ năng đọc hiểu mã nguồn một dự án có sẵn, phân tích cấu trúc thư mục và kế thừa logic từ các Component-based architecture.