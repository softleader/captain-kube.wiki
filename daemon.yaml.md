`/<installation_directory>/daemon.yaml` 中設定了 Captain Kube 在 runtime 時的一些參數, 如欄位的預設值等, 更改過設定後 Captain Kube 服務 **必須** 重啟使得生效

```
$ cd <installation_directory> && docker-compose restart
```

## Prerequisites

- 完成 [Installation](https://github.com/softleader/captain-kube/wiki/Installation) 章節

## Default Value

`.defulatValue` 中列出客戶的環境設定, 以方便頁面操作使用, 以下列出 **建議** 依照客戶調整的參數:

- `namespace` - 客戶端部署在 K8s 上的 namespace, 如: gardenia
- `registry` - 客戶的 Private Registry 的 hostname