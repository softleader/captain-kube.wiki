1. 下載 Captain Kube image.

```sh
$ docker pull hub.softleader.com.tw/captain-kube
```

2. 決定 `<installation_directory>`, 這也是未來執行 Captain Kube 的目錄, 如 `/.captain-kube`

```sh
$ mkdir /.captain-kube && cd /.captain-kube
```

3. 產生 configuration files.

```sh
$ docker run -it --rm -v "$(pwd)":/data hub.softleader.com.tw/captain-kube sh /initial.sh
```

在 `/<installation_directory>` 下就產生以下檔案:

- `hosts` - Kubernetes Master Node 的定義檔
- `docker-compose.yml` - 啟動 captain-kube 的描述檔

4. 修改 `/<installation_directory>/hosts`, 填入 `<XXX_IP_address> 及 `<XXX_參數>` 中以中括號 `<...>` 匡起來的變數

```
[uat]
<UAT_IP_address>

[uat:vars]
<UAT_參數>

[prod]
<PROD_IP_address>

[prod:vars]
<PROD_參數>

[registry]
<客戶端_Registry_IP_address>

[registry:vars]
<客戶端_Registry_參數>
```

5. 修改 `/<installation_directory>/docker-compose.yml`, 將檔案中的 `<path>` 填入 `<installation_directory>`

6. 啟動 Captain-Kube

```
$ docker-compose up -d
```

> 執行前起確保已經安裝好 [Docker Compose](https://github.com/softleader/captain-kube/wiki/Docker-Compose)
