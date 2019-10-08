## Prerequisite

所有程式都已經打包成 Docker Image:

```sh
docker pull softleader/captain
docker pull softleader/caplet
docker pull softleader/capui
```

如果要安裝的環境沒有網路, 請先將 image 手動匯入安裝電腦的 docker 中:

```sh
# 將 image 儲存成 captain-kube.tar 檔案
docker save softleader/captain softleader/caplet softleader/capui -o captain-kube.tar

# 上傳到目標電腦上
scp captain-kube.tar user@host:/some-path

# 在目標電腦上將 image 匯入 docker
ssh user@host docker load -i /some-path captain-kube.tar
```

## Captain-Kube Helm Chart

最新版本的 Captain-Kube Chart 可以在 [softleader/captain-kube/tree/helm-chart](https://github.com/softleader/captain-kube/tree/helm-chart) 找到, 下載後 install 到 Kubernetes 即可使用

Chart 中包含了 Captain, Caplet 以及一個 embedded CapUI

## Cap Interfaces

### Capctl

所有 `capctl` 執行檔都會發佈並保留在 [Releases page](https://github.com/softleader/captain-kube/releases), 選擇版本及對應 OS 的執行檔, 下載後將其解壓縮並加入 PATH 中即可使用

除了直接下載外, 松凌工程師推薦透過 [slctl](https://github.com/softleader/slctl) 來安裝

```sh
$ slctl p install github.com/softleader/captain-kube -f
```

閱讀 [Capctl](https://github.com/softleader/captain-kube/wiki/Capctl) 了解更詳細的使用情境

### CapUI

CapUI 有兩種安裝方式: Embedded 及 Standalone

#### Embedded

Embedded CapUI 包含在 [Captain-Kube Chart](#captain-kube-chart) 中, 此模式適用於 [Recipe: Single Cluster Mode](https://github.com/softleader/captain-kube/wiki/Recipe:-Single-Cluster-Mode)

Helm install chart 時修改以下參數即可啟動:

- `.Values.capui.enabled` - 設定為 `true` 
- `.Values.capui.context` - 調整內容
- `.Values.capui.ingress.path` - 調整 expose 的 ingress path (Optional)

在 Embedded 模式中, CapUI 只負責當前的 Kubernetes 環境, Context 不能切換

#### Standalone

Embedded CapUI 獨立於 Kubernetes 外, 是透過 Docker Compose 來啟動, 此模式適用於 [Recipe: Multi Cluster Mode](https://github.com/softleader/captain-kube/wiki/Recipe:-Multi-Cluster-Mode)

執行以下命令以取得 `docker-compose.yml`

```sh
# 取得 docker-compose.yml 到當前的目錄
$ docker run —-rm -v $(pwd):/data --entrypoint=sh softleader/capui -c "cp /docker-compose.yml /data"
```

接著編輯 `docker-compose.yml`

```yml
version: '3'
services:
    ...
    command: "--active-ctx choose-a-context"
    environment:
      - CAPUI_CTX_named-a-context=--endpoint changeit --retag-to changeit --retag-from hub.softleader.com.tw
      - CAPUI_CTX_another-context=...
    ports:
      - 8080:8080
```

修改以下參數:

- `--active-ctx` - 啟動時的初始 context
- `CAPUI_CTX_named-a-context` - 取個名字覆蓋掉 `named-a-context`, 並修改等號之後的 context 內容
- `CAPUI_CTX_another-context` - 增加更多的 context
- `8080:8080` - CapUI 啟動的 port, 如修改成 `18080:8080` 則會在 10080 port 上啟動

修改儲存後, 執行以下命令啟動 CapUI

```sh
$ docker-compose up -d
```

## Next

有任何問題請參考 [FAQ](https://github.com/softleader/captain-kube/wiki/FAQ)