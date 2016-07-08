## Sử dụng EasyApp cùng thay đổi source và deploy trên github.com

### **Với source code đã import rồi, cần Sync trong EasyApp trước khi Deploy. Với 
một máy mới cần thực hiện như bên dưới**

#### Bước 1: Import vào EasyApp
 - Mở EasyApp
 - Import github site với repo bên trên và account có quyền write 
 - Check lại là sau khi import,  gh-pages branch của repo trên sẽ null, khiến cho ```https://easywebhub.github.io/medihub/``` bị lỗi

#### Bước 2: Install và watch
 - Sử dụng commandline để install và watch
 - Nếu bị báo lỗi ở dòng ```sass``` khi ```wathc```, đọc lỗi và nếu lỗi ở ```sass``` thì chạy lệnh ```npm rebuild node-sass```
 - Preview site sau khi watch

#### Bước 3: Synch and Deploy
 - Synch lên gitaccount
 - Deploy lên sau đó, check lại gh-pages branch có đủ file giống như trong thư mục ```build```
 - check lại Link ```https://easywebhub.github.io/medihub/``` thấy hiển thị là OK

#### Bước 4: bắt đầu Edit website
 - Edit
 - Sync
 - Deploy

#### 
#### Bước 5: Nếu thực hiện Edit trên 2 máy, sau khi đã thực hiện bước 1 tới 3, lần tới muốn thực hiện tiếp, thì phải thực hiện ```Pull``` repo này trước khi bắt đầu bước 4.

### Nếu muốn deploy lên repo mới của riêng mình, thì thử như sau
 
#### Bước 1: xoa .git folder

#### Bước 2:  Install và Watch tương tự trên

#### Bước 3 Dùng EasyApp Init với 1 repo mới hoàn toàn 

#### Sync và Deploy và check lại trên repo mới

 