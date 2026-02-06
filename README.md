# 🎓 Hệ Thống Quản Lý Sinh Viên

## Mô tả
Ứng dụng web quản lý thông tin sinh viên với đầy đủ chức năng CRUD (Create, Read, Update, Delete).

## Tính năng
✅ Thêm sinh viên mới  
✅ Hiển thị danh sách sinh viên  
✅ Cập nhật thông tin sinh viên  
✅ Xóa sinh viên  
✅ Lưu trữ dữ liệu bằng LocalStorage  
✅ Giao diện đẹp với Tailwind CSS  
✅ Hiệu ứng mượt mà với Anime.js  

## Công nghệ sử dụng
- HTML5
- JavaScript (ES6+)
- Tailwind CSS (via CDN)
- Anime.js (via CDN)

## Thông tin sinh viên
- **Mã sinh viên**: ID duy nhất
- **Họ và tên**: Tên đầy đủ
- **Ngày sinh**: Ngày tháng năm sinh
- **Lớp học**: Lớp đang theo học
- **Điểm GPA**: Điểm trung bình (0-4)

## Hướng dẫn Deploy lên GitHub Pages

### Bước 1: Tạo repository trên GitHub
1. Đăng nhập vào GitHub
2. Click nút **New repository**
3. Đặt tên repository (ví dụ: `student-management`)
4. Chọn **Public**
5. Click **Create repository**

### Bước 2: Upload code lên GitHub
Mở terminal trong thư mục Buoi2 và chạy các lệnh:

```bash
# Khởi tạo git repository
git init

# Thêm tất cả files
git add .

# Commit
git commit -m "Initial commit - Student Management System"

# Thêm remote repository (thay YOUR_USERNAME và YOUR_REPO)
git remote add origin https://github.com/YOUR_USERNAME/YOUR_REPO.git

# Push lên GitHub
git branch -M main
git push -u origin main
```

### Bước 3: Kích hoạt GitHub Pages
1. Vào repository trên GitHub
2. Click **Settings**
3. Trong menu bên trái, click **Pages**
4. Tại **Source**, chọn **main** branch
5. Click **Save**
6. Đợi vài phút, trang sẽ được deploy

### Bước 4: Truy cập website
Link sẽ có dạng: `https://YOUR_USERNAME.github.io/YOUR_REPO/`

## Cấu trúc Class

### Class SinhVien
```javascript
class SinhVien {
    constructor(maSV, hoTen, ngaySinh, lopHoc, gpa)
    capNhatThongTin(hoTen, ngaySinh, lopHoc, gpa)
    layThongTin()
}
```

### Class QuanLySinhVien
```javascript
class QuanLySinhVien {
    themSinhVien(sv)
    capNhatSinhVien(maSV, hoTen, ngaySinh, lopHoc, gpa)
    xoaSinhVien(maSV)
    layDanhSach()
    loadFromLocalStorage()
    saveToLocalStorage()
}
```

## Demo Local
Để chạy ứng dụng trên máy local:
1. Mở file `index.html` bằng trình duyệt
2. Hoặc sử dụng Live Server trong VS Code

## Tác giả
[Tên của bạn]

## License
MIT License
