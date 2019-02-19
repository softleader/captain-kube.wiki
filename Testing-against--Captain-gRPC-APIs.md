建議透過 docker image: https://github.com/namely/docker-protoc

```
docker pull namely/grpc-cli
```

## Usage

- 列表 Captain gRPC 服務清單

```sh
docker run -i --rm namely/grpc-cli \
	ls CAPTAIN_ENDPOINT:PORT -l
```

- 查詢 Captain, Caplets 版本

```sh
docker run -it --rm namely/grpc-cli \
	call CAPTAIN_ENDPOINT:PORT softleader.captainkube.v2.Captain.Version ""
```

- Install Chart

```sh
docker run -it --rm namely/grpc-cli \
	call CAPTAIN_ENDPOINT:PORT softleader.captainkube.v2.Captain.InstallChart --json_intput \
	'{"chart":{"fileName":"softleader-pv-1.0.0.tgz","contentHex":"<hex-string>","file_size":2167},"tiller":{"endpoint":"localhost","username":"admin","password":"admin","account":"mycluster Account","skip_ssl_validation":true},"timeout":1800,"retag":{},"registry_auth":{"Username":"client","Password":"poweredbysoftleader"},"verbose":true}'
```
> [click](https://github.com/grpc/grpc/blob/master/doc/command_line_tool.md#usage) to see more details