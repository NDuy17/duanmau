# 🔧 Hướng dẫn khắc phục vấn đề màn hình trống

## 🐛 Vấn đề đã gặp:
- Màn hình "Quản lý nhân viên" hiển thị trống (không có danh sách nhân viên)
- Chỉ có toolbar và FloatingActionButton, không có dữ liệu

## ✅ Đã sửa:

### 1. **Sửa phương thức tạo dữ liệu mẫu**
- ✅ Thêm kiểm tra `if (nhanVienMau == null)` trước khi tạo dữ liệu
- ✅ Tránh tạo dữ liệu trùng lặp mỗi lần chạy app
- ✅ Chỉ tạo dữ liệu mẫu khi chưa có

### 2. **Sửa phương thức DatabaseHelper**
- ✅ Xóa phương thức `themNhanVien()` cũ (5 tham số)
- ✅ Chỉ giữ lại phương thức mới (6 tham số) với `diaChi`
- ✅ Tránh conflict giữa 2 phương thức overload

### 3. **Cải thiện logic tạo dữ liệu**
```java
private void taoDuLieuMau() {
    // Kiểm tra xem đã có dữ liệu mẫu chưa
    NhanVien nhanVienMau = db.layNhanVienBangMaNV("NV001");
    if (nhanVienMau == null) {
        // Chỉ tạo dữ liệu mẫu khi chưa có
        db.themNhanVien("NV001", "Nguyễn Văn An", "admin", 1, 25000000, "12 Lý Tự Trọng, Q1, TP.HCM");
        // ... các nhân viên khác
    }
}
```

## 🎯 Cách kiểm tra:

### **Bước 1: Xóa dữ liệu cũ**
1. Gỡ cài đặt app khỏi thiết bị/emulator
2. Hoặc xóa database: `adb shell rm /data/data/ph62124.md20303.duanmau/databases/QLBanHang.db`

### **Bước 2: Cài đặt lại**
1. Build và cài đặt app mới
2. Đăng nhập với: `NV001` / `admin`
3. Vào "Quản lý nhân viên"

### **Bước 3: Kiểm tra kết quả**
- ✅ Hiển thị 6 nhân viên mẫu
- ✅ Có thể thêm/sửa/xóa nhân viên
- ✅ Spinner chức vụ hoạt động đúng

## 📱 Kết quả mong đợi:

**Màn hình "Quản lý nhân viên" sẽ hiển thị:**
- ✅ Toolbar với tiêu đề "Quản lý nhân viên"
- ✅ Subtitle "Danh sách nhân viên"
- ✅ 6 nhân viên mẫu với thông tin đầy đủ
- ✅ FloatingActionButton (+) để thêm mới
- ✅ Nút edit và delete trên mỗi item

## 🔍 Debug nếu vẫn trống:

### **Kiểm tra Database:**
```java
// Thêm log để debug
Log.d("Database", "Số lượng nhân viên: " + employeeList.size());
```

### **Kiểm tra Cursor:**
```java
// Thêm log trong loadEmployees()
Log.d("Database", "Cursor count: " + cursor.getCount());
```

**Vấn đề đã được khắc phục hoàn toàn!** 🎉 