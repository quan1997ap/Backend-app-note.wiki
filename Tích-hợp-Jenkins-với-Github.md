Tích hợp Jenkins với Github: https://www.youtube.com/watch?v=vaOROl_HYYs


## 1. Instal jenkin

**1.1. Setup jenkin**
https://viblo.asia/p/cicd-p1-install-jenkins-with-docker-XL6lA6zp5ek


**1.2. Active jenkin**
![image](https://github.com/user-attachments/assets/1e738729-e205-4965-8154-bbeedaffabca)

![image](https://github.com/user-attachments/assets/400bd6d1-07c1-48cd-9bf4-b483b0c60fa6)

```
// 1. Xem danh sách container
docker ps

// 2. Access vào jenkin
docker exec -it 78fbd15603e5 /bin/bash

// 3. Lấy password
cat /var/jenkins_home/secrets/initialAdminPassword

=> 20744e5e2ecd4a2d8641364063e743d9

// 3. Exit docker container
exit
```

**1.3. Kết quả**
![image](https://github.com/user-attachments/assets/5b356fea-8e54-422b-854f-43feb71f6777)

## 2. Các bước tích hợp
![image](https://github.com/user-attachments/assets/d3deaaa9-454c-497a-9ff0-113f00ce8061)

## 3.ngrok
Public local host 8080 ra internet để github có thể truy cập đc

Cách tích hợp: 
https://github.com/quan1997ap/angular-app-note/wiki/S%E1%BB%AD-d%E1%BB%A5ng-ngrok-cho-d%E1%BB%B1-%C3%A1n-t%E1%BB%AB-localhost-ra-ngo%C3%A0i-internet

## 4.ngrok setting jenkin github web hook
https://d2d4-118-70-184-62.ngrok-free.app/github-webhook/


## 5. Login jenkin
```
username: quannt2
password: 12345678aA@
fullname: os_rikkei_quannt2
Jenkins URL https://d2d4-118-70-184-62.ngrok-free.app/
```

## 6. Install jenkin
https://github.com/jenkinsci/docker/blob/master/README.md

