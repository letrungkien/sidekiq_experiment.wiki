#### 2.Xây dựng ứng dụng
  Muốn sử dụng sidekiq thì việc đầu tiên chúng ta cần làm đó là cài đặt Redis.
  Redis đóng vai trò là nơi lưu trữ công việc cho Sidekiq.
  Tìm hiểu thêm về Redis ở [đây](http://redis.io/topics/quickstart)

  Cài đặt Redis trên ubuntu:

```
wget http://download.redis.io/redis-stable.tar.gz
tar xvzf redis-stable.tar.gz
cd redis-stable
make
```
  Thêm sidekiq vào Gemfile của ứng dụng:
```ruby
gem "sidekiq"
```
  Sau đó chạy `bundle install` để lấy gem về.
  sidekiq có thể được cấu hình bằng cách taọ file `config/sidekiq.yml` và cài đặt các biến tùy chỉnh:
  - **verbose**: hiển thị log nhiều thông tin hơn.
  - **concurrency**: số lượng threads xử lý trong 1 process. Mặc định là 25
  - **pidfile**: nơi lưu trữ file thông tin process id
  - **logfile**: nơi lưu trữ log file
  - **queues**: hàng chờ. Mặc định sidekiq sử dụng hàng chờ(queue) có tên là `default`. Mỗi hàng chờ có trọng số(weight) riêng. Trọng số càng lớn thì độ ưu tiên càng cao. Ví dụ: hàng chờ có trọng số là 4 sẽ được kiểm tra gấp đôi so với hàng chờ có trọng số là 2.

  Sample sidekiq config:
```
#config/sidekiq.yml
:verbose: false
:pidfile: ./tmp/pids/sidekiq.pid
:logfile: ./log/sidekiq.log
:concurrency: 5
:queues:
  - [default, 5]
  - [message, 3]
development:
  :verbose: true
staging:
  :concurrency: 15
production:
  :concurrency: 25
```
  Giờ ta sẽ tạo một ứng dụng cho phép người dùng gửi tin nhắn đến cho người dùng khác.
  Chúng ta cần có 2 model là User và Message. User có method là `send_message`
```ruby
#config/routes.rb
  resources :users
  resources :messages

#app/models/user.rb
class User < ActiveRecord::Base
  has_many :messages, class_name: Message.name, foreign_key: :sender_id
  scope :sendable_users, ->(user_id){where.not id: user_id}

  def send_message receiver_id, content
    self.messages.create receiver_id: receiver_id, content: content
  end
end

#user's attributes
User(name: string)

#app/models/message.rb
class Message < ActiveRecord::Base
  belongs_to :sender, class_name: User.name, foreign_key: :sender_id
end

#message's attributes
Message(id: integer, content: string, sender_id: integer, receiver_id: integer)
```

  Redis config:
```ruby
#config/redis.yml
development:
  host: "localhost"
  port: "6379"
```

  Ngoài ra cần thêm một file initializer để sidekiq biết phải lưu các xử lý vào đâu của redis server.
```ruby
rails_root = Rails.root || File.dirname(__FILE__) + "/../.."
rails_env = Rails.env || "development"

redis_config = YAML.load_file "#{rails_root.to_s}/config/redis.yml"
redis_config.merge! redis_config.fetch rails_env, {}
redis_config.symbolize_keys!

Sidekiq.configure_server do |config|
  config.redis = {
    url: "redis://#{redis_config[:host]}:#{redis_config[:port]}/0",
    namespace: "sidekiq_#{Rails.env}"
  }
end

Sidekiq.configure_client do |config|
  config.redis = {
    url: "redis://#{redis_config[:host]}:#{redis_config[:port]}/0",
    namespace: "sidekiq_#{Rails.env}"
  }
end
```
  Vậy là xong phần thiết lập cho sidekiq và redis.
  Một việc cần thiết nữa là viết một file `Worker` để miêu tả xử lý.
  [Redis] lưu trữ công việc
  [Sidekiq] ra lệnh cho các Worker làm vịêc
  [Worker] làm công việc được giao từ sidekiq

  Tạo folder `workers` trong `app`
```ruby
#app/workers/message_worker.rb
class MessageWorker
  include Sidekiq::Worker
  sidekiq_options queue: :message #tên này đựơc định nghĩa trong queues của sidekiq.yml
  sidekiq_options retry: 5

  def perform sender_id, receiver_ids, message_content
    sender = User.find sender_id
    Message.transaction do
      receiver_ids.each do |recipient|
        sender.send_message recipient, message_content
      end
    end
  end
end
```
  Bật sidekiq và redis-server lên bằng cách mở 2 tab của terminal
```
terminal 1:
panda~/Documents/Framgia/monthly_report/sidekiq_experiment (master)$ sidekiq

terminal 2:
panda~/Documents/Framgia/monthly_report/sidekiq_experiment (master)$ redis-server
```

  Giao diện trang show của user. User có thể gửi tin nhắn đến các user còn lại và hẹn giờ gửi. Có thể chọn `0` phút để gửi ngay lập tức.
![User show](https://github.com/letrungkien/sidekiq_experiment/blob/master/app/assets/images/user_show.png "User show page")

  Để kiểm tra chúng ta có thể xem log file trực tiếp bằng lệnh này trong terminal:
```
tail -f path/to/sidekiq.log
```
  Có thể hẹn giờ cho job được chạy
  Trong 10 phút tới:
```ruby
MyWorker.perform_in(10.minutes, some_arguments)
```
  Vào đúng một thời điểm
```ruby
MyWorker.perform_at(timestamp, some_arguments)
```