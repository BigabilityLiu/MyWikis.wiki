###多线程
```swift
                    let qos = Int(QOS_CLASS_USER_INITIATED.rawValue)
                    dispatch_async(dispatch_get_global_queue(qos, 0), { () -> Void in
                        cell.headPortrait.image = LibraryAPI.sharedInstance.getAvatar(employee.code!)
                    })
```
方法一
```swift 
let serialQueue1 = 
    dispatch_queue_create("com.boxueio.images", 
    DISPATCH_QUEUE_SERIAL)
dispatch_async(serialQueue1, {
    let img1 = 
    	Downloader.downloadImageWithURL(self.imageUrls[0])

    dispatch_async(dispatch_get_main_queue(), {
        self.image1.image = img1
        self.image1.clipsToBounds = true
    })
    // Omit for simplicity...
})
```
方法二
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
方法三
```swift
//声明一个队列
 let queue = NSOperationQueue()
    
    @IBAction func cancelDownload(sender: AnyObject) {
//取消对列操作
        self.queue.cancelAllOperations()
    }
    
    @IBAction func downloadImages(sender: UIButton) {
//使用闭包添加操作
        queue.addOperationWithBlock({
            let img1 = Downloader.downloadImageWithURL(self.imageUrls[0])
            //到主线程更新UI
            NSOperationQueue.mainQueue().addOperationWithBlock({
                self.image1.image = img1
                self.image1.clipsToBounds = true
            })
        })
        
        let op2 = NSBlockOperation(block: {
            let img2 = Downloader.downloadImageWithURL(self.imageUrls[1])
            
            NSOperationQueue.mainQueue().addOperationWithBlock({
                self.image2.image = img2
                self.image2.clipsToBounds = true
            })
        })
        //线程结束后动作
        op2.completionBlock = { print("image2 downloaded") }
        
        let op3 = NSBlockOperation(block: {
            let img3 = Downloader.downloadImageWithURL(self.imageUrls[2])
            
            NSOperationQueue.mainQueue().addOperationWithBlock({
                self.image3.image = img3
                self.image3.clipsToBounds = true
            })
        })
        op3.completionBlock = { print("image3 downloaded") }
        
        let op4 = NSBlockOperation(block: {
            let img4 = Downloader.downloadImageWithURL(self.imageUrls[3])
            
            NSOperationQueue.mainQueue().addOperationWithBlock({
                self.image4.image = img4
                self.image4.clipsToBounds = true
            })
        })
        op4.completionBlock = { print("image4 downloaded") }
        //添加依赖性，先执行完op4才能运行op3
        op3.addDependency(op4)
        op2.addDependency(op3)
        
        queue.addOperation(op4)
        queue.addOperation(op3)
        queue.addOperation(op2)
    }
}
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