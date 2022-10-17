# The issue with debugging github actions
It is sometimes tricky to debug github actions via the web interface. There is no (easy) way to access the ubuntu docker container while the actions are running. 

Some tools have been developed to solve this issue. Example solutions are:
- [act](https://github.com/nektos/act)
- SSH access with [tmate](https://github.com/mxschmitt/action-tmate)
- [Foresight](https://app.runforesight.com/)

However it is also possible to simpy set up a local ubuntu container with the same configurations as the remote Github container and debug the issue that way. This guide will cover this solution.

# Setting up a local ubuntu container
Execute these lines one by one.
```
docker run -it --name github_simulation -v $HOME/PycharmProjects/ddueruem-web:/ddueruem-web -d ubuntu:latest /bin/bash
docker exec -u root -t -i github_simulation /bin/bash
```

This should create a container with name `github_simulation` and also mount the directory `../ddueruem-web` into the directory `./ddueruem-web`. You will then enter the container as `root` user.

# installing all the stuff in the container
Execute these lines one by one.
```
cd ddueruem-web/frontend
apt update && apt upgrade
apt install sudo
sudo apt-get update
sudo apt-get install python3.10
sudo apt install python3-pip
```

# Setting up the server
Execute these lines one by one.

### File copying and requirements installation
```
mv '../backend/ddueruemweb/.env.testing' '../backend/ddueruemweb/.env'
cd ../backend
pip install -r requirements.txt
```

### Running Django migrations
```
python manage.py makemigrations -> causes error
```
I get an error ( File "/usr/local/lib/python3.10/dist-packages/docker/transport/unixconn.py", line 30, in connect
    sock.connect(self.unix_socket)
FileNotFoundError: [Errno 2] No such file or directory), probably caused by this: https://github.com/docker/docker-py/issues/2102