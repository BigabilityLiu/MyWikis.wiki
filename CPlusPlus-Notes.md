# Variables and types
C++大小写敏感
| 类型          |  (unsigned/signed) char | (unsigned)int | (unsigned) short | (unsigned) long | float | double | long double |
|---------------|----------------------|---------------|------------------|-----------------|-------|--------|-------------|
| 存储大小/byte |  >=1                    | >=2(或4) | >=2                | >=4               | 4     | 8      | 10          |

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
