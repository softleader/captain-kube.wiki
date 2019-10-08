### Q: CaptainKube 在控制 K8s Cluster 好像怪怪的, 該怎麼重啟?

找一台能連到該 K8s Cluster 的透過 kubectl 執行:

```sh
kubectl delete -n NAMESPACE --force --grace-period 0 \
    $(kubectl get pod -l app=caplet -n NAMESPACE -o name)
```

> 通常 CaptainKube 是安裝在 `default` 的 NAMESPACE 