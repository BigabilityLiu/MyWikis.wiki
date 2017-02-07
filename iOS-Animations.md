###普通动画
```swift
heading.center.x  -= view.bounds.width

UIView.animate(withDuration: 0.5) {
    self.heading.center.x += self.view.bounds.width
}
```