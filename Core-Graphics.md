基本画图使用
```swift
import UIKit

class TestView: UIView {
    
    override init(frame: CGRect) {
        super.init(frame: frame)
        self.backgroundColor = UIColor.clearColor()
    }
    
    required init(coder aDecoder: NSCoder) {
        fatalError("init(coder:) has not been implemented")
    }
    
    override func drawRect(rect: CGRect) {
            // Drawing code
            
            let context =  UIGraphicsGetCurrentContext()//获取画笔上下文
            
            
            CGContextSetAllowsAntialiasing(context, true) //抗锯齿设置
            
            //画点
            //CGContextSetLineWidth(context, 50);
            CGContextFillEllipseInRect(context, CGRectMake(75, 75, 50, 50))
            CGContextSetLineWidth(context, 5) //设置画笔宽度
            
            //画直线
            CGContextMoveToPoint(context, 10, 20);
            CGContextAddLineToPoint(context, 100, 100);
            CGContextStrokePath(context)
            
            //画圆
            CGContextAddEllipseInRect(context, CGRectMake(50,50,100,100)); //画圆
            CGContextStrokePath(context) //关闭路径
            
            
            //通过画弧画圆
            //弧度=角度乘以π后再除以180
            //角度=弧度除以π再乘以180
            CGContextSetStrokeColorWithColor(context, UIColor.redColor().CGColor) //设置画笔颜色
            CGContextAddArc(context, 100, 100, 50, 0, CGFloat(270*M_PI/180), 0) //画弧
            CGContextStrokePath(context)//关闭路径
        
            
            //画字符串
            let str:NSString = "Som";
            str.drawAtPoint(CGPointMake(100, 200), withAttributes: nil);
            
            //画图片
            CGContextSetShadow(context, CGSizeMake(3, 3),10)
            let img:UIImage = UIImage(named: "1")!
//            img.drawAtPoint(CGPointMake(50, 250))
            img.drawInRect(CGRectMake(150, 150, 150, 300))
            // CGContextDrawImage(context, CGRectMake(100, 250, 100, 100),img.CGImage)
            CGContextSetShadow(context, CGSizeMake(0, 0), 0)
            
            //使用path画图
            let p1:CGMutablePathRef = CGPathCreateMutable();
            
            CGPathMoveToPoint(p1, nil, 50, 250)
            
            CGPathAddLineToPoint(p1, nil, 50, 350)
            
            CGContextAddPath(context, p1)
            CGContextStrokePath(context)//关闭路径
    }
}
```
点触产生小图标
ViewController.swift
```swift

    override func touchesBegan(touches: Set<UITouch>, withEvent event: UIEvent?) {
        for touch in touches{
            let circleCenter = touch.locationInView(view)
            let circleWidth = CGFloat(50 + (arc4random() % 50))
            let circleHeight = circleWidth
            
            let circleView = TestView(frame: CGRectMake(circleCenter.x - circleWidth/2,circleCenter.y - circleHeight/2,50,50))
            circleView.alpha = 0
            self.view.addSubview(circleView)
            
            UIView.animateWithDuration(2, delay: 0, options: .CurveEaseInOut, animations: { 
                circleView.alpha = 1
                }, completion: nil)
        }
    }
```
TestView.swift
```swift
override func drawRect(rect: CGRect) {
        let emoji:[String] = ["💋","👫","🌹","🌺","🍉","🎯","❤️","🐶"]
        let context =  UIGraphicsGetCurrentContext()//获取画笔上下文
        let j = Int(arc4random() % 8)
        let str:NSString = emoji[j]
        
        let font = UIFont.systemFontOfSize(30)
        let color = UIColor.redColor()
        let style = NSMutableParagraphStyle()
        style.alignment = NSTextAlignment.Left
        
        str.drawInRect(CGRectMake(0,0,40,40), withAttributes: [NSFontAttributeName:font,NSForegroundColorAttributeName:color,NSParagraphStyleAttributeName:style])
        CGContextStrokePath(context);
    }
```