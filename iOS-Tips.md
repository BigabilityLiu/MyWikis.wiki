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