![](https://github.com/softleader/captain-kube/blob/wiki/images/cluster-modes-multi.svg)

在此模式中, Cap-Interfaces 是獨立的, 會同時控制多個 Kubernetes Cluster, 每個 Kubernetes Cluster 中都有一套 Captain 及其 Caplets

## Port access

- Outbound rules - allowing traffic inside the cluster.
- Inbound rules - allowing traffic from outside the cluster.

### Inbound rules

| Component | Port Range | Source |
|-----|-----|-----|
| CapUI | 8080 | every users |

### Outbound rules

| Component | Port Range | Destination |
|-----|-----|-----|
| CapUI | 443 | hub.softleader.com.tw |
| CapUI | 5000 | client docker registry |
| CapUI | 30051 | kubernetes management node (Management-VIP if you running in cluster master mode) |
| Caplet | 5000 | client docker registry |
