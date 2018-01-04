[MXNet官网](https://mxnet.apache.org/)
# Delop
1、Install时版本需要使用以上：Python3、pip3，[版本检测及安装](http://docs.python-guide.org/en/latest/starting/install3/linux/)
<br>
2、
```bash
pip3 install mxnet==1.0.0
```
# Scala使用MXNet库
[MXNet Scala-Package](https://github.com/apache/incubator-mxnet/tree/master/scala-package)
<br>
[Run MXNet Scala Examples Using the IntelliJ IDE](https://mxnet.incubator.apache.org/tutorials/scala/mxnet_scala_on_intellij.html)
<br>
[Scala如何整合Maven](https://docs.scala-lang.org/tutorials/scala-with-maven.html)
# Apache MXNet on AWS
[Apache MXNet on AWS](https://docs.aws.amazon.com/mxnet/latest/dg/whatis.html)
## 安装jupyter notebook
[Set up a Jupyter Notebook](https://docs.aws.amazon.com/mxnet/latest/dg/setup-jupyter.html)
### 安装
```
//sudo apt install jupyter-notebook jupyter-core
//Python 2 installed:
python -m pip install --upgrade pip
python -m pip install jupyter
//Python 3 installed (recommended):
python3 -m pip install --upgrade pip
python3 -m pip install jupyter
```
### 卸载
```
//pip
pip install pip-autoremove
pip-autoremove jupyter -y
```
#### 注意
在Step2: Configure Jupyter Notebook on Your EC2 Instance -> Configure the Jupyter server -> 1. Create an SSL certificate.时，会在ssl文件目录下生成一对.key和.cem文件。这个文件的位置需要在 4.Update the configuration file to store your password and SSL certificate information. 中也配置好
### 进入远程服务器方式
```
ssh -L 8157:127.0.0.1:8888 $username@$address
cd $notebook
jupyter notebook
在client使用https://127.0.0.1:8157 打开
```
#### 注意

```
sudo pip install --upgrade ipykernel//Dead kernel内核出问题
//jyputer运行时内核出问题
pip install --upgrade setuptools pip
pip uninstall ipython
pip install ipython
```
#### 如何切换jupyter执行环境在python3
1. 执行`which jupyter`后发现没有可执行文件
2. 分别执行
```
python -m pip install --upgrade pip
python -m pip install jupyter
python3 -m pip install --upgrade pip
python3 -m pip install jupyter
```
后发现python2中未安装，但python3中已安装，且提示
```Requirement already satisfied: jupyter in ./.local/lib/python3.5/site-packages```
<br>
3. 于是`cd ~/.local/bin/`后`ls`发现存在jupyter文件，执行`pwd`输出`/home/techcul/.local/bin`
<br>
4. 将jupyter目录添加到执行目录，[参考](https://stackoverflow.com/questions/14637979/how-to-permanently-set-path-on-linux-unix)。`cd ~`回到用户主目录。`nano .profile`将`export PATH=$PATH:/home/techcul/.local/bin`添加到最后然后退出，为使生效执行`source .profile`,执行`echo $PATH`发现目录已经添加成功。
<br>
5. 使用`jupyter notebook`打开