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
###帧动画
```swift
func planeDepart(){
        let originalCenter = planeImage.center
        //withDuration 总共时长3s,delay 延迟0s发生
        UIView.animateKeyframes(withDuration: 3, delay: 0, options: [], animations: {
            //动画从0s开始，持续时间3s*0.25
            UIView.addKeyframe(withRelativeStartTime: 0, relativeDuration: 0.25, animations: {
                self.planeImage.center.x += 80
                self.planeImage.center.y -= 10
            })
            //动画从0.1 * 3s开始，持续时间3s*0.4
            UIView.addKeyframe(withRelativeStartTime: 0.1, relativeDuration: 0.4, animations: { 
                self.planeImage.transform = CGAffineTransform(rotationAngle: -.pi/8)
            })
            //动画从0.25 * 3s开始，持续时间3s*0.25
            UIView.addKeyframe(withRelativeStartTime: 0.25, relativeDuration: 0.25) {
                self.planeImage.center.x += 100.0
                self.planeImage.center.y -= 50.0
                self.planeImage.alpha = 0.0
            }
            UIView.addKeyframe(withRelativeStartTime: 0.51, relativeDuration: 0.01, animations: { 
                self.planeImage.transform = .identity
                self.planeImage.center = CGPoint(x: 0, y: originalCenter.y)
            })
            UIView.addKeyframe(withRelativeStartTime: 0.55, relativeDuration: 0.45, animations:{ self.planeImage.alpha = 1
                self.planeImage.center = originalCenter
            })
        }) { (_) in
        }
    }
```