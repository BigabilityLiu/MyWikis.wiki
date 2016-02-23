使用CocoaPods导入
```Swift
source 'https://github.com/CocoaPods/Specs.git'
platform :ios, '8.0'
use_frameworks!

pod 'CocoaAsyncSocket'
```
在桥文件中
```Swift
#import <CocoaAsyncSocket/AsyncSocket.h>
```
SocketClient.swift
```Swift

import Foundation
import CocoaAsyncSocket

enum SocketOffline{
    case ByServer
    case ByUser
}

class SocketClient: NSObject,AsyncSocketDelegate{
    
    class var sharedInstance: SocketClient {
        struct Singleton {
            static let instance = SocketClient()
        }
        return Singleton.instance
    }
    var socket = AsyncSocket()
    var socketHost:String = Net_Ip
    var socketPost: UInt16 = 4521
    var connectTimer = NSTimer()
    //连接Socket
    func socketConnectHost(){
        socket = AsyncSocket.init(delegate: self)
        do{
            try socket.connectToHost(socketHost, onPort: socketPost, withTimeout: 3)
            let datalogin = MessageManager().mes100()
            SocketClient.sharedInstance.socket.writeData(datalogin, withTimeout: -1, tag: 0)
        }catch let error as NSError{
            print("Socket连接错误：\(error)")
        }
    }
    //断开连接
    func cutOffSocket(){
        socket.setUserData(SocketOffline.ByUser.hashValue)
        connectTimer.invalidate()
        socket.disconnect()
    }
    //连接断开后，重新连接
    func onSocketDidDisconnect(sock: AsyncSocket!) {
        print("Socket断开连接：\(sock.userData())")
        if sock.userData() == SocketOffline.ByServer.hashValue{
            self.socketConnectHost()
            return   
        }else if sock.userData() == SocketOffline.ByUser.hashValue{
            return
        }
    }
    //连接成功后
    func onSocket(sock: AsyncSocket!, didConnectToHost host: String!, port: UInt16) {
        print("didConnectToHost")
        connectTimer = NSTimer.scheduledTimerWithTimeInterval(3, target: self, selector: "longConnectToSocket", userInfo: nil, repeats: true)
        connectTimer.fire()
        
    }
    
    //定时收取信息
    func longConnectToSocket(){
        socket.readDataWithTimeout( -1, tag: 0)
        //搭配didReadPartialDataOfLength使用
//        socket.readDataToData(AsyncSocket.CRLFData(), withTimeout: -1, tag: 0)
    }

    var i = 0
    //接受到数据后
    func onSocket(sock: AsyncSocket!, didReadData data: NSData!, withTag tag: Int) {
        print("didReadData \(i)")
        i++
        MessageManager().dataToMessage(data)
    }
    
    //当使用socket.readDataToData方法时会相应
    func onSocket(sock: AsyncSocket!, didReadPartialDataOfLength partialLength: UInt, tag: Int) {
        print("didReadPartialDataOfLength")
        print(partialLength)
    }   
}

```
TestViewController.swift
```Swift
import UIKit

class TestViewController: UIViewController {
    
    @IBOutlet weak var textField: UITextField!
    
    @IBAction func send(sender: AnyObject) {
        let mes: NSData = MessageManager().mes103("11295", Txt: textField.text!,Expression: nil,Img: nil)
        
        SocketClient.sharedInstance.socket.writeData(mes, withTimeout: -1, tag: 0)
    }
    var i = 0
    override func viewDidLoad() {
        super.viewDidLoad()
        SocketClient.sharedInstance.cutOffSocket()
        SocketClient.sharedInstance.socketConnectHost()

    }
}
```
