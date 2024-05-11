# Docker-single-app
Link : https://github.com/quan1997ap/Backend-app-note/wiki/Docker-single-app

1. Tạo docker file
2. Build image từ docker file
```
   docker build -t getting-started .
```
3. Start an app container
```
 docker run -dp 127.0.0.1:3000:3000 getting-started
```