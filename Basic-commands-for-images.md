# Here's some basic Docker commands 

```
$ docker image pull alpine
```
This command will pull the requested image (alpine) from Docker hub or your current configured image repo 

```
$ docker image ls 
```
Lists all downloaded/cached docker images

```
$ docker image inspect ubuntu
```
Displays the image metadata and layers in the example for Ubuntu

```
$ docker image rm ubuntu
```
Removes an image from your local cache 

```
$ docker image rm $(docker image ls -q) -f
```
This will remove all images from your cache using the output of image ls -q with -f being force 

Example of ls -q 

```
$ docker image ls -q
1d9c17228a9e
3f53bb00af94
```

# Trying to remove an image that is in use by a container can and will cause errors/problems 