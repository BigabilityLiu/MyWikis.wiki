# 安装
## Mac OS
[下载安装包](https://golang.org/doc/install?download=go1.10.3.darwin-amd64.pkg)
## 设置环境
使用`go env`检查go是否安装完成<br>
`GOROOT` 安装目录<br>
`GOPATH` 项目目录<br>
`GOBIN` 可执行文件目录<br>
`PATH` 把可执行文件目录加入到系统中<br>
例如在ubuntu下，在~/.profile下添加配置
```
export GOROOT=/usr/lib/go-1.7
export GOPATH=/home/xdliu/go
export GOBIN=$GOPATH/bin
export PATH=$GOBIN:$PATH 
```
`source .profile`使生效，有必要的话重启下命令行工具

# 遇到的问题
### 举例：安装工具 hey
安装`go get github.com/rakyll/hey`， 报错
```
package golang.org/x/net/http2: unrecognized import path "golang.org/x/net/http2" (https fetch: Get https://golang.org/x/net/http2?go-get=1: dial tcp 216.239.37.1:443: i/o timeout)
```
获取go 依赖包`net/http2`时，由于墙下载失败，所以需要手动下载安装，[参考教程](https://golangtc.com/download/package)<br>
```
cd $GOPATH/src
mkdir golang.org
cd golang.org
mkdir x
cd x
git clone https://github.com/golang/net.git
```
类似的包还有`https://github.com/golang/crypto.git`,手动下载解压到`$GOPATH/src/golang.org/x/`下即可

