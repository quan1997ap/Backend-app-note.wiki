Build + run docker: https://docs.docker.com/get-started/02_our_app/#build-the-apps-container-image

## 1. Chuan bi source code
```
    git clone https://github.com/docker/getting-started.git
```

## 2. Dockerfile
### **2.1 Create file trong thu muc root cua du an**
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
## 3. build
Run trong thuc muc chua dockerfile
"." la thu muc hien tai

  ```
   docker build -t getting-started .
  ```


The docker build command uses the Dockerfile to build a new container image. You might have noticed that Docker downloaded a lot of “layers”. This is because you instructed the builder that you wanted to start from the node:18-alpine image. But, since you didn’t have that on your machine, Docker needed to download the image.

After Docker downloaded the image, the instructions from the Dockerfile copied in your application and used yarn to install your application’s dependencies. The CMD directive specifies the default command to run when starting a container from this image.

Finally, the -t flag tags your image. Think of this simply as a human-readable name for the final image. Since you named the image getting-started, you can refer to that image when you run a container.

The . at the end of the docker build command tells Docker that it should look for the Dockerfile in the current directory.
