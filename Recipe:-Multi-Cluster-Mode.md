![](https://github.com/softleader/captain-kube/blob/wiki/images/cluster-modes-multi.svg)

在此模式中, Cap-Interfaces 是獨立的, 會同時控制多個 Kubernetes Cluster, 每個 Kubernetes Cluster 中都有一套 Captain 及其 Caplets

## Port access types

- Internal - port must be open to allow connections inside the cluster.
- External - port must be open to allow connections from outside the cluster.

| Component | Default Ports | Access type |
|-----|-----|-----|