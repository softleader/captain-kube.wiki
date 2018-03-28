## Download Release

[Release Page](https://github.com/softleader/captain-kube/releases) 提供了 Linux 跟 macOS 的 binary, Windows 的系統請參考 [Manually](#manually) 章節打包

## Manually

> 打包的過程中, 必須要指定執行的系統 `$GOOS` 及 `$GOARCH`, 支援的參數可 [參考這篇](https://golang.org/doc/install/source#environment)

透過 docker 進行打包

```
$ docker pull softleader/captain-kube:{tag}
```

- `softleader/captain-kube:latest` - 每次都以 captain-kube 當前的 master branch 去 Build
- `softleader/captain-kube:{tag}` - 以指定 tag 去 Build

### Install

```shell
$ docker run -it --rm -v $BINARY:/data \
	softleader/captain-kube \
	GOOS=$GOOS GOARCH=$GOARCH
```

- `$BINARY` - 安裝的目錄, 如 `/usr/local/bin`
- `$GOOS` - 預設為 `linux`, 若輸入 `macos` 則自動轉換為 `darwin`
- `$GOARCH` - 預設為 `amd64`

### Example

安裝在 Ubuntu

```shell
$ docker run -it --rm -v /usr/local/bin:/data softleader/captain-kube
```

安裝在 Windows

```shell
#Windows PowerShell

$ docker run -it --rm -v "$(pwd)":/data softleader/captain-kube GOOS=windows
```