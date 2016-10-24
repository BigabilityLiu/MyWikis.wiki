###多线程
方法一
```swift
    let qos = Int(QOS_CLASS_USER_INITIATED.rawValue)
    dispatch_async(dispatch_get_global_queue(qos, 0), { () -> Void in
    cell.headPortrait.image = LibraryAPI.sharedInstance.getAvatar(employee.code!)
    })
```
方法二
```swift
        var currQueue = dispatch_get_global_queue(DISPATCH_QUEUE_PRIORITY_DEFAULT, 0)
        //currQueue = dispatch_queue_create("com.boxueio.images", DISPATCH_QUEUE_CONCURRENT)//并行
        //let serialQueue1 = dispatch_queue_create("com.boxueio.images", DISPATCH_QUEUE_SERIAL)//串行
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

点击其中一个cell，展开cell显示更多内容
```swift
 func addNotesViewToCell(cell: ChecklistItemTableViewCell){
        print("addNotesViewToCell")
        notesView.heightAnchor.constraintEqualToConstant(notesViewHeight).active = true
        notesView.clipsToBounds = true
        
        cell.stackView.addArrangedSubview(notesView)
    }
    func removeNotesView() {
        if let stackView = notesView.superview as? UIStackView {
            stackView.removeArrangedSubview(notesView)
            notesView.removeFromSuperview()
        }
    }
}
    override func tableView(tableView: UITableView,
                            didSelectRowAtIndexPath indexPath: NSIndexPath) {
        // 1
        guard let cell = tableView.cellForRowAtIndexPath(indexPath) as?
            ChecklistItemTableViewCell else {
                return
        }
        
        // 2
        tableView.beginUpdates()
        // 3
        if cell.stackView.arrangedSubviews.contains(notesView) {
            removeNotesView()
        } else {
            addNotesViewToCell(cell)
            
            // 4
            notesTextView.text = checklist.items[indexPath.row].notes
        }
        
        // 5
        tableView.endUpdates()
    }

}
```
###动画
####转场动画
```swift
        let ca = CATransition()
        ca.type = "cube"//"push"...
        ca.subtype = kCATransitionFromLeft//"FromRight"...
        ca.duration = 0.5
        imageView.layer.addAnimation(ca, forKey: nil)
```
####不显示statueBar
```swift
    override func prefersStatusBarHidden() -> Bool {
        return true
    }
```
####转场，跳转到之前的页面（在有navigationController的视图栈中）
```swift 
let vc = self.navigationController!.viewControllers[0]
                        self.navigationController?.popToViewController(vc, animated: true)
//                        for vc in self.navigationController!.viewControllers{
//                            if vc.isKindOfClass(XXXVC){
//                                self.navigationController?.popToViewController(vc, animated: true)
//                            }
//                        }
```
###键盘弹出时监控是否挡住文本框并编辑
```
var editingTextField: UITextField!

//注册通知，监控键盘弹出消失事件
        NSNotificationCenter.defaultCenter().addObserver(self, selector: #selector(AddSerChangeMoney.keyboardWillShow(_:)), name: UIKeyboardWillShowNotification, object: nil)
        NSNotificationCenter.defaultCenter().addObserver(self, selector: #selector(AddSerChangeMoney.keyboardWillHide(_:)), name: UIKeyboardWillHideNotification, object: nil)

func textFieldShouldBeginEditing(textField: UITextField) -> Bool {
        editingTextField = textField
        return true
    }

func keyboardWillShow(notification: NSNotification){
        guard editingTextField != nil else { return }
        let info: NSDictionary = notification.userInfo!
        let keyboardSize = info.objectForKey(UIKeyboardFrameEndUserInfoKey)?.CGRectValue().size
        let frame = editingTextField.frame
        let y = frame.origin.y + frame.size.height - (self.view.frame.size.height - keyboardSize!.height)
        let animationDuration: NSTimeInterval = 0.3
        UIView.beginAnimations("ResizeView", context: nil)
        UIView.setAnimationDuration(animationDuration)
        if y > 0 {
            self.view.frame = CGRectMake(0, -y, self.view.frame.size.width, self.view.frame.size.height)
        }
        UIView.commitAnimations()
    }
    func keyboardWillHide(notification: NSNotification){
        let animationDuration: NSTimeInterval = 0.3
        UIView.beginAnimations("ResizeView", context: nil)
        UIView.setAnimationDuration(animationDuration)
        self.view.frame = CGRectMake(0, 0, self.view.frame.size.width, self.view.frame.size.height)
        UIView.commitAnimations()
    }
```
###navigationbar常见操作
```swift
self.navigationController?.navigationBar.barTintColor = UIColor.fwNavigationBarColor()
        self.navigationController?.navigationBar.tintColor = UIColor.whiteColor()
        self.navigationController?.navigationBar.titleTextAttributes = NSDictionary(object: UIColor.whiteColor(),forKey:NSForegroundColorAttributeName) as? [String : AnyObject]
//去除转场后下一级的白雾效果
        self.navigationController?.navigationBar.translucent = false
```
###tableView头图片下拉放大效果
```swift
var imageView = UIImageView()
```
```swift
        imageView.frame = CGRectMake(0, 0, self.view.frame.width, 180)
        imageView.image = UIImage(named: "img")
        self.view.addSubview(imageView)//UITableViewContronller
        tableView.tableHeaderView = UIView(frame: CGRectMake(0, 0, self.view.frame.width, 180))
```
```swift
override func scrollViewDidScroll(scrollView: UIScrollView) {
        let offY = scrollView.contentOffset.y
        print(offY)
        if offY < 0{
            imageView.frame = CGRectMake(offY/2, offY, self.view.frame.width - offY, 180 - offY)
        }
    }
```
###对约束进行操作
```swift
@IBOutlet var imageViewTopConstraint: NSLayoutConstraint!
imageViewLeadingConstraint.constant = 100
view.layoutIfNeeded()
```
###滑动tableView时隐藏navigationController
```swift
        self.navigationController?.hidesBarsOnSwipe = true
```
当你的tableView需要有排序功能时，拖动tableViewCell移动的Pan手势和滑动隐藏的手势会重合，所以需要做
```swift
        if tableView.isEditing {
            self.navigationController?.barHideOnSwipeGestureRecognizer.cancelsTouchesInView = false
        }else{
            self.navigationController?.barHideOnSwipeGestureRecognizer.cancelsTouchesInView = true
        }
```