###多线程
```swift
                    let qos = Int(QOS_CLASS_USER_INITIATED.rawValue)
                    dispatch_async(dispatch_get_global_queue(qos, 0), { () -> Void in
                        cell.headPortrait.image = LibraryAPI.sharedInstance.getAvatar(employee.code!)
                    })
```
```swift
        var currQueue = dispatch_get_global_queue(DISPATCH_QUEUE_PRIORITY_DEFAULT, 0)
        //currQueue = dispatch_queue_create("com.boxueio.images", DISPATCH_QUEUE_CONCURRENT)
        
        dispatch_async(currQueue, {
            let img1 = Downloader.downloadImageWithURL(self.imageUrls[0])
            dispatch_async(dispatch_get_main_queue(), {
                self.image1.image = img1
                self.image1.clipsToBounds = true
            })
        })
```
###UITableView

```swift
override func tableView(tableView: UITableView,
                            cellForRowAtIndexPath indexPath: NSIndexPath) -> UITableViewCell {
        let cell = tableView.dequeueReusableCellWithIdentifier(
            "EpisodeItem", forIndexPath: indexPath)
        //重点: 为实现不同展现方式，比如要实现一行放两个label或放一个长label可以再cell的同一位置设置重叠的两个label，然后通过tag获取不同的Label赋值，
        let label = cell.viewWithTag(1024) as! UILabel
        
        label.text = title
        //设置cell的右边属性
        cell.accessoryType = self.episodeListItems[indexPath.row].finished ? .Checkmark : .None
        return cell
    }
```
点击cell之后自动反选
```swift
override func tableView(tableView: UITableView, didSelectRowAtIndexPath indexPath: NSIndexPath) {
        tableView.deselectRowAtIndexPath(indexPath, animated: true)
    }
```