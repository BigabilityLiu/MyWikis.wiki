###普通动画
```swift
heading.center.x  -= view.bounds.width

UIView.animate(withDuration: 0.5) {
    self.heading.center.x += self.view.bounds.width
}
```
###手动创造一个类立方体动画
```swift
enum AnimationDirection: Int {
    case positive = 1
    case negative = -1
}

    func cubeTransition(label: UILabel , text: String, direction: AnimationDirection){
        let auxLabel = UILabel(frame: label.frame)
        auxLabel.text = text
        auxLabel.font = label.font
        auxLabel.textAlignment = label.textAlignment
        auxLabel.textColor = label.textColor
        auxLabel.backgroundColor = label.backgroundColor
        
        let auxLabelOffset = CGFloat(direction.rawValue) * label.frame.height/2
        
        auxLabel.transform = CGAffineTransform(scaleX: 1, y: 0.05).concatenating(CGAffineTransform(translationX: 0, y: auxLabelOffset))
        
        label.superview?.addSubview(auxLabel)
        
        UIView.animate(withDuration: 0.5, delay: 0, options: .curveEaseOut, animations: { 
            auxLabel.transform = .identity
            label.transform = CGAffineTransform(scaleX: 1, y: 0.05).concatenating(CGAffineTransform(translationX: 0, y: -auxLabelOffset))
        }) { (_) in
            label.text = auxLabel.text
            label.transform = .identity
            
            auxLabel.removeFromSuperview()
        }
    }

```