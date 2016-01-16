##CocoaPods安装与使用
###CocoaPods安装
移除现有Ruby默认源
```ruby
gem sources --remove https://rubygems.org/
```

使用新的淘宝源
```ruby
gem sources -a https://ruby.taobao.org/
```
验证新源是否替换成功
```ruby
gem sources -l
```
安装CocoaPods
```ruby
sudo gem install cocoapods
```
 备注：苹果系统升级 OS X EL Capitan 后改为 
```ruby
sudo gem install -n /usr/local/bin cocoapods
```
```ruby
pod setup
```
如果你的 gem 太老，可能也会有问题，可以尝试用如下命令升级 gem
```ruby
sudo gem update --system
```
###CocoaPods管理第三方库

在工程根目录新建 “Podfile”文件<br>
写入以下内容并保存 
```ruby
source 'https://github.com/CocoaPods/Specs.git'
platform :ios, '8.0'
use_frameworks!

pod 'Alamofire'
```
然后cd进工程目录，执行导入第三方库
```ruby
cd "your project home"
pod install
```
更新
```swift
pod update
```
不重复导入或者更新
```swift
pod install --no-repo-update
pod update --no-repo-update
```
然后打开项目，｀import XXX｀然后编译一下就可以使用了
##Jekyll
安装
```sudo
gem install jekyll
```
如果你遇到下面这个问题(貌似OS X EL Capitan常常遇到)
```sudo
You don't have write permissions for the /Library/Ruby/Gems/2.0.0 directory. 
```
请使用这一条命令👇
```sudo
sudo gem install -n /usr/local/bin jekyll
```