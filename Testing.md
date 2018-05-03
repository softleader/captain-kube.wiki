Captain Kube 提供了檢測功能, 可以用來測試各 hosts 之間的連線等環境問題

> 這個頁面並沒有列在 menu bar 中, 請直接透過 `curl` 執行檢查, 或在瀏覽器中輸入網址連到測試頁面

### curl

```shell
$ curl -X POST \
     -H 'Captain-Kube: {"inventory":"hosts","verbose":true}' \
     http://localhost:10080/testing
```

### In Browser

```
GET http://localhost:10080/testing
```