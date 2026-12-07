# Trả lời bài C1: Việc đến hạn hôm nay

## Các dòng sai trong diff và hậu quả

1. `const today = now.toISOString().slice(0, 10);`
   - **Lỗi:** Dùng `toISOString()` lấy ngày theo giờ UTC thay vì dùng `todayLocal(now)` theo giờ máy.
   - **Hậu quả:** Ở các múi giờ khác UTC (như Việt Nam UTC+7), vào sáng sớm trước 07:00 (ví dụ 06:30 ngày 08/12) hoặc tối muộn ở múi giờ âm, ngày UTC lệch sang ngày hôm trước/hôm sau nên hàm lọc sai danh sách việc.

2. `return tasks.filter(t => t.due === today);`
   - **Lỗi:** Thiếu điều kiện kiểm tra việc chưa xong (`!t.done`) theo đúng định nghĩa.
   - **Hậu quả:** Những việc đến hạn hôm nay nhưng đã hoàn thành (`done: true`, ví dụ `T5` ngày 07/12) vẫn hiện lên trong mục "Hôm nay cần xong".
