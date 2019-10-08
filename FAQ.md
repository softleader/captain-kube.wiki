### Q: Captain-Kube UI 或 Command 在控制 K8s Cluster 好像怪怪的, 該怎麼快速重啟每台 Worker 上的 caplet?

首先需要一台能連到該 K8s Cluster, 並已安裝了 `kubectl` command, 並執行:

```sh
kubectl delete --force --grace-period 0 -n NAMESPACE \
	$(kubectl get pod -l app=caplet -o name -n NAMESPACE)
```

`NAMESPACE` 請修改成 Captain-Kube 安裝的 namespace, 通常會安裝在 `default`