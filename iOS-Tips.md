###多线程
[两者对比](http://swift.gg/2016/01/08/ios-concurrency-getting-started-with-nsoperation-and-dispatch-queues/)
####Grand Center Dispatch(GCD)
[简书Swift3.0教程](http://www.jianshu.com/p/f042432e2d7d)
```swift
//        let currQueue = DispatchQueue.global()//默认并行，.default
//        let currQueue = DispatchQueue.global(qos: DispatchQoS.QoSClass.userInitiated)//并行
        let currQueue = DispatchQueue(label: "TestSerial")//默认串行
        
        currQueue.async {
            let img4 = Downloader.downloadImageWithURL(imageURLs[3])
            DispatchQueue.main.async {
                self.imageView4.image = img4
                self.imageView4.clipsToBounds = true
            }
        }
        currQueue.async {
            let img3 = Downloader.downloadImageWithURL(imageURLs[2])
            DispatchQueue.main.async {
                self.imageView3.image = img3
                self.imageView3.clipsToBounds = true
            }
        }
        currQueue.async {
            let img1 = Downloader.downloadImageWithURL(imageURLs[0])
            DispatchQueue.main.async {
                self.imageView1.image = img1
                self.imageView1.clipsToBounds = true
            }
        }
        currQueue.async {
            let img2 = Downloader.downloadImageWithURL(imageURLs[1])
            DispatchQueue.main.async {
                self.imageView2.image = img2
                self.imageView2.clipsToBounds = true
            }
        }
```
####OperationQueue
[雷纯锋教程](http://blog.leichunfeng.com/blog/2015/07/29/ios-concurrency-programming-operation-queues/)
默认并行
```swift
    let queue = OperationQueue()
    var op2 = Operation()
    var op3 = Operation()
    var op4 = Operation()
    queue.addOperation { 
            let img1 = Downloader.downloadImageWithURL(imageURLs[0])
            OperationQueue.main.addOperation {
                self.imageView1.image = img1
            }
        }
        op2 = BlockOperation {
            let img2 = Downloader.downloadImageWithURL(imageURLs[1])
            OperationQueue.main.addOperation {
                self.imageView2.image = img2
            }
        }
        op3 = BlockOperation {
            let img3 = Downloader.downloadImageWithURL(imageURLs[2])
            OperationQueue.main.addOperation {
                self.imageView3.image = img3
            }
        }
        op3.completionBlock = { print("image3 downloaded") }//完成后
        op4 = BlockOperation {
            let img4 = Downloader.downloadImageWithURL(imageURLs[3])
            OperationQueue.main.addOperation {
                self.imageView4.image = img4
            }
        }
        op3.addDependency(op4)//先执行4后执行3
        op2.addDependency(op3)//先执行3后执行2
        
        queue.addOperation(op2)
        queue.addOperation(op3)
        queue.addOperation(op4)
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