Build + run docker: https://docs.docker.com/get-started/02_our_app/#build-the-apps-container-image

1. Chuan bi source code
```
    git clone https://github.com/docker/getting-started.git
```

2. Dockerfile
**2.1 Create file trong thu muc root cua du an**
```
   cd /path/to/app
   touch Dockerfile
```

**2.2 Edit file content**
```
   # syntax=docker/dockerfile:1  
   FROM node:18-alpine
   WORKDIR /app
   COPY . .
   RUN yarn install --production
   CMD ["node", "src/index.js"]
   EXPOSE 3000

```
3. build
Run trong thuc muc chua dockerfile
"." la thu muc hien tai

  ```
   docker build -t getting-started .
  ```