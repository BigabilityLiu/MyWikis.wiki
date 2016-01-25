###开发文件准备
使用CocoaPods引入第三方库[CocoaAsyncSocket](https://github.com/robbiehanson/CocoaAsyncSocket)
`Podfile`
```ruby
source 'https://github.com/CocoaPods/Specs.git'
platform :ios, '8.0'
use_frameworks!

pod 'CocoaAsyncSocket'
```
`TayoOffice-Bridging-Header.h`
```swift
#import <CocoaAsyncSocket/CocoaAsyncSocket.h>
```
新建文件夹`SocketClient.swift`
```swift
import CocoaAsyncSocket
```
###简单使用
新建一个类`SocketClient`继承自`NSObject`并实现委托`AsyncSocketDelegate`
