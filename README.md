# Sửa bảng điều phối buồng phòng và nối hai hộp xác nhận
[XEM BÀI LÀM Ở ĐÂY](https://www.figma.com/design/BJSZN709kgTZgVS84E4Guq/HCM-KS26-CNTT1_IT103_Session08_Ex03?node-id=0-1&t=Vin4Mvd6WnxYXsHQ-1)

### Ảnh bảng phòng sau bước 1
<img width="1237" height="673" alt="image" src="https://github.com/user-attachments/assets/e61e233c-67cb-464c-aff3-54435d0d6f67" />

### Ảnh tab Prototype của 2 nối
<img width="1236" height="674" alt="image" src="https://github.com/user-attachments/assets/11d7bf47-dd3c-41b3-aee8-fc913fe36b05" />
<img width="1238" height="674" alt="image" src="https://github.com/user-attachments/assets/2c6295f5-6546-479f-9351-792381bcb213" />

1. Phòng 402: khách đến 09:00, giá 1.500.000đ, cọc 500.000đ. Phụ thu bao nhiêu? Tổng bao nhiêu? Còn phải thu bao nhiêu?
- Khách nhận phòng sớm phụ thu 30%: 1.500.000đ x 30% = 450.000đ
- Tổng tiền: 1.500.000đ + 450.000đ = 1.950.000đ
- Tiền phải thu còn lại: 1.950.000đ - 500.000đ tiền cọc = 1.450.000đ
2. BK-9002 hủy trước 40 giờ, cọc 300.000đ: hoàn bao nhiêu? Đơn BK-9001 hủy trước 80 giờ, cọc 500.000đ: hoàn bao nhiêu?
- BK-9002 hủy trước 40 giờ vi phạm quy tắc "Dưới 72 giờ: không hoàn" của khách sạn nên không được hoàn lại tiền cọc.
- Đơn BK-9001 hủy trước 80 giờ, theo quy tắc "Hủy từ 72 giờ trở lên trước giờ nhận phòng: hoàn 100% cọc" của khách sạn nên được hoàn lại 500.000đ
3. Vì sao phòng 501 cần khóa nút Bàn giao, không chỉ đổi chữ trạng thái?
- Vì “Chờ dọn” cho lễ tân biết tình trạng phòng, còn khóa nút “Bàn giao” ngăn lễ tân giao nhầm phòng chưa sẵn sàng.
- Nếu chỉ đổi chữ trạng thái mà nút vẫn bấm được, lễ tân vẫn có thể mở luồng xác nhận và bàn giao nhầm.
