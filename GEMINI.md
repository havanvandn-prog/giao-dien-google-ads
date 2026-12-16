# Quy tắc dự án: Giao diện Google Ads

## Tự động Deploy khi đẩy dự án lên giao diện Google Ads
Mỗi khi người dùng yêu cầu **đẩy dự án lên giao diện Google Ads** (hoặc nạp mới / cập nhật số liệu dự án vào dashboard):

1. Cập nhật đầy đủ `PROJECTS`, `#gads-account-menu`, `currentProjId` và `currentPeriodId` trong:
   - `Google_Ads_Dashboard_Chuyen_Doi.html`
   - `index.html` (đồng bộ 1:1)
   - `Chrome_Extension_Ads_Mock/dashboard.html` (đồng bộ cục bộ, không commit vì thuộc `.gitignore`)
2. Kiểm tra JSON hợp lệ và xác nhận tổng số liệu khớp 100%.
3. **Tự động Deploy lên GitHub (`origin/main`) ngay lập tức:**
   - Stage các file web cần deploy (`Google_Ads_Dashboard_Chuyen_Doi.html`, `index.html`, và các file cấu hình hợp lệ nếu có).
   - Commit với thông điệp rõ ràng (ví dụ: `Deploy Google Ads Dashboard (<Tên dự án>)`).
   - Chạy `git push origin main` để đẩy thẳng lên nhánh `main` của `https://github.com/havanvandn-prog/giao-dien-google-ads.git`.
4. Báo kết quả ngắn gọn kèm link thư mục, file dashboard và xác nhận đã push lên `origin/main`.
