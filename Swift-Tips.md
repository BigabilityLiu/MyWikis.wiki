###函数参数传入指针
```swift
func increment(inout value: Int) {
    value++
}

var m = 10
increment(&m)
m//m的值变为11
```
###KVO
被监控的类，需要加dynamic
```swift
class MyKVO: NSObject {
    dynamic var num: Int = 0
}
```
监控属性的类
```swift
    var myKVO: MyKVO!
    override func viewDidLoad() {
        super.viewDidLoad()
        self.myKVO = MyKVO()
        self.myKVO.addObserver(self, forKeyPath: "num", options: [.new], context: &myKVO)
    }
    override func observeValue(forKeyPath keyPath: String?, of object: Any?, change: [NSKeyValueChangeKey : Any]?, context: UnsafeMutableRawPointer?) {
        if  change != nil && keyPath == "num" && context == &myKVO{
            let c = change![NSKeyValueChangeKey.newKey]
            self.label.text = "当前的num值为\(c)"
        }
    }
    @IBAction func didClickOnStart(_ sender: AnyObject) {
        self.myKVO.num += 1
    }
    
```