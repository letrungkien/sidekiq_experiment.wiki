#### 2.Best Practices
  * Input đơn giản, nhẹ.
```ruby
user = User.first
AWorker.perform_async(user)
```
  Việc làm trên đã serialize cả một object, ở đây là `user`. Nếu như trong khi còn đang ở hàng chờ mà `user` bị thay đổi thì dẫn đến `AWorker` xử lý một object không còn tính vẹn toàn. Chỉ input `id` cho worker và tìm kiếm theo id đã truyền.
  Ngoài ra cũng không nên truyền các symbol, các đối tượng ruby phức tạp như Date, Time vì Sidekiq sẽ sử JSON.dump để truyền đến Redis và Redis sẽ sử dụng JSON.load để convert dữ liệu trở lại. Những tham số như vậy sẽ không đảm bảo được quá trình dump và load trở lại nguyên vẹn.
  Nên làm:
```ruby
user = User.first
AWorker.perform_async(user.id)
```

  * Job nên trả và giá trị không đổi và chạy trong **transaction**
  Không đổi là khi job được xử lý nhiều lần mà không làm thay đổi giá trị. Ví dụ như khi chạy lại vì lỗi, một job có thể chưa được xử lý hoàn toàn, trả về lỗi và được xử lý lại cho đến khi nó thành công. Minh họa đơn giản như bạn chuyển khoản: tiền tài khoản của bạn về tài khoản của người nhận

```ruby
def perform(sender_credit_card_id, receiver_credit_card_id, amount)
  sender_credit_card = CreditCard.find(sender_credit_card_id)
  receiver_credit_card = CreditCard.find(receiver_credit_card_id)
  sender_credit_card.charges(amount)
  receiver_credit_card.receives(amount)
end
```
  Điều gì xảy ra khi thẻ của người gửi đã trừ tiền nhưng thẻ của người nhận không nhận được tiền và gây ra lỗi làm cho người gửi bị mất n lần cho đến khi job hoàn thành. Ở đây nên sử dụng `transaction` để đảm bảo các thanh toán trên bị rollback khi xảy ra lỗi.
