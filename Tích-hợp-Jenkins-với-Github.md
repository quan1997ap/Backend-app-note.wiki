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



## 6. Install jenkin
https://github.com/jenkinsci/docker/blob/master/README.md

