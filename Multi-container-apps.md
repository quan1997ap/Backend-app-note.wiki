## Muc dich
* There’s a good chance you’d have to scale APIs and front-ends differently than databases.
* Separate containers let you version and update versions in isolation.
* While you may use a container for the database locally, you may want to use a managed service for the database in production. You don’t want to ship your database engine with your app then.
* Running multiple processes will require a process manager (the container only starts one process), which adds complexity to container startup/shutdown.

## Container networking

## Install Docker Compose

https://docs.docker.com/compose/install/linux/
After installation, you should be able to run the following and see version information.

```
   docker compose version
```