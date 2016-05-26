函数参数传入指针
```swift
func increment(inout value: Int) {
    value++
}

var m = 10
increment(&m)
m//m的值变为11
```