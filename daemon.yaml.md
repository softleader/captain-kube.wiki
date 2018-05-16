`/<installation_directory>/daemon.yaml` 中設定了 Captain Kube 在 runtime 時的一些參數, 如欄位的預設值等, 更改過設定後 Captain Kube 服務 **必須** 重啟使得生效

```
$ cd <installation_directory> && docker-compose restart
```

## Prerequisites

- 完成 [Installation](https://github.com/softleader/captain-kube/wiki/Installation) 章節

## Structure

```yaml
defaultValue:
  inventory: hosts
  tags:
  - icp
  namespace: default 
  version: 
  verbose: false
  sourceRegistry: hub.softleader.com.tw
  registry:
```


### Default Value

`defaultValue` 定義了頁面呈現時的預設值，簡化及加快頁面操作, 以下列出 **建議** 依照客戶調整的參數:

- `tags` - 以下列出支援的標籤, 多選, 但標注 `*` 的只能同時存在一個
	- `helm` \*
	- `icp` \*
	- `pull`
	- `retag`
- `namespace` - 如果 tags 使用 `helm`, 則部署到 K8s 上時需要填入的 namespace, 如: `default`, tags 選 `icp` 則不須填寫
- `registry` - 客戶的 Private Registry 的 hostname, 方便勾選 retag 使用