![](https://github.com/softleader/captain-kube/blob/master/docs/overview.svg)

## Captain-Kube

Captain-Kube 主要目的是要減少客戶端程式過版的步驟, 以及降低人為操作的錯誤率, Captain-Kube 也支援了多種 Kubernetes base 的 Container management system, 包含 Kubernetes, 或 IBM Cloud Private (ICP)

## Charts

[Helm Charts](https://github.com/kubernetes/charts) 是 Google 釋出的一種 YAML 型態的描述文件, 定義了每一個 Kubernetes 上的 Packages 該如何的被執行

## Flow

以下描述了每次過版的步驟

### Staging

1. 松凌的開發工程師 (簡稱 Dev) 會要過版的 Charts 交付客戶窗口 (簡稱 Ops), Charts 中及描述了此版本所有 Image 的版本號及執行參數
1. Ops 透過 Captain Kube, 將 Charts 上傳到 Staging 機器上, 並匯入 Kubernetes
1. Ops 到 Staging 的 Kubernetes 上執行 Helm Sync 後過版

### Production

1. 將準備過版的 Charts 透過 Captain Kube 上傳到 Production 機器上, 並透過 Captain Kube 自動 retag images 後匯入 Kubernetes
1. Ops 到 Production 的 Kubernetes 上執行 Helm Sync 後過版