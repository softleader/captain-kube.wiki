![](https://github.com/softleader/captain-kube/blob/wiki/images/cluster-modes-single.svg)

在此模式中, Captain-Kube 的所有元件 (Cap-Interfaces, Captain, Caplets) 都會部署在每一個 Kubernetes Cluster 中

## Port access

- Outbound rules - allowing traffic inside the cluster.
- Inbound rules - allowing traffic from outside the cluster.

### Inbound rules

| Component | Port Range | Source |
|-----|-----|-----|
| CapUI | 443 | every users |

### Outbound rules

| Component | Port Range | Destination |
|-----|-----|-----|
| CapUI | 443 | hub.softleader.com.tw |
| CapUI | 5000 | client private registry |
| Caplet | 5000 | client private registry |