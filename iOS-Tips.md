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
###NSPredicatee谓词🔍
####在CoreData中的简单使用
```swift
do{
       let fetchRequest = NSFetchRequest(entityName: "Employee")
       fetchRequest.predicate = NSPredicate(format: "deptName = %@","信息技术部")
       let results = try managedContext.executeFetchRequest(fetchRequest) as! [Employee]
       if results.count > 0{
          print(results)
       }
   }catch let error as NSError{
       print("获取通讯录数据出错: \(error)")
}
```
####把一个数组通过过滤得到另外一个数组
名字以"刘"开头或者工号以"11"开头
```swift
let predicate = NSPredicate(format: "name CONTAINS %@ || code BEGINSWITH %@","刘","11")
let results = originalArray.filteredArrayUsingPredicate(predicate)
```
符合正则表达式
```swift
let predicate = NSPredicate(format: name MATCHES 'T[a-z]*k')
```
符合其中的一个
```swift
let predicate = NSPredicate(format: name IN {'Tacmk','Jack Tomphon'})
```
在两者之间
```swift
let predicate = NSPredicate(format: age BETWEEN { %@ , %@ }, NSNumber(int: 24),NSNumber(int: 25))
```
###导航栏Navigation
设置标题不是以下几种
```swift
self.navigationController?.navigationItem.title = "查 找"
self.navigationController?.title = "查 找"
self.navigationController?.navigabar....
```
而是
```swift
self.title = "查 找"
self.navigationItem.title = "查 找"
```
设置导航栏背景颜色
```swift
self.navigationController?.navigationBar.barTintColor = navigationColor
```
设置导航栏item颜色
```swift
self.navigationController?.navigationBar.titleTextAttributes = NSDictionary(object: UIColor.whiteColor(),forKey: NSForegroundColorAttributeName) as? [String : AnyObject]
```
###转场传值
```swift
func tableView(tableView: UITableView, didSelectRowAtIndexPath indexPath: NSIndexPath) {
        self.performSegueWithIdentifier("ShowEmployeeInfoSegue", sender: self.tableView.indexPathForSelectedRow)
    }
    
    override func prepareForSegue(segue: UIStoryboardSegue, sender: AnyObject?) {
        if segue.identifier == "ShowEmployeeInfoSegue"{
            let employeeInfoVC = segue.destinationViewController as! EmployeeInfoViewController
            employeeInfoVC.employee = departmentList[sender!.section][sender!.row] as! Employee
        }
    }
```
sender可以存入要交互的控件信息`sender: self.tableView.indexPathForSelectedRow`
###tableView和cell中的label自适应
原理就是先让label(signatures)根据自身高度自适应的到一个最佳的size，然后cell的高度根据这个size设定cell的高度<br>
⚠️无论是通过storyboard还是代码创建的label设定约束时候都不能定死（废话）
1.  算出label的最佳size
```swift
func initSignaturesLabelSize(){
     signatures.numberOfLines = 0
     let signaturesLabelSize = signatures.sizeThatFits(CGSizeMake(signatures.frame.size.width, CGFloat(MAXFLOAT)))
     signatures.frame = CGRectMake(signatures.frame.origin.x, signatures.frame.origin.y, signatures.frame.size.width, signaturesLabelSize.height)
    }
```
2.  设定cell高度
```swift
override func tableView(tableView: UITableView, heightForRowAtIndexPath indexPath: NSIndexPath) -> CGFloat {
    if indexPath.section == 0{
          return signatures.frame.height*1.8 < 45 ?  45 : signatures.frame.height*1.8
    }else {
          return 45
    }
}
```
默认返回45，label行超过45时返回 signatures.frame.height*1.8 ，为什么返回这个值我也不知道，只是我测试了很多次得到了这个最佳值如果使用像 signatures.frame.height + 40 的话会不准确，因外还有另外一个未知值随label的高度在变化
####好吧我又找到了个更简单的方法
把上面的第一段修改为
```swift
signatures.numberOfLines = 0
signatures.sizeToFit()
```
第二段不用改。搞定走人