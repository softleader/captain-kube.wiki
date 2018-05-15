當 Staging 環境只有 **一台** 主機, 則 Porter 勢必就是該台機器, 因此配置會如下

![](https://github.com/softleader/captain-kube/blob/master/docs/recipe-single.svg)

- UAT:
	- Captain-Kube Main Node
	- Captain-Kube Staging Node with labels: master
	- Captain-Kube Porter Node
- Production Master:
	- Captain-Kube Production Node with labels: master
	- Docker Registry
- Production Worker x N:
	- Captain-Kube Production Node

> 由於 UAT 本身也是 porter, 因此 UAT 必須要可以連結 `hub.softleader.com.tw:443`

## hosts

在這個模式下, [hosts](https://github.com/softleader/captain-kube/wiki/Hosts) 檔案配置大概會如下:

```
[staging]
1.1.1.1 labels=master

[staging:vars]
...

[production]
2.2.2.2 labels=master
2.2.2.3

[production:vars]
..

[porter]
1.1.1.1 

[porter:vars]
...
```

## Staging Flow

![](https://github.com/softleader/captain-kube/blob/master/docs/recipe-single-staging.svg)

1. Operator 將要過版的 Chart 上傳到 Captain Kube
1. Porter Node 連至 SoftLeader Docker Registry 準備所有部署 images 後, 推到 Registry S 上
1. All Staging Node 將 images 從 Registry S 同步到本機端
1. Master Staging Node 將 Chart 部署到 UAT 的 Kubernetes 上
1. Operator 到 SIT 或 UAT 的 Kubernetes 執行同步後過版

## Production Flow

![](https://github.com/softleader/captain-kube/blob/master/docs/recipe-single-production.svg)

1. Operator 將已在 UAT 測過的 Chart 重新上傳到 Captain Kube
1. Porter Node 將相關的 images 整理後, 推到 Registry P 上
1. All Production Node 將 images 從 Registry P 同步到本機端
1. Master Production Node 將 Chart 部署到 Production 的 Kubernetes 上
1. Operator 到 Production Kubernetes 執行過版

## Next

請繼續參考 [Recipes: Multi Staging Mode](https://github.com/softleader/captain-kube/wiki/Recipes:-Multi-Staging-Mode) 或開始[安裝](https://github.com/softleader/captain-kube/wiki/Installation)了