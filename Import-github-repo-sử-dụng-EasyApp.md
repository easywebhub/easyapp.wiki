### Các bước thực hiện

Áp dụng cho repo có sẵn của MediHub https://github.com/easywebhub/medihub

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