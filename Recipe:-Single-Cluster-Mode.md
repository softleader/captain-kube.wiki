![](https://github.com/softleader/captain-kube/blob/wiki/images/cluster-modes-single.svg)

在此模式中, Captain-Kube 的所有元件 (Cap-Interfaces, Captain, Caplets) 都會部署在每一個 Kubernetes Cluster 中

## Port access

| Component | Kubernetes Node | Rule | Default Ports | Access type |
|-----|-----|-----|-----|-----|
| CapUI | Worker Node | Pull images from SoftLeader registry | 443 | outgoing |
| CapUI | Worker Node | Access client registry | 5000 | outgoing |
| CapUI | Proxy Node | For users access UI | 443 | incoming |
| Caplet | Worker Node | Access client registry | 5000 | outgoing |
