> 若客戶端有網路, 請直接參考 [官方文件](https://docs.docker.com/compose/install/) 安裝最新版本 Docker Compose

1. Copy Docker Compose:

```sh
$ docker run -it --rm -v "$(pwd)":/usr/local/bin hub.softleader.com.tw/captain-kube cp /docker-compose /data
```

2. Apply executable permissions to the binary:

```sh
$ sudo chmod +x /usr/local/bin/docker-compose
```

3. Test the installation.

```sh
$ docker-compose --version
docker-compose version 1.21.0, build 1719ceb
```