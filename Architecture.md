![](https://github.com/softleader/captain-kube/blob/master/docs/overview.svg)


## Charts

[Helm Charts](https://github.com/kubernetes/charts) 是 Google 釋出的一種 YAML 型態的描述文件, 定義了每一個 Kubernetes 上的 Packages 該如何的被執行

## Nodes

在 Captain-Kube 環境中一共有 3 種 node, Captain-Kube 會透過 ssh 登入各個 node (建議以 root 來 access), 並透過 python 2.6+ 上來控制該 node

### Main

Main 上會安裝著 Captain Kube 程式, Captain Kube 是跑在 docker 上的, 因此必須安裝好 docker

### Staging

Staging 是 1~n 個在正式環境之前的測試環境, 可包含 UAT, SIT 等定義, 在每個 Staging 上都必須已經安裝好各自的 Kubernetes (or IBM Cloud Private or Red Hat OpenShift)

### Production

Production 是正式環境, 必須已經安裝好 Kubernetes (IBM Cloud Private or Red Hat OpenShift), 若正式環境中 Kubernetes 是 Cluster Mode, 則 Captain-Kube 需要控制的是 Master Node

### Porter

Porter 負責從 SoftLeader Docker Registry 取得部署相關的 images, 並 delegate 到客戶端的 Registry 提供客戶環境使用, 因此在 Porter 上必須安裝好 docker, 並且可以連線 `hub.softleader.com.tw:443`

## Next

各個 node 不需一定要在 **獨立** 的實體/虛擬機上, 你可以參考 [Recipe](https://github.com/softleader/captain-kube/wiki/Recipe) 了解實際上可以如何配置