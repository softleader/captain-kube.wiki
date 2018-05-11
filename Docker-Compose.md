> 若客戶端有網路, 請直接參考 [官方文件](https://docs.docker.com/compose/install/#install-compose) 安裝最新版本 Docker Compose

1. Copy Docker Compose:

	```sh
	$ docker run -it --rm -v /usr/local/bin:/data hub.softleader.com.tw/captain-kube \
		cp /docker-compose /data
	```

1. Apply executable permissions to the binary:

	```sh
	$ sudo chmod +x /usr/local/bin/docker-compose
	```

1. Test the installation.

	```sh
	$ docker-compose --version
	docker-compose version 1.21.0, build 1719ceb
	```