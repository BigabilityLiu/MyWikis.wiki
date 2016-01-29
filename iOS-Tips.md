###修改stausBar颜色状态
1）在info.plist中添加`View controller-based status bar appearance`项，使用默认的`NO`即可
2）设置状态
`UIApplication.sharedApplication().setStatusBarStyle(UIStatusBarStyle.LightContent, animated: false)`

###关于navigationBar的修改
```SWIFT
let naVC = vc as! UINavigationController
//设置navigationBar的标题颜色为白色
naVC.navigationBar.titleTextAttributes = NSDictionary(object: UIColor.whiteColor(),forKey:NSForegroundColorAttributeName) as? [String : AnyObject]
//设置其他比如item的颜色
naVC.navigationBar.tintColor = UIColor.whiteColor()
//设置navigationBar的颜色
naVC.navigationBar.barTintColor = UIColor.whiteColor()
```
###修改searchBar的取消按钮
```swift
//先使searcher显示出cancel按钮，才能对其进行设置
searchBar.setShowsCancelButton(true, animated: true)
let button = searchBar.valueForKey("cancelButton")
button?.setTitle("取消", forState: .Normal)
button?.setTitleColor(navigationBarOppositeColor, forState: UIControlState.Normal)
//设置完毕之后隐藏取消按钮，等到使用时候再显示
searchBar.setShowsCancelButton(false, animated: true)
```

###Swift String 的处理
```swift
var str = "Hello, playground"
//查
let startC = str[str.startIndex.successor()]//e
let endC = str[str.endIndex.predecessor()]//d
let o = str[str.startIndex.advancedBy(4)]//o
//增
str.insert("!", atIndex: str.endIndex)//"Hello, playground!"
str.insertContentsOf("I'm Liu".characters, at: str.endIndex)//"Hello, playground!I'm Liu"
//减
str.removeAtIndex(str.endIndex.predecessor())
print(str)
let range = str.endIndex.advancedBy(-6)..<str.endIndex
str.removeRange(range)//"Hello, playground!"
```