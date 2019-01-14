## What is Captain-Kube

每一家建置在 Kubernetes 上的 Container 管理平台都有自己的部署工具或 Command line tool, 如 Google Helm 的 `helm`, IBM Cloud Private 的 `bx pr` 等.

松凌科技因此推出了整合的工具, 支援多種管理平台且提供了簡單明瞭的 Web 操作介面, 亦結合了松凌科技自家產品 DevOps 的發佈流程, 提供我們的客戶一個快速, 穩定可靠, 且自動化的部署體驗

## Core features

Captain-Kube 由 Captain, Caplet Cap-Interfaces 三元件組成

### Captain

Captain 是 Captain-Kube 的中樞: 對外預設綁定 30051 port, 提供統一的 gRPC API; 對內會主動的辨識所在的 Kubernetes 環境中的 Caplet Daemons, 負責控制及跟這些 Caplets 溝通

### Caplet

Caplet 是跑在 Kubernetes 的每台 Worker Node 上的 Daemon, 負責執行 Captain 所安排的命令, Caplet 的特性是會隨著 Worker Node 的增減而自動的配合增加減少

### Cap-Interfaces

Cap-Interfaces 提供了使用者不同方式去呼叫 Captain 的 gRPC API: 

- [CapCTL](https://github.com/softleader/captain-kube/wiki/capctl) - command line interface, 擁有完整的功能, 目標使用者為開發工程師
- [CapUI](https://github.com/softleader/captain-kube/wiki/capui) - web interface, 僅擁有部分部署流程相關的功能, 目標使用者為客戶 IT