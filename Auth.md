## Prerequisites

- 完成 [Installation](https://github.com/softleader/captain-kube/wiki/Installation) 章節

## Nginx

nginx 的設定檔放在 `/<installation_directory>/auth/nginx.conf`

### Basic Auth

開啟 Basic Auth 的方式是將 `nginx.conf` 中的 `auth_basic` 及 `auth_basic_user_file` 註解移除