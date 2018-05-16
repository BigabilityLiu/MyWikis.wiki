## [MMS with Docker](https://github.com/awslabs/mxnet-model-server/tree/master/docker)

# Install
[Get Docker CE for Ubuntu](https://docs.docker.com/engine/installation/linux/docker-ce/ubuntu/)

# Building the Docker Image
⚠️在build之前，一定需要修改`mms_app.conf.` 里的配置。
1. 修改model库（下载库到本地或者修改url）
2. 修改hostname（如果可以让外部服务器访问，则需要修改为公网IP）

# 常用命令
`sudo docker ps`查看现在运行中的container
<br>
`sudo docker image ls`查看已存在image
<br>
`sudo docker image rm -f [image ID]`删除image
<br>
`sudo docker rm -f [container ID]`删除container
<br>
`sudo service docker start`启动docker服务
<br>
`sudo service docker stop`停止docker服务
<br>
`sudo systemctl status docker.service`查看docker服务状态
<br>
#### docker run 时状态标示
`加 -d` 运行后，处于Detched（挂起）状态，remove container后 使用`sudo docker ds -l`查看，container不存在
<br>
`不加 -d 不加 --rm` 运行后处于实时反馈状态，退出后`sudo docker ds -l`查看，container依然存在
<br>
`不加 -d 加--rm` 退出后，使用`sudo docker ds -l`查看，container不存在
<br>
一般采用`不加 -d 加--rm`较好
#### 替换镜像为国内源
在`/etc/docker/daemon.json`文件夹中修改
```
{
  "registry-mirrors": ["https://registry.docker-cn.com"]
}
```

## [Commit替换image版本](https://yeasy.gitbooks.io/docker_practice/content/image/commit.html)
### run 
`sudo docker run -it -p 8080:8080 mms_image:v1`
### exec
1. 执行`sudo docker ps`查看需要修改的container ID
2. 执行`docker exec -it [container ID] bash`
3. 修改container内容
4. exit
### commit
执行`docker commit [选项] <容器ID或容器名> [<仓库名>[<imageName>:<标签或标签>]]`
<br>
e.g. `docker commit --author "Liu Xudong <xudong.liu@techcul.com>"  --message "say something here"  09a84f0ea5c3  mms_image:v1`


## [MMS with nvidia-docker](https://github.com/NVIDIA/nvidia-docker)
⚠️本教程基于Debian9的封装Bunsenlab9.2
### [Installation](https://github.com/nvidia/nvidia-docker/wiki/Installation-(version-2.0))
#### 安装前需要先修改distributions
```
curl -s -L https://nvidia.github.io/nvidia-docker/gpgkey | \
  sudo apt-key add -
distribution=$(. /etc/os-release;echo $ID$VERSION_ID)
curl -s -L https://nvidia.github.io/nvidia-docker/$distribution/nvidia-docker.list | \
  sudo tee /etc/apt/sources.list.d/nvidia-docker.list
sudo apt-get update
```
因为此时获取到的distrubution=bunsenlabs9.2 ， 而不能正确获取到后面的list，所以这里我们手动修改
```
distribution=debian9
```
如果`sudo apt-get update`报错也没关系，继续安装nvidia-docker
```
sudo apt-get install nvidia-docker2
sudo pkill -SIGHUP dockerd
```
### docker启动命令示范
```
sudo docker run -it --rm --name mms -p 8989:8989 -v /home/xdliu/Documents/demos/ssd_model_server/:/ssd_model_server mms_image bash -c "mxnet-model-server start --mms-config /ssd_model_server/mms_app_cpu.conf"
```
### nvidia-docker启动命令示范
```
sudo nvidia-docker run -it --rm --name mms_gpu -p 8787:8787 -v /home/xdliu/Documents/demos/ssd_model_server/:/ssd_model_server awsdeeplearningteam/mms_gpu 
sudo nvidia-docker exec mms_gpu bash -c "MXNET_CUDNN_AUTOTUNE_DEFAULT=0 mxnet-model-server start --mms-config /ssd_model_server/mms_app_gpu.conf"
```