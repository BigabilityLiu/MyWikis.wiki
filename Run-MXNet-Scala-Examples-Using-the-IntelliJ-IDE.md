[原文](https://mxnet.incubator.apache.org/tutorials/scala/mxnet_scala_on_intellij.html)
## [Installing Apache Maven3](https://maven.apache.org/install.html)
TIP：设置JAVA_HOME
```
$ java -version //查看java版本 
$ (/usr/libexec/java_home) // => /Library/Java/JavaVirtualMachines/jdk1.8.0_144.jdk/Contents/Home
$ (/usr/libexec/java_home -v 1.8.0_144) // => /Library/Java/JavaVirtualMachines/jdk1.8.0_144.jdk/Contents/Home
$ export JAVA_HOME=$(/usr/libexec/java_home -v 1.8.0_144)
$ echo $JAVA_HOME // =>  /Library/Java/JavaVirtualMachines/jdk1.8.0_144.jdk/Contents/Home
```

## [The MXNet package for Scala](https://mxnet.incubator.apache.org/get_started/osx_setup.html#install-the-mxnet-package-for-scala)
### Install
在执行`brew install openblas`时总是出现类似于下面的错误
```
curl: (18) transfer closed with outstanding read data remaining
Error: Failed to download resource "openblas"
Download failed: https://github.com/xianyi/OpenBLAS/archive/v0.2.20.tar.gz
```
于是我通过上面的网址，手动下载OpenBLAS-0.2.20.tar.gz后解压，并把里面的内容放到
```
/usr/local/Cellar/openblas/0.2.20
```
再次执行`brew install openblas`提示link一下就好了
**所以再次遇到下载失败时候可以手动下载文件后放入相应目录下**
同样这样做的库还有`ffmpeg`