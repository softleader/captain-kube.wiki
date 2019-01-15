Capctl 是 Captain-Kube 的 command line interface

## Install

請依照 [Installation#capctl](https://github.com/softleader/captain-kube/wiki/Installation#capctl) 安裝, 安裝完成後可以使用 `version` 測試:

```sh
$ slctl cap version
2.6.3+61b6440
```

## Chart controls

capctl 提供了許多 helm chart 壓縮檔的控制命令

### install

上傳一或多個 Helm Chart 至 Captain-Kube

使用 `--endpoint` 指定上傳的 Captain Endpoint

	$ slctl cap install CHART... -e CAPTAIN_ENDPOINT

若 Helm Tiller Server 不在 Captain-Kube 環境中, 可以傳入 `--tiller*` 開頭的 flag 設定 Tiller 相關資訊

	$ slctl cap install CHART... -e CAPTAIN_ENDPOINT --tiller TILLER_IP
	$ slctl cap install CHART... -e CAPTAIN_ENDPOINT --tiller TILLER_IP --tiller-skip-ssl=false

在上傳 Chart 之前, 支援以下 Pre-Procedures:

`--pull` : 拉取 Chart 中的 image
`--retag-from` 及 `--retag-to` : 將 Chart 中的 image tag 成指定 host 並推入該 docker registry

	$ slctl cap install CHART... -e CAPTAIN_ENDPOINT -p
	$ slctl cap install CHART... -e CAPTAIN_ENDPOINT -p -f hub.softleader.com.tw -t client-registry:5000

在上傳 Chart 之後, 支援以下 Post-Procedures:

`--sync` : 自動同步 image 到所有 kubernetes worker nodes, 如果當次上傳也有 re-tag 則會同步 re-tag 之後的 image

	$ slctl cap install CHART... -e CAPTAIN_ENDPOINT -s
	$ slctl cap install CHART... -e CAPTAIN_ENDPOINT -s -f hub.softleader.com.tw -t client-registry:5000

Pre-Procedures 跟 Post-Procedures 均可混合使用
亦可結合 `--reg-*` 開頭的 flags 指定 docker registry 的認證資訊

	$ slctl cap install CHART... -e CAPTAIN_ENDPOINT -ps --reg-pass SECRET

### pull

拉取一或多個 Helm Chart 中的 image

	$ slctl cap pull CHART...

如果 registry 需要登入, 可以傳入 `--reg-*` 開頭的 flags 指定 docker registry 的認證資訊

	$ slctl cap pull CHART... --reg-user ME --reg-pass SECRET

如果需要在 pull 前修改 values.yaml 中任何參數, 可以傳入 `--set key1=val1,key2=val2`

	$ slctl cap pull CHART... --set ingress.enabled=true

### save

出一個或多個 Helm Chart 中的 image

傳入 `--output` 指定儲存的檔案路徑, docker 預設的儲存檔案格式為 tarball (.tar)

	$ slctl cap save CHART... -o OUTPUT.tar

傳入 '--force' 可以強制複寫已存在的 output 檔案

	$ slctl cap save CHART... -o OUTPUT.tar -f

如果需要在 save 前修改 values.yaml 中任何參數, 可以傳入 `--set key1=val1,key2=val2`

	$ slctl cap save CHART... --set ingress.enabled=true

### retag

將一或多個 Chart 中的 image tag 成指定 host 並推入該 docker registry

傳入 `--retag-fro` 及 `--retag-to` 指定 retag 的來源及目標, 只有符合 `--retag-fro` 的 image 才會被 retag

	$ slctl cap retag CHART... -f hub.softleader.com.tw -t client-registry:5000

如果 registry 需要登入, 可以傳入 `--reg-*` 開頭的 flags 指定 docker registry 的認證資訊

	$ slctl cap retag CHART... -f hub.softleader.com.tw -t client-registry:5000 --reg-pass SECRET

### sync

同步一或多個 Helm Chart 中的 image 到所有 kubernetes worker nodes

	$ slctl cap sync CHART... -e CAPTAIN_ENDPOINT

亦可結合 `--retag-from` 及 `--retag-to`, 同步 re-tag 之後的 image

	$ slctl cap sync CHART... -e CAPTAIN_ENDPOINT -s -f hub.softleader.com.tw -t client-registry:5000

如果 registry 需要登入, 可以傳入 `--reg-*` 開頭的 flags 指定 docker registry 的認證資訊

	$ slctl cap sync CHART... -e CAPTAIN_ENDPOINT --reg-pass SECRET

### script

依照一或多個 Helm Chart 內容產生 docker scripts

傳入 flag 產生對應的 docker script

	--pull    : docker pull IMAGE
	--re-tag  : docker tag IMAGE NEW_IMAGE && docker push NEW_IMAGE
	--save    : docker save IMAGE -o FILE
	--load    : docker load -i FILE

flags 可以自由的混搭使用, 你也可以使用 '>' 再將產生的 script 輸出成檔案

	$ slctl cap script CHART... -e CAPTAIN_ENDPOINT -prsl
	$ slctl cap script CHART... -e CAPTAIN_ENDPOINT -sl > save-and-load.sh

結合 `--diff` 可以只產生差異 image 的 script

	$ slctl cap script CHART ANOTHER_CHART -e CAPTAIN_ENDPOINT -prsld

如果需要在產生 script 前修改 values.yaml 中任何參數, 可以傳入 `--set key1=val1,key2=val2`

	$ slctl cap script CHART... -e CAPTAIN_ENDPOINT --set ingress.enabled=true

## Docker controls

capctl 提供了一次控制所有 node 上 docker 的能力

### prune

run `docker system prune -f` to current host and all worker nodes as well

	$ slctl cap prune -e CAPTAIN_ENDPOINT