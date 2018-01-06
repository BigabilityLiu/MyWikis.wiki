[Set up a Jupyter Notebook](https://docs.aws.amazon.com/mxnet/latest/dg/setup-jupyter.html)
### Install
```
//Python 2 installed:
python -m pip install --upgrade pip
python -m pip install jupyter
//Python 3 installed (recommended):
python3 -m pip install --upgrade pip
python3 -m pip install jupyter
//sudo apt install jupyter-notebook jupyter-core

```
### Uninstall
```
//pip
pip install pip-autoremove
pip-autoremove jupyter -y
```
pip3的我暂时还不知道 ：）
#### Attention
在Step2: Configure Jupyter Notebook on Your EC2 Instance -> Configure the Jupyter server -> 1. Create an SSL certificate.时，会在ssl文件目录下生成一对.key和.cem文件。这个文件的位置需要在 4.Update the configuration file to store your password and SSL certificate information. 中也配置好
### 进入远程服务器方式
```
ssh -L 8157:127.0.0.1:8888 $username@$address
cd $notebook
jupyter notebook
在client使用https://127.0.0.1:8157 打开
```
#### Attention

```
sudo pip install --upgrade ipykernel//Dead kernel内核出问题
//jyputer运行时内核出问题
pip install --upgrade setuptools pip
pip uninstall ipython
pip install ipython
```
在ubuntu运行`jupyter notebook`启动时报错
```
...
socket.error: [Errno 99] Cannot assign requested address
```
使用`jupyter notebook --ip=127.0.0.1`启动解决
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

### 在maxOS上遇到的坑Python2下的执行环境
`pip install jupyter`出现OSError: [Errno 1] Operation not permitted:出现可尝试
```
//pip install jupyter --user -U
//或者 
//pip install jupyter --ignore-installed six 
```
安装各种出错直接执行重新安装一遍
```
brew install python
```
安装完后提示
```
Error: Permission denied @ dir_s_mkdir - /usr/local/Frameworks
```
依次执行
```
brew update
brew cleanup
brew install python
```
提示`Warning: python 2.7.14_1 is already installed, it's just not linked.`，于是执行
```
brew link python
```
提示`Linking /usr/local/Cellar/python/2.7.14_1... Error: Permission denied @ dir_s_mkdir - /usr/local/Frameworks`
，于是执行
```
cd usr/local/     //不是从用户根目录，是从最根的目录
sudo mkdir Frameworks
ls -l //查看到用户权限不对
sudo chown liudabenshi:admin Frameworks//更改用户
brew link python
```
执行`jupyther`OR`whereis jupyther`OR`which jupyther`都没反应，但是执行`pip install jupyter`会提示
```
Requirement already satisfied: jupyter in ./Library/Python/2.7/lib/python/site-packages
```
时，说明安装好了但是环境不对
在`/Users/liudabenshi/Library/Python/2.7/bin`中发现存在jupyter，所以执行以下将添加到执行目录
```
export PATH=$PATH: /Users/liudabenshi/Library/Python/2.7/bin
```