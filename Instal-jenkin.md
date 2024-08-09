## 1. Instal jenkin


**1.1. Setup jenkin**

**pull image**: https://hub.docker.com/r/jenkins/jenkins
```
docker pull jenkins/jenkins:lts-jdk17
```

**run container**: https://github.com/jenkinsci/docker/blob/master/README.md
```
docker run -p 8080:8080 -p 50000:50000 --restart=on-failure -v jenkins_home:/var/jenkins_home jenkins/jenkins:lts-jdk17
```


**1.2. Active jenkin**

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

![image](https://github.com/user-attachments/assets/1e738729-e205-4965-8154-bbeedaffabca)

![image](https://github.com/user-attachments/assets/400bd6d1-07c1-48cd-9bf4-b483b0c60fa6)


**1.3. Kết quả**
![image](https://github.com/user-attachments/assets/5b356fea-8e54-422b-854f-43feb71f6777)



## 1.4. Login jenkin
```
username: quannt2
password: 12345678aA@
fullname: os_rikkei_quannt2
Jenkins URL https://d2d4-118-70-184-62.ngrok-free.app/
```

## 1.5. Reload jenkin
http://localhost:8080/safeRestart
