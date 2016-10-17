
EasyWeb based on three important trends:
 
+ NoSQL: Content Model (replaced for database) 
  + content of website is defined by Content Model and saved in Json format files without database system
  + content corresponding with layout

+ Static Generator
  + webpage and other assets is pre-built by EasyWeb
  + monitor the change and generate real time

+ Micro services:  dynamic API services
  + stateless API services clarified by dynamic features of websites
  + internal and 3rd party services


### Content Model:

Nội dung (Content) là phần quan trọng nhất trong website, nhưng hiện tại đang lưu trữ trong các hệ thống database. Đây là phần ảnh hưởng nhất tới phát triển và vận hành sau này. 

> Content Model, lưu trữ nội dung không sử dụng hệ thống database, là giải pháp được EasyWeb đưa ra mang lại những lợi ích rất to lớn:

![](https://github.com/easywebhub/easyapp/blob/semantic-ui/documents/dynamic-websites.png?raw=true)
![](https://github.com/easywebhub/easyapp/blob/semantic-ui/documents/ew-static-generator.png?raw=true)

#### Nội dung tùy biến theo từng website: 
  + nội dung được định nghĩa dễ dàng và lưu trữ ở dạng Content Model (theo cấu trúc json) trong từng file riêng biệt.
  + việc định nghĩa thực hiện dễ dàng, nhanh chóng bằng ứng dụng EasyBuilder. Và nhất là rất dễ thực hiện, không cần kiến thức, kĩ năng về Database. 

#### Vận hành website
  + Giảm bớt công đoạn vận hành, giám sát hệ thống database. Một hệ thống rất dễ gặp vấn đề vận hành và công sức bảo mật
  + Không cần tài nguyên cho hệ thống database.

### Static Generator 

Vận hành các back-end code như PHP, C#, Java là hoạt động tốn nhiều tài nguyên nhất của Web Servers.
Thời gian cho mỗi request, tốc độ kết nối với hệ thống database là yếu tố quan trọng nhất ảnh hưởng tới tốc độ xử lý,
khả năng đáp ứng nhiều request đồng thời của Web Servers.

> Sử dụng các file HTML, CSS, JS được tạo sẵn bởi Static Generator sẽ loại bỏ việc xử lý, kết nối dữ liệu mà Web Servers phải thực hiện cho từng request của người truy cập

![](https://github.com/easywebhub/easyapp/blob/semantic-ui/documents/ew-static-generator.png?raw=true)

#### Lợi ích cho người xem
+ Tốc độ đáp ứng: Static Generator giúp cho websites đáp ứng người dùng nhanh nhất 
+ Khả năng đáp ứng: Tăng lượng người truy cập tại từng thời điểm

#### Chi phí vận hành
+ Tối ưu tối đa webserver vận hành: CPU của web servers được tối ưu < 10%
+ Thân thiện với môi trường ở quy mô toàn thế giới: 
  + giúp giảm thiểu nhiệt lượng tỏa ra, đồng nghĩa với tối ưu chi phí vận hành hệ thống điều hòa ở datacenter. 
  + 
+ Chi phí bảo trì, giám sát vận hành, bảo mật website

### Dynamic API services

Ngoài việc cung cấp thông tin, website còn có nhiều tính năng tương tác với người xem, tùy theo mục đích hoạt động như trang blog, trang diễn đàn, trang bán hàng eCommerce, ... cũng như tùy biến theo yêu cầu cụ thể. Mỗi website có nhu cầu cần phát triển riêng, không một framework xây dựng website hiện tại như Wordpress, Drupal, Magento, Shopify, ... có thể đáp ứng.

> EasyWeb áp dụng xu hướng micro services, chia nhỏ các yêu cầu để đáp ứng bởi từng services nhỏ, cho phép tích hợp các services sẵn có, hoặc các services riêng tùy theo từng websites. Với cách thức này, EasyWeb cho phép đáp ứng được như cầu hiện tại, cũng như khả năng mở rộng website trong tương lai

![](https://github.com/easywebhub/easyapp/blob/semantic-ui/documents/ew-api-microservices.png?raw=true)

#### Phát triển website mới
 + Rất nhiều services miễn phí hoặc chi phí thấp do EasyWeb (hoặc các đối tác khác) cung cấp
 + Dễ dàng mở rộng tính năng bằng cách tích hợp các services có sẵn. 
 + Công nghệ mới giúp xây dựng services riêng với chi phí thấp nhưng hoạt động tối ưu

#### Chuyển đổi, tối ưu website có sẵn
 + Chuyển đổi dễ dàng, không phụ thuộc công nghệ đang áp dụng.
 + Kế thừa lại các tính năng đã có bằng cách chuyển đổi hệ thống sang dạng stateless API services
 + Thay thế các tính năng hoạt động chưa tốt bằng các services tối ưu hơn 

### References

#### Energy of Data Centers
 + http://www.internetlivestats.com/total-number-of-websites/
 + [Here’s How Much Energy All US Data Centers Consume](http://www.datacenterknowledge.com/archives/2016/06/27/heres-how-much-energy-all-us-data-centers-consume/)
 + [OUR WORK
America's Data Centers Consuming and Wasting Growing Amounts of Energy](https://www.nrdc.org/resources/americas-data-centers-consuming-and-wasting-growing-amounts-energy)

#### Microservices
 + https://www.nginx.com/blog/introduction-to-microservices
 + https://opensource.com/resources/what-are-microservices
 + https://azure.microsoft.com/en-us/documentation/articles/service-fabric-overview-microservices

### Tầm nhìn
> Năng lượng sử dụng cho các datacenter đang là vấn đề nhứt nhối toàn cầu. Bên cạnh các giải pháp cải tiến công nghệ, CPU mạnh hơn, tiết kiệm điện hơn, thì với hàng tỉ website trên thế giới hiện nay, tối ưu cách chúng hoạt động, tiêu thụ năng lượng sẽ cải thiện đáng kể tình hình. Và EasyWeb tự hào là giải pháp đi đầu cho sứ mệnh này. [(*)](https://github.com/easywebhub/easyapp/wiki/EasyWeb,-a--revolution-framework-of-future-websites#energy-of-data-centers)
