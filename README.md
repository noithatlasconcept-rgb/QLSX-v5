# Quản Lý Tiến Độ Sản Xuất Nội Thất (Phiên Bản Rút Gọn v5.8 — GitHub Pages)

## Cách đưa lên GitHub Pages và kết nối trực tiếp Google Sheet (3 bước)

1. **Cập nhật Apps Script (`Mã.gs` v5.8) làm API Backend:**
   - Mở Google Sheet → **Tiện ích mở rộng → Apps Script**, dán tệp `quan_ly_sx_rut_gon_apps_script.js` (v5.8) vào `Mã.gs`.
   - Chọn **Triển khai → Quản lý triển khai → Phiên bản mới**, đặt quyền truy cập **Bất kỳ ai (Anyone)** → bấm **Triển khai** và sao chép đường link Web App (kết thúc bằng `/exec`).

2. **Tải bộ web lên GitHub:**
   - Tạo repository mới trên GitHub (ví dụ `qlsx-noi-that`).
   - Giải nén `qlsx_github_pages_v57.zip` và tải 4 tệp lên nhánh `main`: `index.html`, `config.js`, `data_snapshot.json`, `README.md`.
   - (Khuyên dùng) Dán sẵn link `/exec` ở Bước 1 vào dòng `API_URL: "..."` trong `config.js` để tất cả máy tính/điện thoại mở web GitHub lên là tự động đồng bộ live với Google Sheet ngay lập tức.

3. **Bật GitHub Pages:**
   - Vào **Settings → Pages → Build and deployment → Source: Deploy from a branch → Branch: `main` / `/ (root)` → Save**.
   - Sau khoảng 1 phút, mở đường link `https://<ten-tai-khoan>.github.io/<ten-repo>/` để sử dụng. Bạn cũng có thể bấm nút **🌐 Kết Nối API** ngay trên thanh tiêu đề để dán hoặc kiểm tra link `/exec`.
