# What is it?

Initially it was just a Python script, a wrapper on top of Linux Containers with more Functions and Capabilities:
* package and run an application in a loosely isolated environment called a container
* Application, instead of machine
* Build containers with dependencies from source code 
* Tracks version, git-style
* a container can be used as a base for a new container
* public and private repositories of images
* API to automate and customize containers --> Salt, Mesos, Jenkins,...


# Docker
docker client -> RESTful API -> docker daemon (dockerd)

```
cat /etc/*release
CentOS Linux release 7.8.2003 (Core)
```

## Installing

Install dependencies and docker community edition
```
sudo yum install -y yum-utils lvm2 device-mapper-persistent-data
sudo yum-config-manager --add-repo https://download.docker.com/linux/centos/docker-ce.repo
sudo yum install docker-ce
```

Enable Docker service and start
```
sudo systemctl enable docker
sudo systemctl start docker
```

Enable user
```
sudo usermod -a -G docker cloud_user
grep docker /etc/group
  docker:x:993:cloud_user
# logout + login
```

## Using Docker

```
docker run hello-world:latest
docker ps
docker ps -a
docker image ls
```

## Images

```
# Pulling/downloading new image
docker image pull alpine:latest

docker images
REPOSITORY          TAG                 IMAGE ID            CREATED                                              SIZE
alpine              latest              f70734b6a266        3 weeks ago                                          5.61MB

# checking image history
docker history alpine
IMAGE               CREATED             CREATED BY                                      SIZE                COMMENT
f70734b6a266        3 weeks ago         /bin/sh -c #(nop)  CMD ["/bin/sh"]              0B
<missing>           3 weeks ago         /bin/sh -c #(nop) ADD file:b91adb67b670d3a6f…   5.61MB
```

```
docker image pull httpd

docker images
REPOSITORY          TAG                 IMAGE ID            CREATED             SIZE
httpd               latest              a8a9cbaadb0c        29 hours ago        166MB

docker history httpd
IMAGE               CREATED             CREATED BY                                      SIZE                COMMENT
a8a9cbaadb0c        29 hours ago        /bin/sh -c #(nop)  CMD ["httpd-foreground"]     0B
<missing>           29 hours ago        /bin/sh -c #(nop)  EXPOSE 80                    0B
<missing>           29 hours ago        /bin/sh -c #(nop) COPY file:c432ff61c4993ecd…   138B
<missing>           29 hours ago        /bin/sh -c #(nop)  STOPSIGNAL SIGWINCH          0B
<missing>           29 hours ago        /bin/sh -c set -eux;   savedAptMark="$(apt-m…   60.9MB
<missing>           29 hours ago        /bin/sh -c #(nop)  ENV HTTPD_PATCHES=           0B
<missing>           29 hours ago        /bin/sh -c #(nop)  ENV HTTPD_SHA256=a497652a…   0B
<missing>           29 hours ago        /bin/sh -c #(nop)  ENV HTTPD_VERSION=2.4.43     0B
<missing>           29 hours ago        /bin/sh -c set -eux;  apt-get update;  apt-g…   35.4MB
<missing>           29 hours ago        /bin/sh -c #(nop) WORKDIR /usr/local/apache2    0B
<missing>           29 hours ago        /bin/sh -c mkdir -p "$HTTPD_PREFIX"  && chow…   0B
<missing>           29 hours ago        /bin/sh -c #(nop)  ENV PATH=/usr/local/apach…   0B
<missing>           29 hours ago        /bin/sh -c #(nop)  ENV HTTPD_PREFIX=/usr/loc…   0B
<missing>           31 hours ago        /bin/sh -c #(nop)  CMD ["bash"]                 0B
<missing>           31 hours ago        /bin/sh -c #(nop) ADD file:ca8f84daab6688a5d…   69.2MB
```

We can compare history with image Dockerfile