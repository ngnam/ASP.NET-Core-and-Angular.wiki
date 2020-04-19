# SPAs, NWAs, and PWAs 

Để chứng minh làm thế nào ASP.NET Core và Angular có thể phối hợp với nhau tốt nhất, chắc chắn chúng ta không thể nghĩ gì tốt hơn là xây dựng một số dự án SPA nhỏ với hầu hết các tính năng của Ứng dụng web. Lý do cho một lựa chọn như vậy là khá rõ ràng: không có cách tiếp cận nào tốt hơn để hiển thị một số tính năng tốt nhất mà họ phải cung cấp hiện nay. Chúng tôi sẽ có cơ hội làm việc với các giao diện và mẫu hiện đại như HTML5 pushState API, webhooks, data transport-based requests, dynamic web Components, UI data bindings, and a stateless, AJAX-driven architecture, có khả năng hoàn hảo bao gồm tất cả những điều này. Chúng ta cũng sẽ sử dụng tốt một số tính năng NWA đặc biệt như service workers, web manifest files và nhiều hơn nữa.

Nếu bạn không hoặc chưa biết ý nghĩa của các định nghĩa và từ khóa trên này, đừng lo lắng điều đó, chúng ta sẽ khám phá các khái niệm này trong những phần tiếp theo, dành riêng để liệt kê các tính năng phù hợp nhất của các loại ứng dụng web sau đây:

## 1. Single-page application (SPAs)

Nói ngắn gọn, một SPA là một ứng dụng web-based để cung cấp trải nghiệm người dùng giống như một ứng dụng desktop.

Nếu chúng ta xem xét thực tế là tất cả các SPAs vẫn được phục vụ thông qua máy chủ web và do đó các trình duyệt web truy cập giống như bất kỳ trang web tiêu chuẩn nào khác, chúng tôi có thể dễ dàng hiểu được kết quả mong muốn đó chỉ có thể đạt được bằng cách thay đổi một số mẫu mặc định thường được sử dụng trong phát triển web, chẳng hạn như tải tài nguyên, quản lý DOM và điều hướng UI. Trong một SPA tốt, cả nội dung và tài nguyên - HTML, JavaScript, CSS, v.v. - đều được truy xuất trong một lần tải trang hoặc được tự động tìm nạp khi cần. Điều này cũng có nghĩa là trang không tải lại hoặc làm mới, nó chỉ thay đổi và điều chỉnh để đáp ứng với hành động của người dùng, thực hiện các cuộc gọi phía máy chủ khi cần thiết.

**Đây là một số tính năng chính được cung cấp bởi một SPA hiện nay:**

## 2.  
