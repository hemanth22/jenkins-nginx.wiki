Welcome to the jenkins-nginx wiki!

Dockerfile
```
FROM docker.io/jenkins/jenkins
MAINTAINER Hemanth BITRA<hemanthbitra@live.com>
USER root
RUN apt update;apt install nginx -y
EXPOSE 8080
EXPOSE 80
```

Command to execute:

`podman run -d -p 8081:80 -p 8080:8080 localhost/jenkins:nginx`