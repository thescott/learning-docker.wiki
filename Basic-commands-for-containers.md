# Here's some commands for containers 

```
$ docker container ls 
```
Lists running containers on your machine adding -a shows stopped containers 

```
$ docker container run --name sillyname -it alpine:latest sh
```
Runs an Alpine container named sillyname and connects you to bash.

**Ctrl** **+** **PQ** 

This key combo when executed in a running container will let you exit the container without stopping it.  

You can set your Docker container to always restart here's an example 
```
$ docker container run -d --name sillyname --restart always alpine:latest whoami
```
The --restart feature with always will restart your container when the docker daemon exists and restarts.  

Expose ports which is a must for web services 
```
$ docker container run -d --name sillyname -p 80:8080 thescott/web
```
Breaking that command down, we will be running a container in the background (detached) naming the container sillyname opening up port 80 which is forwarded to port 8080 on the container itself pulling from an image on docker hub by me