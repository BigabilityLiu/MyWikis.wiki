[官方文档](https://developer.apple.com/library/ios/documentation/Swift/Conceptual/Swift_Programming_Language/Initialization.html#//apple_ref/doc/uid/TP40014097-CH18-ID203)
[翻译文档](http://wiki.jikexueyuan.com/project/swift/chapter2/14_Initialization.html)
## Initializers
通过定义构造器(Initializers)`e.g. init(){}`来实现构造过程，这些构造器可以看做是用来创建特定类型新实例的特殊方法。与 Objective-C 中的构造器不同，Swift 的构造器无需返回值，它们的主要任务是保证新实例在第一次使用前完成正确的初始化。

类的实例也可以通过定义析构器(deinitializer) `e.g. deinit{}`在实例释放之前执行特定的清除工作。

###默认构造器：如果没有自定义构造器，类和结构体会有默认构造器
####类的默认构造器
```Swift
class ShoppingListItem {
    var name: String?
    var quantity = 1
}
var item = ShoppingListItem()//item的name值默认为nil，quantity值默认为1
```
1.类的默认构造器就一个 `init(){}`<br>
2.类的默认构造器有默认值。<br>
####值类型的默认构造器
```Swift
struct Size {
    var width = 0.0, height = 0.0
}
let size1= Size()//默认构造器1
let size2= Size(width: 自定义值1, height: 自定义值2)//默认构造器2
```
1.如果没有给结构体定义构造器，他会有两个默认构造器<br>
2.结构体的默认构造器没有默认值，所以在使用时候得加上自定义值。如果结构体没有提供自定义的构造器，它们将自动获得一个逐一成员构造器，即使结构体的存储型属性没有默认值。例如下面<br>
```Swift
struct Size {
    var width = 0.0, height = 0.0
}
struct Point {
    var x = 0.0, y = 0.0
}
struct Rect {
    var origin = Point()
    var size = Size()
    init() {}
    init(origin: Point, size: Size) {
        self.origin = origin
        self.size = size
    }
}
let rect = Rect()//(0,0,0,0)
let rect1 = Rect(center: Point(x: 2, y: 4), size: Size())//(2,4,0,0)
```
###类的继承和构造过程
类里面的所有存储型属性——包括所有继承自父类的属性——都必须在构造过程中设置初始值。<br>
Swift 为类类型提供了两种构造器，它们分别是指定构造器和便利构造器。<br>
关于两者的关系可以由下可知：
* 指定构造器必须总是向上代理
* 便利构造器必须总是横向代理
###类的构造器的继承和重写
当你在编写一个和父类中已有的构造器时(指定构造器)，你实际上是在重写父类的这个指定构造器。因此，你必须在定义子类构造器时带上override修饰符。即使你重写的是系统自动提供的默认构造器，也需要带上override修饰符.比如
```Swift
class Vehicle {
    var numberOfWheels = 0
    var description: String {
        return "\(numberOfWheels) wheel(s)"
    }
}
```
Vehicle的默认构造器时`init(){}`<br>
```Swift
class Bicycle : Vehicle {
    override init() {
        super.init()
        numberOfWheels = 2
    }
}
```
这时定义了一个Bicycle继承自Vehicle，所以要重写构造器，加上`override`和`super.init()`输出结果为
```Swift
let vehicle = Vehicle()
print(vehicle.description)//0 wheel(s)
let bike = Bicycle()
print(bike.description)//2 wheel(s)
```
###便利构造器
```Swift
convenience init(){
    super.init()
}
```
***便利构造器最后必须得调用指定构造器，也就是super.init()***<br>
当没有定义便利构造器时候，是这样的
```Swift
class Food {
    var name: String
    init(name: String) {
        self.name = name
    }
let food = Food(name: String）
}
```
只有一种构造器，且必须在`name:`后面写入一个`String`类型的值<br>
当定义了便利构造器后
```Swift
class Food {
    var name: String
    init(name: String) {
        self.name = name
    }
    convenience init() {
        self.init(name: "还没有名字")
    }
}
let food1 = Food()
let food2 = Food(name: "meat")
print(food1.name)//还没有名字
print(food2.name)//meat
```
有了两种构造器，第一种`Food()`因为没有给name传值，所以便利构造器自动给name补充上`还没有名字`，第二种构造器就是`Food(name: "meat")`，自动手动给name赋值。<br>
现在再定义一个RecipeIngredient继承自Food
```Swift
class RecipeIngredient: Food {
    var quantity: Int
    init(name: String, quantity: Int) {
        self.quantity = quantity
        super.init(name: name)
    }
    override convenience init(name: String) {
        self.init(name: name, quantity: 1)
    }
}
let oneMysteryItem = RecipeIngredient()//(name:"还没有名字",quantity:1)
let oneBacon = RecipeIngredient(name: "Bacon")//(name:"Bacon",quantity:1)
let sixEggs = RecipeIngredient(name: "Eggs", quantity: 6)//(name:"Eggs",quantity:6)
```
RecipeIngredient类拥有一个指定构造器`init(name: String, quantity: Int)`，它可以用来填充RecipeIngredient实例的所有属性值。这个构造器一开始先将传入的quantity参数赋值给quantity属性，这个属性也是唯一在RecipeIngredient中新引入的属性。随后，构造器向上代理到父类Food的`init(name: String)`。<br>
RecipeIngredient还定义了一个便利构造器`init(name: String)`，它只通过name来创建RecipeIngredient的实例。这个便利构造器假设任意RecipeIngredient实例的quantity为1。这个便利构造器只是简单地横向代理到类中的指定构造器，并为quantity参数传递1。<br>
注意，RecipeIngredient的便利构造器`init(name: String)`使用了跟Food中指定构造器`init(name: String)`相同的参数。由于这个便利构造器重写了父类的指定构造器init(name: String)，因此必须在前面使用override修饰符。<br>
###可失败构造器
```Swift
struct Animal {
    let species: String
    init?(species: String) {
        if species.isEmpty { return nil }
        self.species = species
    }
}
let anonymousCreature = Animal(species: "")
// anonymousCreature 的类型是 Animal?, 而不是 Animal
if anonymousCreature == nil {
    print("The anonymous creature could not be initialized")
// 打印 "The anonymous creature could not be initialized"
}
```
####枚举类型的可失败构造器
```Swift
enum TemperatureUnit {
    case Kelvin, Celsius, Fahrenheit
    init?(symbol: Character) {
        switch symbol {
        case "K":
            self = .Kelvin
        case "C":
            self = .Celsius
        case "F":
            self = .Fahrenheit
        default:
            return nil
        }
    }
}
let unknownUnit = TemperatureUnit(symbol: "X")
if unknownUnit == nil {
    print("This is not a defined temperature unit, so initialization failed.")
}
// 打印 "This is not a defined temperature unit, so initialization failed."
```
####带原始值的枚举类型的可失败构造器
```Swift
enum TemperatureUnit: Character {
    case Kelvin = "K", Celsius = "C", Fahrenheit = "F"
}
let unknownUnit = TemperatureUnit(rawValue: "X")
if unknownUnit == nil {
    print("This is not a defined temperature unit, so initialization failed.")
}
// 打印 "This is not a defined temperature unit, so initialization failed."
```
带原始值的枚举类型会自带一个可失败构造器init?(rawValue:)，该可失败构造器有一个名为rawValue的参数，其类型和枚举类型的原始值类型一致，如果该参数的值能够和某个枚举成员的原始值匹配，则该构造器会构造相应的枚举成员，否则构造失败。
###必要构造器
在类的构造器前添加required修饰符表明所有该类的子类都必须实现该构造器：
```Swift
class SomeClass {
    required init() {
        // 构造器的实现代码
    }
}
```
在子类重写父类的必要构造器时，必须在子类的构造器前也添加required修饰符，表明该构造器要求也应用于继承链后面的子类。在重写父类中必要的指定构造器时，不需要添加override修饰符：
```Swift
class SomeSubclass: SomeClass {
    required init() {
        // 构造器的实现代码
    }
}
```
###通过闭包或函数设置属性的默认值
例如
```Swift
struct Checkerboard {
    let boardColors: [Bool] = {
        var temporaryBoard = [Bool]()
        var isBlack = false
        for i in 1...10 {
            for j in 1...10 {
                temporaryBoard.append(isBlack)
                isBlack = !isBlack
            }
            isBlack = !isBlack
        }
        return temporaryBoard
    }()
    func squareIsBlackAtRow(row: Int, column: Int) -> Bool {
        return boardColors[(row * 10) + column]
    }
}
```
##析构过程（Deinitialization）
###原理
析构器只适用于类类型，`当一个类的实例被释放之前(变成nil)`析构器会被立即调用。析构器用关键字deinit来标示，类似于构造器要用init来标示。<br>
Swift 会自动释放不再需要的实例以释放资源。在类的定义中，每个类最多只能有一个析构器，而且析构器不带任何参数，如下所示：
```Swift
deinit {
    // 执行析构过程
}
```
析构器是在实例释放发生前被自动调用。你不能主动调用析构器。子类继承了父类的析构器，并且在子类析构器实现的最后，父类的析构器会被自动调用。即使子类没有提供自己的析构器，父类的析构器也同样会被调用。<br>
因为直到实例的析构器被调用后，实例才会被释放，所以析构器可以访问实例的所有属性，并且可以根据那些属性可以修改它的行为（比如查找一个需要被关闭的文件）。
###实践
```Swift
class Bank {
    static var coinsInBank = 10_000
    static func vendCoins(var numberOfCoinsToVend: Int) -> Int {
        numberOfCoinsToVend = min(numberOfCoinsToVend, coinsInBank)
        coinsInBank -= numberOfCoinsToVend
        return numberOfCoinsToVend
    }
    static func receiveCoins(coins: Int) {
        coinsInBank += coins
    }
}
```
```Swift
class Player {
    var coinsInPurse: Int
    init(coins: Int) {
        coinsInPurse = Bank.vendCoins(coins)
    }
    func winCoins(coins: Int) {
        coinsInPurse += Bank.vendCoins(coins)
    }
    deinit {
        Bank.receiveCoins(coinsInPurse)
    }
}
```
```Swift
var playerOne: Player? = Player(coins: 100)
print("A new player has joined the game with \(playerOne!.coinsInPurse) coins")
// 打印 "A new player has joined the game with 100 coins"
print("There are now \(Bank.coinsInBank) coins left in the bank")
// 打印 "There are now 9900 coins left in the bank"

playerOne!.winCoins(2_000)
print("PlayerOne won 2000 coins & now has \(playerOne!.coinsInPurse) coins")
// 输出 "PlayerOne won 2000 coins & now has 2100 coins"
print("The bank now only has \(Bank.coinsInBank) coins left")
// 输出 "The bank now only has 7900 coins left"

playerOne = nil
print("PlayerOne has left the game")
// 打印 "PlayerOne has left the game"
print("The bank now has \(Bank.coinsInBank) coins")
// 打印 "The bank now has 10000 coins"
```