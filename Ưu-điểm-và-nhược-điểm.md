### Ưu điểm
  * Cực nhanh và wokers rất nhẹ
  * Port code từ Resque rất dễ dàng
  * Riêng biệt khỏi các loại code khác (model, controller, etc..)
  * Nhờ sự riêng biệt, nên chức năng của worker được thể hiện rõ ràng ở tên của class

### Nhược điểm
  * Khó hơn delayed_job
  * Sử dụng các thư viện thread-safe và phải viết thread-safe code