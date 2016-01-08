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
更新gem
```ruby
sudo gem update --system
```
###CocoaPods管理第三方库
新建工程，并在终端用cd指令到文件夹内
```ruby
pod search 第三仓库网址
```
新建文件 vim “Podfile”，
```ruby
vim Podfile
```
写入以下内容并保存 小提示：（终端vim文件 按 i 可编辑 ，esc 退出编辑，：wq  可保存退出）
```ruby
platform:ios, '6.0'   

pod 'AFNetworking', '~> 2.3.1'    <-------第三方
```
导入第三方库
```ruby
pod install
```
退出终端