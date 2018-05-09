![](https://github.com/softleader/captain-kube/blob/master/docs/recipe.svg)

此客戶一共提供了 3 台機器, 1 台作為 UAT (以下簡稱 UAT), 2 台作為 Production (以下簡稱 Prod), 3 台機器上各自安裝/扮演了:

- UAT:
	- Captain-Kube Main Node
	- Captain-Kube Staging Node
	- Captain-Kube Porter Node
- Prod:
	- Captain-Kube Production Node
	- Kubernetes Master Node
	- Client Private Registry

> 由於 UAT 本身扮演了 Porter Node, 因此 UAT 必須要可以連結 `hub.softleader.com.tw:443`

### Staging Flow

![](https://github.com/softleader/captain-kube/blob/master/docs/recipe-staging.svg)

說明 TBD

### Production Flow

![](https://github.com/softleader/captain-kube/blob/master/docs/recipe-production.svg)

說明 TBD

## Next

你不一定要 follow 這個 recipe, 而是應該更去思考及規劃如何滿足客戶端的環境, 流程及限制, 更重要的是現在你可以開始[安裝](https://github.com/softleader/captain-kube/wiki/Installation)了