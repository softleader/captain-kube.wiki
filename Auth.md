## Prerequisites

- 完成 [Installation](https://github.com/softleader/captain-kube/wiki/Installation) 章節

## Nginx

nginx 的設定檔放在 `/<installation_directory>/auth/nginx.conf`

### Basic Auth

依照下列步驟開啟 Basic Auth 

1. 將 `nginx.conf` 中的 `auth_basic` 及 `auth_basic_user_file` 註解移除
1. 建立 user, password, 在 ｀<installation_directory>｀ 下執行:

	```sh
	$ docker run --rm --entrypoint htpasswd hub.softleader.com.tw/captain-kube \
		-Bbn $user_changeit $password_changeit >> auth/nginx.htpasswd
	```

	> Note: 如果你不想加密, 則不要下 `-B` 參數