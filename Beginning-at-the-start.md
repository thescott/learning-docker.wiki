Here I go starting at what I feel is the begining.  After a fresh install of Docker, you will have no images or containers.  The following is an example of how to pull, run and interact with a container.  

```
$ docker container run --name sillyname -it alpine:latest sh
```

Now I will break down the command **docker** is the start of our command followed by **container run**.  To run (start) a container docker needs more information on how to do that.  

I started with naming the container to be built.  Because I am creative, I've called it sillyname (**--name sillyname**).  After the name is **-it**, this allows you to interact with the container that is started.  The image **alpine:latest** alpine is the name of the image and latest is the tag.  Finally, **sh** is a Linux command we are running.  


![](https://github.com/thescott/learning-docker/blob/master/Screen%20Shot%202018-06-05%20at%204.20.28%20PM.png?raw=true)

If everything worked properly you should see something like the above screenshot.  