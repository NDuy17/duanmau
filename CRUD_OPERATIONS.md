# 📝 CRUD Operations - Quản lý Nhân viên

## ✅ **Các chức năng đã có:**

### **1. Thêm nhân viên (CREATE):**
```java
// Trong EmployeesActivity.java
databaseHelper.themNhanVien(maNV, tenNV, matKhau, vaiTro, luong, diaChi);
Toast.makeText(this, "Thêm nhân viên thành công!", Toast.LENGTH_SHORT).show();
loadEmployees(); // Reload danh sách
```

### **2. Cập nhật nhân viên (UPDATE):**
```java
// Trong EmployeesActivity.java
databaseHelper.capNhatNhanVien(maNV, tenNV, diaChi, vaiTro, luong, matKhau);
Toast.makeText(this, "Cập nhật nhân viên thành công!", Toast.LENGTH_SHORT).show();
loadEmployees(); // Reload danh sách
```

### **3. Xóa nhân viên (DELETE):**
```java
// Trong EmployeesActivity.java
databaseHelper.xoaNhanVien(employee.getMaNV());
Toast.makeText(this, "Đã xóa nhân viên!", Toast.LENGTH_SHORT).show();
loadEmployees(); // Reload danh sách
```

### **4. Đọc danh sách nhân viên (READ):**
```java
// Trong EmployeesActivity.java
loadEmployees(); // Load từ database và hiển thị
```

## 🔧 **Database Operations:**

### **Thêm nhân viên:**
```java
public long themNhanVien(String maNV, String tenNV, String matKhau, int vaiTro, double luong, String diaChi) {
    SQLiteDatabase db = this.getWritableDatabase();
    ContentValues values = new ContentValues();
    values.put(NV_ID, maNV);
    values.put(NV_TEN, tenNV);
    values.put(NV_MAT_KHAU, matKhau);
    values.put(NV_VAI_TRO, vaiTro);
    values.put(NV_LUONG, luong);
    values.put(NV_DIA_CHI, diaChi);
    long result = db.insert(TB_NHAN_VIEN, null, values);
    db.close();
    return result;
}
```

### **Cập nhật nhân viên:**
```java
public boolean capNhatNhanVien(String maNV, String tenNV, String diaChi, int vaiTro, double luong, String matKhau) {
    SQLiteDatabase db = this.getWritableDatabase();
    ContentValues values = new ContentValues();
    values.put(NV_TEN, tenNV);
    values.put(NV_DIA_CHI, diaChi);
    values.put(NV_VAI_TRO, vaiTro);
    values.put(NV_LUONG, luong);
    
    // Chỉ cập nhật mật khẩu nếu có nhập
    if (!matKhau.isEmpty()) {
        values.put(NV_MAT_KHAU, matKhau);
    }
    
    int result = db.update(TB_NHAN_VIEN, values, NV_ID + "=?", new String[]{maNV});
    db.close();
    return result > 0;
}
```

### **Xóa nhân viên:**
```java
public boolean xoaNhanVien(String maNV) {
    SQLiteDatabase db = this.getWritableDatabase();
    int result = db.delete(TB_NHAN_VIEN, NV_ID + "=?", new String[]{maNV});
    db.close();
    return result > 0;
}
```

## 📱 **Cách hoạt động:**

### **Thêm nhân viên:**
1. ✅ Bấm nút (+) → Mở dialog thêm mới
2. ✅ Điền thông tin → Bấm "Lưu"
3. ✅ Lưu vào database → Hiển thị toast thành công
4. ✅ Reload danh sách → Hiển thị nhân viên mới

### **Cập nhật nhân viên:**
1. ✅ Bấm nút edit → Mở dialog với thông tin hiện tại
2. ✅ Sửa thông tin → Bấm "Lưu"
3. ✅ Cập nhật database → Hiển thị toast thành công
4. ✅ Reload danh sách → Hiển thị thông tin đã cập nhật

### **Xóa nhân viên:**
1. ✅ Bấm nút delete → Hiển thị dialog xác nhận
2. ✅ Bấm "Xóa" → Xóa khỏi database
3. ✅ Hiển thị toast thành công
4. ✅ Reload danh sách → Nhân viên đã biến mất

## 🎯 **Kết quả:**

- ✅ **Thêm:** Lưu vào database và hiển thị ngay
- ✅ **Cập nhật:** Cập nhật database và refresh danh sách
- ✅ **Xóa:** Xóa khỏi database và cập nhật UI
- ✅ **Đọc:** Load từ database và hiển thị trong RecyclerView

**Tất cả CRUD operations đã hoạt động hoàn hảo!** 🎉 