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
# Functions
## 几种传递方式
```C
#include <iostream>
#include <string>
using namespace std;

// 值传递，值copy传递，值不会被修改
string concatenateByValue (string a, string b)
{
    return a + " " + b;
}
// 指针传递，值不会被copy，值会被修改，会提升效率
string concatenateByReference (string& a, string& b)
{
    a = a + "_modified";
    b = b + "_modified";
    return a + " " + b;
}
// 指针传递，值不会被copy，值不会被修改，一般数据类型效率改进不大，数据大量被拷贝时候使用会提升效率
string concatenateByConstReference (const string& a, const string& b)
{
    // 不可修改
//    a = a + "_modified";
//    b = b + "_modified";
    return a + " " + b;
}
int main(int argc, const char * argv[]) {
    string firstName = "xudong", lastName = "liu";
    
    cout << concatenateByValue(firstName, lastName) << endl;
    cout << concatenateByReference(firstName, lastName) << endl;
    cout << concatenateByConstReference(firstName, lastName) << endl;
    return 0;
}

// print
//xudong liu
//xudong_modified liu_modified
//xudong_modified liu_modified
```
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

# Character Sequences & string
```C
char myntcs[] = "some text";
string mystring = myntcs;  // convert c-string to string
cout << mystring;          // printed as a library string
cout << mystring.c_str();  // printed as a c-string 

```
# Pointers
## Pointers to functions
```C
#include <iostream>
using namespace std;

int addition (int a, int b)
{ return (a+b); }

int subtraction (int a, int b)
{ return (a-b); }

int operation (int x, int y, int (*functocall)(int,int))
{
  int g;
  g = (*functocall)(x,y);
  return (g);
}

int main ()
{
  int m,n;
  int (*minus)(int,int) = subtraction;

  m = operation (7, 5, addition);
  n = operation (20, m, minus);
  cout <<n;
  return 0;
}
```
# Dynamic memory
new和delete的基本使用
```C
#include <iostream>
#include <cstdlib>

using namespace std;

int main(int argc, const char * argv[]) {
    
    int i=5, n;
    int *p;
    // nothrow 表示内存不足时不抛出异常
    p = new (nothrow) int[i];
    
    if (p == nullptr) {
        cout << " Error: No Meremory could be allocated.";
    }else{
        for (n = 0; n < i; n++) {
            p[n] = n;
        }
        for (n = 0; n < i; n++) {
            cout << p[n] << " " ;
        }
        cout << endl;
        // 删除内存
        delete [] p;
    }
    return 0;
}
```
⚠️C语言<stdlib.h>中的malloc, calloc, realloc and free方法, 在C++中被概述在 <cstdlib>中，不应该于new delete混用