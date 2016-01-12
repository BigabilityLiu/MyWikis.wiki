#iOS Tips

###在弹出的键盘上添加一个自定义view
当点击textField或者textView之后，会自动出现键盘，如果你想在键盘前添加一个自定义view的话，直接self.view.addSubview()添加可不行，因为键盘所在的UIWindow和View所在的UIView不再一个层面上，键盘的UIWindow在上方，所以你即使添加在UIView添加view 也会被键盘遮住
所以正确的方法是，先找到键盘所在的UIWindow，然后添加自定义view，代码如下：

```Objective-C
for window in UIApplication.sharedApplication().windows
{
if window.isKindOfClass(NSClassFromString("UIRemoteKeyboardWindow")!){
frontView = UIView(frame: CGRectMake(0,self.view.frame.height - 232, self.view.frame.width,300))
frontView.backgroundColor = UIColor.whiteColor()
window.addSubview(frontView)
}
}

```
###将NSData转换为json
```Swift 
do{
                    let json = try NSJSONSerialization.JSONObjectWithData(data!, options: NSJSONReadingOptions.MutableContainers) as! NSArray//NSDictionary
  
                }catch let err as NSError{
                    print(err)
                }
```
###添加背景模糊效果
```swift
        let blurEffect = UIBlurEffect(style: .Dark)
        let blurView = UIVisualEffectView(effect: blurEffect)
        blurView.frame.size = self.view.frame.size
```
###添加动画
```swift
UIView.animateWithDuration(1.5, delay: 0.3, options: .CurveEaseInOut, animations: { () -> Void in
            self.stackView.alpha = 1
            self.backgroudImageView.addSubview(blurView)
            }, completion: nil)
```
1.5指动画持续时间，0.3指动画开始延迟时间
###将UIColor()转换为CGColor()
```swift
loginButton.layer.borderColor = UIColor.whiteColor().CGColor
```
###广播的发送接收与销毁
```swift
//发送
NSNotificationCenter.defaultCenter().postNotificationName("LoginActionHasFinished", object: self, userInfo: ["comment":comment])
//接收
NSNotificationCenter.defaultCenter().addObserver(self, selector: "loginOrNot:", name: "LoginActionHasFinished", object: nil)
//处理广播内容
func loginOrNot(notification:NSNotification){
        let comment = notification.userInfo!["comment"] as! String
        print(comment)
    }
//销毁
NSNotificationCenter.defaultCenter().removeObserver(self)
```
###登录界面三层架构举例说明
首先是ViewController层,调用LibrayAPI里面的单例连接方法，同时添加一个接受广播接受，当其他层处理完成后返回一个String，根据String数据判断登录与否
```swift
    @IBAction func login(sender: AnyObject) {
        LibraryAPI.sharedInstance.login(usernameTextField.text!, password: passwordTextField.text!)
        NSNotificationCenter.defaultCenter().addObserver(self, selector: "loginOrNot:", name: "LoginActionHasFinished", object: nil)    
    }
    func loginOrNot(notification:NSNotification){
        let comment = notification.userInfo!["comment"] as! String
        print(comment)
    }
    override func viewDidDisappear(animated: Bool) {
        super.viewDidDisappear(true)
        NSNotificationCenter.defaultCenter().removeObserver(self)
    }
```
然后是API层，主要动作时，把数据传给HTTPClient进行网络连接，把处理结果通过回调callback接受回来，再传给数据持久操作层PersistencyManager处理
```swift
class LibraryAPI: NSObject {
    private let persistencyManager: PersistencyManager
    private let httpClient: HTTPClient
    private let isOnline: Bool
    //创建一个单例
    class var sharedInstance: LibraryAPI {
        struct Singleton {
            static let instance = LibraryAPI()
        }
        return Singleton.instance
    }   
    override init() {
        persistencyManager = PersistencyManager()
        httpClient = HTTPClient()
        isOnline = false
    }
    func login(username:String,password:String){
        let plusUrl = "AuthUserSevice"
        let parameters = ["action":"ios_login","username":username,"password":password]
        httpClient.postRequest(plusUrl, parameters: parameters) { (results) -> Void? in
            self.persistencyManager.loginOnlineUser(results as! NSArray)
        }
    }
    
}
```
HTTPClient接受数据，连接请求后把数据传回给API
```swift
class HTTPClient {
    //初始服务器连接地址
    let initialUrl = "服务器网址"
    func postRequest(plusUrl: String,parameters: [String : AnyObject]?,callback: ((result: AnyObject?) -> Void?)?){
        let url:URLStringConvertible = NSURL(string: initialUrl + plusUrl)!
        Alamofire.request(.POST, url, parameters:parameters).responseJSON { (resp) -> Void in
            if(resp.result.error != nil){
                print("链接失败:\(resp.result.error)")
            }else{
                print("HTTPClient:")
                print("连接成功")
                let JSON = resp.result.value
                callback!(result: JSON)
            }
        }
    }
}
```
PersistencyManager将登录成功与否数据通过广播发送出去ViewController接受处理，如果登录成功将用户常用数据存入NSUserDefaults
```swift
class PersistencyManager: NSObject {
    
    func loginOnlineUser(loginResults:NSArray){
        let comment = loginResults[0]["comment"] as! String
        //将登录结果通过广播发送
        NSNotificationCenter.defaultCenter().postNotificationName("LoginActionHasFinished", object: self, userInfo: ["comment":comment])
        if comment == "login_success"{
            //将用户信息存入NSUserDefaults
            let onlineUser = OnlineUser(code: loginResults[1][0][0] as! String, name: loginResults[1][0][1]! as! String, teamCode: loginResults[1][0][2]! as! String, job: loginResults[1][0][3]!  as! String, depaCode: loginResults[1][0][4]! as! String, depaName: (loginResults[1][0][5] as? String)!)
            //转换为NSDate
            let onlineUserDate: NSData = NSKeyedArchiver.archivedDataWithRootObject(onlineUser)
            let user: NSUserDefaults = NSUserDefaults.standardUserDefaults()
            user.setObject(onlineUserDate, forKey: "onlineUser")
        }
    }
}
```
取出NSUserDefaults的数据
```swift
func test(){
        let user = NSUserDefaults.standardUserDefaults()
        if(user.objectForKey("onlineUser") != nil){
            let onlineUserData:NSData = user.objectForKey("onlineUser") as! NSData
            let onlineUser: OnlineUser = NSKeyedUnarchiver.unarchiveObjectWithData(onlineUserData) as! OnlineUser
            print(onlineUser.description)
        }else{
        }
    }
```