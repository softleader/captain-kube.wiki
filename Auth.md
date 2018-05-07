## Prerequisites

- 完成 [Installation](https://github.com/softleader/captain-kube/wiki/Installation) 章節

## Nginx

在 `/<installation_directory>/docker-compose.yml` 中預設放了 nginx server, 可以調整 `/<installation_directory>/auth/nginx.conf` 來設定 nginx 的服務行為

### Basic Auth

開啟 Basic Auth 的方式是將 `nginx.conf` 中的 `auth_basic` 及 `auth_basic_user_file` 註解移除