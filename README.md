# Enable / Disable Laptop Keyboard (PS/2)

Repo này cung cấp script **Enable-Disable-Keyboard.bat** giúp bạn bật/tắt bàn phím laptop một cách nhanh chóng.

## ⚡ Hướng dẫn sử dụng

1. Giải nén file vừa tải xuống.  
2. Chạy file `Enable-Disable-Keyboard.bat`.  
3. Khi chương trình hiện menu:  
   - Nhấn **1** rồi Enter → vô hiệu hóa bàn phím, máy sẽ tự động khởi động lại sau vài giây.  
   - Nhấn **2** rồi Enter → bật lại bàn phím.  

Đơn giản vậy thôi là xong ✅.

## 🔄 Tùy chọn khác

Nếu bạn không chạy được file `.bat`, bạn có thể dùng 2 file `.reg` đi kèm để thay thế:

- **Disable Keyboard**
  ```reg
  Windows Registry Editor Version 5.00

  [HKEY_LOCAL_MACHINE\SYSTEM\CurrentControlSet\Services\i8042prt]
  "Start"=dword:00000004
📌 Nguồn & Ý tưởng

    Nội dung và ý tưởng được tham khảo, tổng hợp từ QuangHuyBlog:
    [Cách vô hiệu hóa bàn phím laptop đơn giản](https://quanghuypc.blogspot.com/2025/11/cach-vo-hieu-hoa-ban-phim-laptop-don-gian.html)
