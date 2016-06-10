```
$ sudo docker run -ti --rm --name actinbox -p 8080:80 -v /home/fredowinz/actinbox/:/actinbox/ actinbox
$ sudo docker ps -a
$ sudo docker stop actinbox
$ sudo docker rm actinbox
$ sudo docker run -ti --rm --name actinbox -p 8080:80 -v /home/fredowinz/actinbox/:/actinbox/ actinbox
```

to open containers
```
docker exec -i -t <container> bash
```