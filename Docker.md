Open Terminal or connect to Arch Linux via SSH. Then execute this command to install Docker 

```
pacman -S docker
```


Before you can use Docker on Arch Linux, you have to ```start``` and ```enable``` the Docker daemon using system:

```bash
$ systemctl start docker.service
```
To start on system boot:

```bash
$ systemctl enable docker.service
```

Add user to the docker group
```bash
$ sudo usermod -aG docker sayem
```

Logout and login as the user