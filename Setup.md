
## docker-machine
Create your docker machine first using this command:

```
docker-machine create -d virtualbox --virtualbox-disk-size 100000 --virtualbox-cpu-count 4 --virtualbox-memory 4096 dnd
```

## docker-compose

To build the images

```
docker-compose build
```

To run the services

```
docker-compose up
```

To check service status

```
c ps
 Name             Command             State    Ports
----------------------------------------------------
api      node index.js                Exit 0
client   echo hello from dnd client   Exit 0
```




## notes

I used docker version 1.12.0. Here is detailed version info.

```
docker version
Client:
 Version:      1.12.0
 API version:  1.24
 Go version:   go1.6.3
 Git commit:   8eab29e
 Built:        Thu Jul 28 23:54:00 2016
 OS/Arch:      darwin/amd64

Server:
 Version:      1.12.1
 API version:  1.24
 Go version:   go1.6.3
 Git commit:   23cf638
 Built:        Thu Aug 18 17:52:38 2016
 OS/Arch:      linux/amd64
```
