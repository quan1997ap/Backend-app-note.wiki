Tích hợp Jenkins với Github: https://www.youtube.com/watch?v=vaOROl_HYYs

# 1. Các bước tích hợp
![image](https://github.com/user-attachments/assets/d3deaaa9-454c-497a-9ff0-113f00ce8061)

## 1.1.ngrok public jenkin
Public local host 8080 ra internet để github có thể truy cập đc

Cách tích hợp: 
https://github.com/quan1997ap/angular-app-note/wiki/S%E1%BB%AD-d%E1%BB%A5ng-ngrok-cho-d%E1%BB%B1-%C3%A1n-t%E1%BB%AB-localhost-ra-ngo%C3%A0i-internet

Kết quả: https://d2d4-118-70-184-62.ngrok-free.app/github-webhook/


## 1.2.Cấu hình webhook github

Payload URL: ngrok public  url + /github-webhook/

```
https://d2d4-118-70-184-62.ngrok-free.app/github-webhook/
```

![image](https://github.com/user-attachments/assets/5a6b16fb-c44b-4529-8a50-6d798c2e0d97)

![image](https://github.com/user-attachments/assets/49cf783e-e9b3-46ca-a871-00e616da2001)



## 1.3 Setup jenkin 

**Chọn new item**

![image](https://github.com/user-attachments/assets/096f3aaa-5f29-4b60-89f4-8018e9b7609e)

**Nhập tên + Chọn free style**

![image](https://github.com/user-attachments/assets/af3c7161-c90c-4ce3-8299-38d242097059)


**Nhập Mô tả  và thông tin webhook + Nhánh**

![image](https://github.com/user-attachments/assets/c9da0553-998a-4825-85e6-66c4476803f4)

Source Code Management => Git => Repository URL

![image](https://github.com/user-attachments/assets/1749f005-1e68-4084-bb28-005ac8e1cf19)


Build Triggers => GitHub hook trigger for GITScm polling

![image](https://github.com/user-attachments/assets/24293253-00b7-410a-a328-26116af426e0)



## 1.4 Build và check kết quả

![image](https://github.com/user-attachments/assets/6b2753df-2e3d-4a87-a82f-49bb2848284e)
![image](https://github.com/user-attachments/assets/68bfd3e6-4aa1-409a-9dd3-b04cbdb038cd)


```
docker exec -it cfac0fbcd332 /bin/bash
cd /var/jenkins_home/workspace/
```
Kiểm tra code đã được pull về chưa?
