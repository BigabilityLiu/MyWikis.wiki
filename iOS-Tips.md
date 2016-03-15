###多线程
```swift
                    let qos = Int(QOS_CLASS_USER_INITIATED.rawValue)
                    dispatch_async(dispatch_get_global_queue(qos, 0), { () -> Void in
                        cell.headPortrait.image = LibraryAPI.sharedInstance.getAvatar(employee.code!)
                    })
```