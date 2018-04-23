## Set up the installation environment

1. 下載 Captain Kube image.

```sh
$ docker pull hub.softleader.com.tw/captain-kube
```

2. 決定一個執行 Captain Kube 的目錄, 如 `/.captain-kube`

```sh
$ mkdir /.captain-kube && cd /.captain-kube
```

3. 產生 configuration files.

```sh
$ docker run -it --rm -v "$(pwd)":/data hub.softleader.com.tw/captain-kube sh initial.sh
```

在當前目錄 (如 `./captain-kube`) 下就會有以下檔案:

- `hosts` - Kubernetes Master Node 的定義檔
- `docker-compose.yml` - 啟動 captain-kube 的描述檔