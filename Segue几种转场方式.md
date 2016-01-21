以下简称声明:初始场景控制器vc1，vc1前有一个NavigationController。待转场到的控制器vc2，vc2不带有导航器。点击vc1中tableView的cell转场到vc2
### 当vc1和vc2在storyboard中都有声明，且中间有连线segue且有Identifier为，通过Id转场
```swift
    func tableView(tableView: UITableView, didSelectRowAtIndexPath indexPath: NSIndexPath) {
        //1
        self.performSegueWithIdentifier("ShowEmployeeInfoSegue", sender: self.tableView.indexPathForSelectedRow)
    }
    override func prepareForSegue(segue: UIStoryboardSegue, sender: AnyObject?) {
        if segue.identifier == "ShowEmployeeInfoSegue"{
            let employeeInfoVC = segue.destinationViewController as! EmployeeInfoViewController
            employeeInfoVC.employee = departmentList[sender!.section][sender!.row] as! Employee
        }
    }
```
1中sender可以记录触发控件的信息，比如被点击的cell的section和row，顺带把信息传送过去
### 当vc1和vc2在storyboard中有声明,但中间没有连线
```swift
   func tableView(tableView: UITableView, didSelectRowAtIndexPath indexPath: NSIndexPath) {
        print(indexPath.row)
        //通过id找到要转场到的viewController
        let employeeInfoVC = UIStoryboard(name: "Main", bundle: NSBundle.mainBundle()).instantiateViewControllerWithIdentifier("EmployeeInfoViewController")
        //手动添加一个专场
        let segue = UIStoryboardSegue(identifier: "ShowEmployeeInfoSegue", source: self, destination: employeeInfoVC)
        //准备要传值的数据
        self.prepareForSegue(segue, sender: self.tableView.indexPathForSelectedRow)
    }
    
    override func prepareForSegue(segue: UIStoryboardSegue, sender: AnyObject?) {
        if segue.identifier == "ShowEmployeeInfoSegue"{
            let employeeInfoVC = segue.destinationViewController as! EmployeeInfoViewController
            //设定数据
            employeeInfoVC.employee = departmentList[sender!.section][sender!.row] as! Employee
            //转场后数据正常，目的vc带有navigationController
            self.navigationController?.pushViewController(employeeInfoVC, animated: true)
            //转场后数据正常，但目的vc不带有navigationController
            //self.presentViewController(employeeInfoVC, animated: true, completion: nil)
        }
    }
```
### vc1和vc2的转场问题解决了，但是现在又多了一种跟复杂的情况，v1中有个searchBar，v3是v1的搜索结果ResultstableViewController，v3时没有导航器的，现在的需求是，在v3中点击cell同样转场到v2中，应该怎么做
```swift
    override func tableView(tableView: UITableView, didSelectRowAtIndexPath indexPath: NSIndexPath) {
        print(indexPath.row)
        let employeeInfoVC = UIStoryboard(name: "Main", bundle: NSBundle.mainBundle()).instantiateViewControllerWithIdentifier("EmployeeInfoViewController")
        let segue = UIStoryboardSegue(identifier: "ShowEmployeeInfoSegue", source: self, destination: employeeInfoVC)
        self.prepareForSegue(segue, sender: self.tableView.indexPathForSelectedRow)
    }
    
    override func prepareForSegue(segue: UIStoryboardSegue, sender: AnyObject?) {
        if segue.identifier == "ShowEmployeeInfoSegue"{
            print("ShowEmployeeInfoSegue")
            let employeeInfoVC = segue.destinationViewController as! EmployeeInfoViewController
            employeeInfoVC.employee = filterArray[sender!.row] as! Employee
            //因为这个vc是没有navigationController的，所以此方法无效
//            self.navigationController?.pushViewController(employeeInfoVC, animated: true)
            //这个可以正常转场，可是转场过去没有导航器啊！回不来啊！
            self.presentViewController(employeeInfoVC, animated: true, completion: nil)
        }
    }
```
怎么办怎么办，要不手动加一个吧,经过测试后得到下面这个最佳办法
```swift
    override func prepareForSegue(segue: UIStoryboardSegue, sender: AnyObject?) {
        if segue.identifier == "ShowEmployeeInfoSegue"{
            let employeeInfoVC = segue.destinationViewController as! EmployeeInfoViewController
            employeeInfoVC.employee = filterArray[sender!.row] as! Employee
            //手动添加个控制器
            let navc = UINavigationController(rootViewController: employeeInfoVC)
            //从控制器跳转过去
            self.presentViewController(navc, animated: true, completion: nil)
        }
    }
```
终于转场成功了，而且导航栏和数据都跳转成功哦<br>
但是，又是但是，v2里虽然又导航起，但是没有返回按钮啊，好吧，机智的我又想出了下面这个办法<br>
```swift
    override func prepareForSegue(segue: UIStoryboardSegue, sender: AnyObject?) {
        if segue.identifier == "ShowEmployeeInfoSegue"{
            let employeeInfoVC = segue.destinationViewController as! EmployeeInfoViewController
            employeeInfoVC.employee = filterArray[sender!.row] as! Employee
            let navc = UINavigationController(rootViewController: employeeInfoVC)
            self.presentViewController(navc, animated: true, completion: nil)
            //手动加个返回器，冒牌的<好假好吗
            employeeInfoVC.navigationItem.leftBarButtonItem = UIBarButtonItem(title: "<通讯录", style: UIBarButtonItemStyle.Plain, target: employeeInfoVC, action: "back")
        }
    }
```
然后在v2控制器中，也就是EmployeeInfoViewController中加个返回方法
```swift
    func back(){
        self.dismissViewControllerAnimated(true, completion: nil)
    }
```
Genuis!<br>
其实虽然功能是完成了，但是其实是七拼八凑糊泥墙糊上去的，还存在一些问题，等我有很好的方法了会补充，如果你有好的办法赶紧告诉我吧。😄<br>
昨晚又想了一个办法。本来的结构是这样的，v1是一个有初始数据的tableVC，v3是v1的搜索结果tableVC，也就是在v1上加了个UISearchController后v3用于刷新数据。v2是用户点击cell后展现cell的详细信息。所以现在的操作是这样：把v1的搜索结果也放在v1中，也就是去掉v3不要了，所以只要考虑一种转场方式。实际操作中确实好点流利点。