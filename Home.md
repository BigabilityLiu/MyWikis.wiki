Welcome to the MyWikis wiki!
在Mac OS自带的python2.7上安装升级Scripy时，提示错误
```
OSError: [Errno 1] Operation not permitted: '/var/folders/3h/9mqthr1935l9s55j2wlqxhwr0000gn/T/pip-IoiXIF-uninstall/System/Library/Frameworks/Python.framework/Versions/2.7/Extras/lib/python/scipy-0.13.0b1-py2.7.egg-info'
```
解决方法
```
sudo pip install --upgrade scipy --ignore-installed six
```