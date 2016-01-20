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
