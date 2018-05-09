![](https://github.com/softleader/captain-kube/blob/master/docs/overview.svg)

## Captain-Kube

每一家建置在 Kubernetes 上的 Container 管理平台都有自己的部署工具或 Command line tool, 如 Google Helm 的 `helm`, IMB Cloud Private 的 `bx pr`, Red Hat OpenShift 的 `oc`.

松凌科技因此推出了整合的工具, 支援多種管理平台且提供了簡單明瞭的 Web 操作介面, 亦結合了松凌科技自家產品 DevOps 的發佈流程, 提供我們的客戶一個快速, 穩定可靠, 且自動化的部署體驗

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