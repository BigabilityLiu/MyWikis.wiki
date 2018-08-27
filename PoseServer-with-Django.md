## 安装Django
```
pip3 install Django
```
查看版本`python3 -m django --version`
## 项目流程
### 新建项目
```
django-admin startproject [Your Project Name]
```
### 启动项目
```
python3 manage.py runserver
python3 manage.py runserver 0.0.0.0:8888 # 自定义ip、port
```
### 新建app
```
python3 manage.py startapp [Your App Name]
```
### Migrate Apps
```
python3 manage.py makemigrations # 为模型的改变生成迁移文件。
python3 manage.py migrate # 应用数据库迁移
```
### Mongodb
```
brew install mongodb
brew services start mongodb
brew services stop mongodb
```