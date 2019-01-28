There's two ways to preform a build 

1.
```
$ docker build [OPTIONS] path/to/Dockerfile
```
2. 
```
$ docker image build [OPTIONS] path/to/Dockerfile
```
Both will accomplish the same thing I've always preferred using docker build, but I use docker image build to help remember what it is I am trying to accomplish.  

Once you have created an image from a Dockerfile you can push it to Docker Hub, Amazon Elastic Container Registry, or Google Container Registry.  The latter two require different commands/configs for now here's how to log into Docker Hub.    
ps. You need an account on DockerHub or AWS/GCP to push to them just thought I should mention that.
```
$ docker login
```
Now you can tag your image in preparation to push to your image registry.
```
$ docker image tag web:latest thescott/web:latest
```
Here you are tagging web:latest with your docker hub username combined with your image name and tag as above for me that is thescott/web:latest this does not kill your old tagged image in fact if you ls your images you should see 
```
$ docker image ls
REPOSITORY          TAG                 IMAGE ID            CREATED             SIZE
web                 latest              408cd9ed0184        8 minutes ago       68.2MB
thescott/web        latest              408cd9ed0184        8 minutes ago       68.2MB
```
Once you confirm that you have your image tagged as you need it you can push the image to your registry 
```
$ docker image push thescott/web:latest
```
You should receive a confirmation that this completes pretty quickly.  After it's pushed you can confirm on DockerHub 

