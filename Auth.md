## Prerequisites

- 完成 [Installation](https://github.com/softleader/captain-kube/wiki/Installation) 章節

## Nginx

nginx 的設定檔放在 `/<installation_directory>/auth/nginx.conf`

### Basic Auth

依照下列步驟調整 `nginx.conf` 來開啟 Basic Auth 

1. 將 `auth_basic` 及 `auth_basic_user_file` 註解移除
1. 建立 user, password, 在 `/<installation_directory>` 下執行:

	```sh
	$ docker run --rm --entrypoint htpasswd hub.softleader.com.tw/captain-kube \
		-Bbn $user_changeit $password_changeit >> auth/nginx.htpasswd
	```

	> Note: 如果密碼不想加密, 則不要下 `-B` 參數

#### 介接客戶其他的認證服務

如果不想使用 Basic Auth, 而要介接客戶的 LDAP/AD 等其他內部 SSO 服務, 則一律從 nginx 上著手調整整合, 或將 nginx 置換成你熟悉的 server 如 Apache http server 加以串接

> Captain-Kube 本身不提供 native auth

### SSL

依照下列步驟調整 `nginx.conf` 來開啟 SSL

1. 將 `listen` 從 `80` 改 `443 ssl`
1. 移除 `server_name` 的註解, 修改成你憑證的 domain
1. 移除所有 `ssl_` 開頭的註解
1. 在 `/<installation_directory>/auth` 下放入你的 `domain.crt` 及 `domain.key`
1. 修改 `/<installation_directory>/docker-compose.yml` 中, `nginx` bind 出來的 port, 預設: `10443:443`