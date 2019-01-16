![](https://github.com/softleader/captain-kube/blob/wiki/images/cluster-modes-multi.svg)

在此模式中, Cap-Interfaces 是獨立的, 會同時控制多個 Kubernetes Cluster, 每個 Kubernetes Cluster 中都有一套 Captain 及其 Caplets

## Port access

| Component | Rule | Default Ports | Access type |
|-----|-----|-----|-----|
| CapUI | Pull images from SoftLeader registry | hub.softleader.com.tw:443 | outgoing |
| CapUI | Access client registry | 5000 | outgoing |
| CapUI | Communicate with Captain | 30051 | outgoing |
| CapUI | For user access UI | 8080 | incoming |
| Caplet | Access client registry | 5000 | outgoing |
