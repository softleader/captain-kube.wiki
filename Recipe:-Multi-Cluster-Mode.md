![](https://github.com/softleader/captain-kube/blob/wiki/images/cluster-modes-multi.svg)

在此模式中, Cap-Interfaces 是獨立的, 會同時控制多個 Kubernetes Cluster, 每個 Kubernetes Cluster 中都有一套 Captain 及其 Caplets

## Port access

Network ACL outbound rules allowing traffic on port 80 or port 443 to the destination IP address
Network ACL inbound rules allowing traffic on ephemeral ports (1024-65535)
### Inbound rules

### Outbound rules

| Component | Port Range | Access type | Source | Destination |
|-----|-----|-----|-----|-----|
| CapUI | 443 | outbound | - | hub.softleader.com.tw  |
| CapUI | 5000 | outbound |
| CapUI | 30051 | outbound |
| CapUI | 8080 | inbound |
| Caplet | 5000 | outbound |
