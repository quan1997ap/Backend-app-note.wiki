Build + run docker: https://docs.docker.com/get-started/02_our_app/#build-the-apps-container-image

## 1. Chuan bi source code
```
    git clone https://github.com/docker/getting-started.git
```

## 2. Dockerfile
> **2.1 Create file trong thu muc root cua du an**
```
   cd /path/to/app
   touch Dockerfile
```

> **2.2 Edit file content**
```
   # syntax=docker/dockerfile:1  
   FROM node:18-alpine
   WORKDIR /app
   COPY . .
   RUN yarn install --production
   CMD ["node", "src/index.js"]
   EXPOSE 3000

```
## 3. Build new container image
Run trong thuc muc chua dockerfile
"." la thu muc hien tai

  ```
   docker build -t getting-started .
  ```


The docker build command uses the Dockerfile to build a new container image. You might have noticed that Docker downloaded a lot of “layers”. This is because you instructed the builder that you wanted to start from the node:18-alpine image. But, since you didn’t have that on your machine, Docker needed to download the image.

After Docker downloaded the image, the instructions from the Dockerfile copied in your application and used yarn to install your application’s dependencies. The CMD directive specifies the default command to run when starting a container from this image.

Finally, the -t flag tags your image. Think of this simply as a human-readable name for the final image. Since you named the image getting-started, you can refer to that image when you run a container.

The . at the end of the docker build command tells Docker that it should look for the Dockerfile in the current directory.


## 4. Start an app container
```
    docker run -dp 127.0.0.1:3000:3000 getting-started
```

The -d flag (short for --detach) runs the container in the background. The -p flag (short for --publish) creates a port mapping between the host and the container. The -p flag take a string value in the format of HOST:CONTAINER, where HOST is the address on the host, and CONTAINER is the port on the container. The command shown here publishes the container’s port 3000 to 127.0.0.1:3000 (localhost:3000) on the host. Without the port mapping, you wouldn’t be able to access the application from the host.


## 5. Get containers
```
   docker ps
```

## 6. Stop and remove
Use Docker Desktop or docker ps to get the ID and then
```
   docker rm -f <id>
```

## 7. Dive into the volume
https://docs.docker.com/get-started/05_persisting_data/
Where is Docker storing my data when I use a volume?
```
   docker volume inspect todo-db
```
