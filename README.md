# CICD-1 Order Service - Lab 7 (Docker)

![Catalog and Order Docker images](images/docker-images.png)

Catalog Product retrieved after `docker compose down` then `docker compose up -d`: **ID 1, "Keyboard"** (price 79.99, category Accessories).

## Reflection

**Why must Maven package run before `docker build`?**
The Dockerfile only copies an existing JAR from `target/` into the image (`COPY target/cicd1-order-service-0.0.1-SNAPSHOT.jar app.jar`). It does not compile anything, so without `mvn clean package` there is no JAR to copy and the build fails.

**What is the difference between an image and a running container?**
An image is the read-only package (Java runtime plus the JAR) built from the Dockerfile. A container is a running instance of that image. One image can start many containers.

**What does `8082:8082` mean? Does `EXPOSE 8082` alone make the app accessible from Windows?**
It maps host port 8082 to container port 8082 (`host:container`). `EXPOSE` only documents the port; without `-p 8082:8082` the app is not reachable from Windows.

**Why might a Feign request to `localhost:8081` fail when Order runs in its own container?**
Inside the container, `localhost` is the container itself, not the Windows host or the Catalog container. Nothing listens on 8081 there, so the call fails.

**Why did the Catalog Product survive `docker compose down` and `up -d`? What would happen with in-memory H2?**
H2 writes its files to `/app/data`, which is the named volume `catalog_data`. `down` removes the container but keeps the volume, so the new container reopens the same data. An in-memory H2 database lives only in the container's memory and would be empty after `down`.
