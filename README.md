# Web Duyệt Nhãn Gold — ViMRHP Fashion (Static Web cho Vercel)

Ứng dụng web tĩnh (HTML/CSS/JS thuần, 0 backend) giúp cả team cùng duyệt nhãn **Test Gold (505 mẫu)** và **Kiểm tra chéo Train Silver (150 mẫu)** mọi lúc mọi nơi 24/7 trên laptop hoặc điện thoại.

## Cách deploy lên Vercel (miễn phí, mất 2 phút)
1. Tạo 1 repository mới trên GitHub (ví dụ `vimrhp-label-reviewer`) và đẩy toàn bộ thư mục `vercel_review_app/` này lên đó.
2. Vào [vercel.com](https://vercel.com/) → **Add New Project** → chọn repo vừa tạo → giữ nguyên cấu hình mặc định (Framework Preset: `Other`) → bấm **Deploy**.
3. Copy link `https://xxx.vercel.app` gửi cho cả team!

## Tính năng chính
1. **Đăng nhập & Đăng ký tài khoản:** Mỗi thành viên tạo tài khoản riêng (tiến độ duyệt lưu tách biệt theo tài khoản trên trình duyệt, tự động giữ lại dữ liệu đã duyệt trước đó nếu có).
2. **Đủ ảnh quảng cáo + sửa ảnh SigLIP chọn sai:** Hiển thị toàn bộ ảnh quảng cáo của sản phẩm kèm nhãn **AI** đánh dấu ảnh `SigLIP` chọn; nếu ghép nhầm màu, chỉ cần click chọn lại đúng ảnh quảng cáo rồi bấm Lưu.
3. **Chia phần không giẫm chân nhau:** Chọn phần phụ trách (chia 3 hoặc 4 người), phím tắt `Enter`/`Space` (lưu & sang tiếp), `V` (đổi nhãn ảnh), `T` (đổi nhãn chữ), `1`–`5` (chọn khía cạnh).
4. **Xuất & Gộp nhóm:** Xong việc mỗi bạn bấm **⬇️ Tải kết quả của tôi (.json)** gửi vào nhóm Zalo; trưởng nhóm bấm **📂 Gộp file cả team** hoặc chạy `node scripts/merge_team_gold.mjs` để tạo file huấn luyện hoàn chỉnh, tự loại review `spam` và tự tính **Cohen's Kappa** + độ chính xác ghép ảnh **SigLIP**.
