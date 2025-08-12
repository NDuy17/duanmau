# 🧪 Hướng dẫn test chức năng Quản lý Nhân viên

## 🎯 Các bước test:

### **Bước 1: Gỡ cài đặt app cũ**
```bash
adb uninstall ph62124.md20303.duanmau
```

### **Bước 2: Cài đặt app mới**
```bash
adb install app/build/outputs/apk/debug/app-debug.apk
```

### **Bước 3: Chạy app và đăng nhập**
- Mở app
- Đăng nhập với: `NV001` / `admin`
- Vào "Quản lý nhân viên"

### **Bước 4: Kiểm tra log**
```bash
adb logcat | grep Database
```

## 📱 Kết quả mong đợi:

### **Log sẽ hiển thị:**
```
Database: Đã tạo dữ liệu mẫu thành công!
Database: Cursor count: 6
Database: Đã load nhân viên: Nguyễn Văn An
Database: Đã load nhân viên: Trần Thị Cúc
Database: Đã load nhân viên: Lê Minh Hùng
Database: Đã load nhân viên: Phạm Đức Thịnh
Database: Đã load nhân viên: Võ Hoàng Yến
Database: Đã load nhân viên: Bùi Văn Hòa
Database: Tổng số nhân viên: 6
```

### **Màn hình sẽ hiển thị:**
- ✅ 6 nhân viên mẫu
- ✅ Thông tin đầy đủ: Mã, Tên, Địa chỉ, Lương, Chức vụ
- ✅ Nút edit và delete trên mỗi item
- ✅ FloatingActionButton (+) để thêm mới

## 🔧 Nếu vẫn trống:

### **Kiểm tra database:**
```bash
adb shell
run-as ph62124.md20303.duanmau
cd databases
ls -la
sqlite3 QLBanHang.db
.tables
SELECT * FROM NhanVien;
.quit
```

### **Xóa database và thử lại:**
```bash
adb shell rm /data/data/ph62124.md20303.duanmau/databases/QLBanHang.db
```

## ✅ Kết quả cuối cùng:

**Màn hình "Quản lý nhân viên" sẽ hiển thị đầy đủ 6 nhân viên mẫu với:**
- ✅ Giao diện đẹp mắt
- ✅ Thông tin chi tiết
- ✅ Chức năng CRUD hoàn chỉnh
- ✅ Spinner chức vụ hoạt động đúng

**Test thành công!** 🎉 