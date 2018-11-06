# Variables and types
C++大小写敏感
## 类型大小
| 类型          |  (unsigned/signed) char | (unsigned)int | (unsigned) short | (unsigned) long | float | double | long double |
|---------------|----------------------|---------------|------------------|-----------------|-------|--------|-------------|
| 存储大小/byte |  >=1                  | >=2(或4) | >=2              | >=4             | 4     | 8      | 10          |
# Operators
## 操作符
`a = (b=3, b+2);`表示先把3赋值给b，然后把b+2赋值给a，所以a=5
# Basic_IO
cin getline stringstream 基本操作
```C
#include <iostream>
#include <string>
#include <sstream>
using namespace std;
int main(int argc, const char * argv[]) {
    int age;
    string name;
    string lastName;
    string total;
    int deposit;
    
    cout << "please enter your name:" << endl;
    getline(cin, name);
    cout << "please enter your age:" << endl;
    cin >> age;
    cout << "Hello, " << name << "!" << endl;
    cout << "you have already " << age << " years old!"<< endl;
    cout << "so how much money do you have:" << endl;
    cin >> total;
    stringstream(total) >> deposit;
    cout << "your deposit is :" << deposit << endl;
    return 0;
}
```
# Flow Control
goto
```
#include <iostream>
#include <string>
#include <sstream>
using namespace std;
int main(int argc, const char * argv[]) {
    int n =10;
mylabel:
    cout << n << ", ";
    
    n --;
    if (n > 0) {
        goto mylabel;
    }
    cout << "liftoff!\n";
    return 0;
}
```
switch 的case后要加break，不然往下继续case
# Array
## built-in array
In C++, it is not possible to pass the entire block of memory represented by an array to a function directly as an argument. But what can be passed instead is its address. In practice, this has almost the same effect, and it is a much faster and more efficient operation.
#### 数组在声明时需要表明数组长度
#### ⚠️数组下标超过数组的长度时，不报错
```C++
int foo [5] = {1, 2, 3, 4, 5};
for (int i = 0; i < 6; i++) {
    cout << foo[i] << " ";
}
//1 2 3 4 5 32766 
```
## container library array 更多特性
```C++
#include <array>
  array<int,3> myarray {10,20,30};

  for (int i=0; i<myarray.size(); ++i)
    ++myarray[i];

  for (int elem : myarray)
    cout << elem << '\n';
```
### [区别介绍stackoverflow](https://stackoverflow.com/questions/33319739/why-arent-built-in-arrays-safe)
