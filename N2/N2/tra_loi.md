Bài N2

1) Chiều cao phần đầu trang (.site-header):
- ở 390 px: 168 px
- ở 768 px: 113.6 px
- ở 1024 px: 72 px
- ở 1280 px: 72 px

2) Bề rộng nhỏ nhất từ 768 px mà ba khối nằm gọn một hàng:
- Kéo từ 768 px lên thì tới 800 px cả ba khối (tên Lông Vũ, ô tìm sân, thanh điều hướng) mới nằm gọn trên 1 hàng, lúc đó chiều cao phần đầu trang giảm xuống 72 px.
- Lý do số này khác 768: ở 768 px CSS đã chuyển sang xếp hàng ngang nhưng có dùng flex-wrap: wrap nên hết chỗ là xuống dòng. Tổng bề rộng của ba khối cộng với 2 khoảng cách gap (1rem mỗi khoảng) và vùng đệm padding trái phải (1rem mỗi bên) vào khoảng 799.4 px, lớn hơn 768 px nên thanh liên kết bị đẩy xuống dòng dưới. Phải kéo rộng tới 800 px mới đủ chỗ cho cả ba khối nằm chung một hàng.
