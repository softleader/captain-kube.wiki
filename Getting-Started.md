![](https://github.com/softleader/captain-kube/blob/master/docs/overview.svg)

## Captain-Kube

Captain-Kube 主要目的是要減少客戶端程式過版的步驟, 以及降低人為操作的錯誤率, Captain-Kube 也支援了多種 Kubernetes base 的 Container management system, 包含 pure Kubernetes, 或 IBM ICP

## Charts

[Helm Charts](https://github.com/kubernetes/charts) 是 Google 釋出的一種 YAML 型態的描述文件, 定義了每一個 Kubernetes 上的 Packages 該如何的被執行

## Flow

以下描述了每次過版的步驟

### UAT

1. 松凌的開發工程師 (簡稱 Dev) 會要過版的 Charts 交付客戶窗口 (簡稱 Ops), Charts 中及描述了此版本所有 Image 的版本號及執行參數
1. Ops 拿到 Charts 後放到 UAT 機器上, 並使用 Captain-Kube 匯入 Kubernetes
1. Ops 到 Kubernetes 上執行過版

### Production

1. 將準備過版的 Charts 從 UAT 複製到 Production
1. 