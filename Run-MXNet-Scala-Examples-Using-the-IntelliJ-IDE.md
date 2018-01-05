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
###