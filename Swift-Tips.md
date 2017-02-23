###ASCII码与String的转换
```swift
String(UnicodeScalar(65)!)//A
Array("ABC".utf8)//[65,66,67]
```
###函数参数传入指针
```swift
func increment(inout value: Int) {
    value++
}

var m = 10
increment(&m)
m//m的值变为11
```
###KVO的简单使用
被监控的类，需要加dynamic
```swift
class MyKVO: NSObject {
    dynamic var num: Int = 0
}
```
监控属性的类
```swift
    var myKVO: MyKVO!
    @IBOutlet weak var sliderValueLabel: UILabel!
    override func viewDidLoad() {
        super.viewDidLoad()
        self.myKVO = MyKVO()
        self.myKVO.addObserver(self, forKeyPath: "num", options: [.new], context: &nil)

        sliderValueLabel.addObserver(self, forKeyPath: "text", options: [.old,.new], context: nil)
    }
    override func observeValue(forKeyPath keyPath: String?, of object: Any?, change: [NSKeyValueChangeKey : Any]?, context: UnsafeMutableRawPointer?) {
        if let object = object! as? MyKVO{
            if  object == myKVO && change != nil && keyPath == "num"{
                let c = change![NSKeyValueChangeKey.newKey]
                self.label.text = "当前的num值为\(c!)"
            }
        }
        if let object = object! as? UILabel{
            if  object == sliderValueLabel && change != nil && keyPath == "text"{
                let old = change![.oldKey]
                let new = change![.newKey]
                self.label.text = "\(old!)--->\(new!)"
            }
        }
    }
    @IBAction func didClickOnStart(_ sender: AnyObject) {
        self.myKVO.num += 1
    }
    @IBAction func sliderValueChanged(_ sender: UISlider) {
        self.sliderValueLabel.text = "\(sender.value * 100.0)"
    }
```
####方法的默认参数
```swift
//如果在给方法的参数添加一个默认值的话
func changeFlight(to data: FlightData,animated: Bool = false) {}
//在调用的时候就可以有两种方法
changeFlight(to: londonToParis)
changeFlight(to: londonToParis, animated: true)
//避免了把方法写两遍
```