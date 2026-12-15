# Web Duyệt Nhãn Gold — ViMRHP Fashion (Static Web cho Vercel)

Ứng dụng web tĩnh (HTML/CSS/JS thuần, 0 backend) giúp cả team cùng duyệt nhãn **Test Gold (505 mẫu)** và **Kiểm tra chéo Train Silver (150 mẫu)** mọi lúc mọi nơi 24/7 trên laptop hoặc điện thoại.

## Cách deploy lên Vercel (miễn phí, mất 2 phút)
1. Tạo 1 repository mới trên GitHub (ví dụ `vimrhp-label-reviewer`) và đẩy toàn bộ thư mục `vercel_review_app/` này lên đó.
2. Vào [vercel.com](https://vercel.com/) → **Add New Project** → chọn repo vừa tạo → giữ nguyên cấu hình mặc định (Framework Preset: `Other`) → bấm **Deploy**.
3. Copy link `https://xxx.vercel.app` gửi cho cả team!

## Cách cả team làm việc không giẫm chân nhau
1. Mỗi bạn nhập tên ở góc trên phải và chọn đúng phần được phân công (ví dụ chia 3 người: *Người 1: Test #1–252*, *Người 2: Test #253–505*, *Người 3: Kiểm tra chéo Train 150*).
2. Tiến độ lưu tự động trong trình duyệt (`localStorage`). Phím tắt: `Enter`/`Space` (lưu & sang tiếp), `V` (đổi nhãn ảnh), `T` (đổi nhãn chữ), `1`–`5` (chọn khía cạnh).
3. Làm xong, mỗi bạn bấm **⬇️ Tải kết quả của tôi (.json)** (~25 KB) gửi vào nhóm Zalo.
4. Trưởng nhóm bấm **📂 Gộp file cả team** ngay trên Web (hoặc chạy `node scripts/merge_team_gold.mjs` trên máy tính) để gộp thành file huấn luyện hoàn chỉnh + tự tính hệ số **Cohen's Kappa**.
