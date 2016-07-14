## Sử dụng EasyApp cùng thay đổi source và deploy trên github.com

### **Với source code đã import rồi, cần Sync trong EasyApp trước khi Deploy. Với một máy mới cần thực hiện như bên dưới**

#### Bước 1: Import vào EasyApp 
![import-github](https://raw.githubusercontent.com/easywebhub/easyapp/master/documents/ewa-import-github.png)
 - Mở EasyApp
 - Import github site với repo bên trên và account có quyền write 

  

#### Bước 2: Install và watch
 1. Bấm vào ```PreView```  (hiện tại chỉ chạy tốt với các repo update mới nhất (lưu ý 2 file  ```gulpfile.js và package.json```
 -  Bấm vào ```Watch``` để chạy kết quả, nếu OK thì ```Open On Browser```
 -  ![wath-sucess](https://raw.githubusercontent.com/easywebhub/easyapp/master/documents/ewa-preview-watch.png)

#### Bước 3: bắt đầu Edit website
 1. Edit
 - Sync
 - Deploy sau khi hoàn thành sẽ thấy github link preview ```https://xxx.github.io/yyy``` ngay trên Close
 - ![deploy](https://raw.githubusercontent.com/easywebhub/easyapp/master/documents/ewa-deploy-to-github.png)
 - Check lại hiển thị trên github link, nhớ F5 để refresh
 
#### 
#### Bước 5: Nếu thực hiện Edit trên 2 máy, sau khi đã thực hiện bước 1 tới 2, lần tới muốn thực hiện tiếp, thì phải thực hiện ```Pull``` repo này trước khi bắt đầu bước 3.

### Nếu muốn deploy lên repo mới của riêng mình, thì thử như sau
 
#### Bước 1: xoa .git folder

#### Bước 2:  Install và Watch tương tự trên

#### Bước 3 Dùng EasyApp Init với 1 repo mới hoàn toàn 

#### Sync và Deploy và check lại trên repo mới

 