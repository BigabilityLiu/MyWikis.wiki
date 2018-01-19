查看现在所有工作中进程
```
screen -ls
```
新建一个screen并指定名称
```
screen -S XXX 
//e.g. screen -S docker sudo docker run -it -p 8080:80 mms_image:v1
```
常用指令
```
ctrl+a c    新建一个screen窗口
Ctrl-a ?    显示所有键绑定信息
Ctrl-a Ctrl-a    与刚刚的窗口切换
Ctrl-a w    显示所有窗口列表
Ctrl-a 0..9 切换到窗口0..9
Ctrl-a p    切换到前一个窗口
Ctrl-a n    切换到下一个窗口
Ctrl-a d    Detach会话,暂时断开screen会话
Ctrl-a k    杀掉当前窗口
```

```
screen -r [id]  //连接到一个Detach会话
screen -x [id]  //连接到一个Attach会话
```