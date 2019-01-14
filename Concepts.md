## What is Captain-Kube

每一家建置在 Kubernetes 上的 Container 管理平台都有自己的部署工具或 Command line tool, 如 Google Helm 的 `helm`, IBM Cloud Private 的 `bx pr` 等.

松凌科技因此推出了整合的工具, 支援多種管理平台且提供了簡單明瞭的 Web 操作介面, 亦結合了松凌科技自家產品 DevOps 的發佈流程, 提供我們的客戶一個快速, 穩定可靠, 且自動化的部署體驗

## Core features

Captain-Kube 由 Captain, Caplet Cap-Interfaces 三元件組成

### Captain

Captain 是 Captain-Kube 的中樞, 會主動的尋找所在的 Kubernetes 環境中所有的 Caplet Daemons, 負責控制及跟這些 Caplets 溝通, 同時 Captain 也預設綁定 30051 port 對外提供 gRPC API

### Caplet



### Cap-Interfaces