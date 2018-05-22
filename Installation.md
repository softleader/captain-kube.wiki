## Prerequisites

- 已安裝 Docker

## Install

1. 下載 Captain Kube image.

	```sh
	$ docker pull softleader/captain-kube

	# or 

	$ docker pull hub.softleader.com.tw/captain-kube
	```

	> 以下所以指令 `softleader/captain-kube` 均可用 `hub.softleader.com.tw/captain-kube` 取代

1. 決定/建立 `<installation_directory>` 並 cd 到開目錄, 如 `/.captain-kube`

	```sh
	$ mkdir /.captain-kube && cd /.captain-kube
	```

1. 在 `/<installation_directory>` 下產生 configuration files.

	```sh
	$ docker run -it --rm -v "$(pwd)":/data softleader/captain-kube \
		sh /initial.sh
	```

	- `hosts` - Kubernetes Master Node 的定義檔
	- `daemon.yaml` - captain-kube 的設定檔, 參考 [檔案說明](https://github.com/softleader/captain-kube/wiki/Daemon.yaml).
	- `docker-compose.yml` - 啟動 captain-kube 的描述檔
	- `upgrade.sh` - captain-kube 的更新 shell
	- `auth/` - http server 的設定檔, 參考 [Auth](https://github.com/softleader/captain-kube/wiki/Auth) 章節說明.

1. 修改 `/<installation_directory>/hosts`, 填入 `<XXX_IP_address>` 及 `<XXX_參數>` 中以中括號 `<...>` 匡起來的變數, 參考 [Hosts](https://github.com/softleader/captain-kube/wiki/Hosts) 檔案說明.
1. 如果你希望設定帳密登入後才能使用, 或希望開啟 SSL 連線, 則修改 `/<installation_directory>/auth/` 下的檔案, 參考 [Auth](https://github.com/softleader/captain-kube/wiki/Auth) 章節說明.
1. 啟動 Captain-Kube

	```
	$ docker-compose up -d
	```

	> 執行前起確保已經安裝好 [Docker Compose](https://github.com/softleader/captain-kube/wiki/Docker-Compose)

## Next

請參考 [Testing](https://github.com/softleader/captain-kube/wiki/Testing) 章節確認安裝的環境是否正常
