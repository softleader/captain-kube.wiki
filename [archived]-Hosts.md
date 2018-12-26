## Prerequisites

- 完成 [Installation](https://github.com/softleader/captain-kube/wiki/Installation) 章節

## Standard environment

`/<installation_directory>/hosts` 中定義了 Inventory 的資訊, 一個標準的 Hosts 檔案結構如下:

```
[staging]
1.1.1.1 labels=master
1.1.2.1 labels=master
..
1.1.2.9

[staging:vars]
<UAT_參數>

[production]
2.2.2.2 labels=master
..
2.2.2.9

[production:vars]
<PROD_參數>

[porter]
3.3.3.3

[porter:vars]
<PORTER_參數>
```

> 各 hosts 名稱意義請參考 [Architecture](https://github.com/softleader/captain-kube/wiki/Architecture)

## IP Address

`1.1.x.x` 及 `2.2.x.x` 及 `3.3.x.x` 要置換成客戶 Registry 及 Staging/Production 的 Kubernetes Master 的 IP 位置

## Vars

`<XXX_參數>` 中有許多中括號匡起的變數, 均要置換成客戶的環境配置:

- `ansible_ssh_user` - ssh 到該 ip 的登入帳號, **建議以 root 登入** (如果已交換過 key 則可不設定)
- `ansible_ssh_pass` - ssh 密碼 (如果已交換過 key 則可不設定)
- `kubectl_cluster_name` - 下 `$ kubectl config view` 查詢
- `kubectl_user` - 下 `$ kubectl config view` 查詢
- `kubectl_pass` - 下 `$ kubectl config view` 查詢
- `icp_account` - 登入 ICP 帳號, 可以下 `$ bx pr login` 查詢, 如下述範例 `mycluster Account` 即為 ICP 帳號:

	```sh
	$ bx pr login -a https://192.168.1.93:8443 --skip-ssl-validation
	API endpoint: https://192.168.1.93:8443

	Username> admin

	Password>
	Authenticating...
	OK

	Select an account:
	1. mycluster Account (id-mycluster-account)
	Enter a number>
	```