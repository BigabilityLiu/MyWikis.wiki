###多线程
```swift
                    let qos = Int(QOS_CLASS_USER_INITIATED.rawValue)
                    dispatch_async(dispatch_get_global_queue(qos, 0), { () -> Void in
                        cell.headPortrait.image = LibraryAPI.sharedInstance.getAvatar(employee.code!)
                    })
```
###UITableView
设置cell的右边属性
```swift
cell.accessoryType = self.episodeListItems[indexPath.row].finished ? .Checkmark : .None
```
点击cell之后自动反选
```swift
override func tableView(tableView: UITableView, didSelectRowAtIndexPath indexPath: NSIndexPath) {
        tableView.deselectRowAtIndexPath(indexPath, animated: true)
    }
```
