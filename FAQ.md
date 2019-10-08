### Q: 該怎麼快速重啟一個 K8s Cluster 中所有 Worker 上的 caplet?

首先需要一台能連到該 K8s Cluster, 且安裝了 `kubectl` command, 並執行:

```sh
kubectl get pod -l app=caplet -o name -n NAMESPACE \
	| xargs kubectl delete --force --grace-period 0 -n NAMESPACE
```

`NAMESPACE` 請修改成 Captain-Kube 安裝的 namespace, 通常會安裝在 `default`