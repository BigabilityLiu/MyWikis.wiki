## 数据类型
| 类型          |  (unsigned/signed) char | (unsigned)int | (unsigned) short | (unsigned) long | float | double | long double |
|---------------|----------------------|---------------|------------------|-----------------|-------|--------|-------------|
| 存储大小/byte |  1                    | 2或4 | 2                | 4               | 4     | 8      | 10          |
## 储存类
### auto 
auto存储类是所有局部变量默认的存储类。
### static 
static存储类指示编译器在程序的生命周期内保持局部变量的存在，而不需要在每次它进入和离开作用域时进行创建和销毁。因此，使用 static 修饰局部变量可以在函数调用之间保持局部变量的值。当 static 用在类数据成员上时，会导致仅有一个该成员的副本被类的所有对象共享。
```c
#include <stdio.h>
/* 函数声明 */
void func(void);
static int count = 5; /* 全局变量 */
int main(){
   while(count--){
      func();
   }
   return 0;
}
/* 函数定义 */
void func( void ){
   static int i = 5; /* 局部静态变量 */
   i++;
   printf("i is %d and count is %d\n", i, count);
}
//i is 6 and count is 4
//i is 7 and count is 3
//i is 8 and count is 2
//i is 9 and count is 1
//i is 10 and count is 0
```
### extern
extern 存储类用于提供一个全局变量，它对所有的程序文件都是可见的引用.extern 是用来在另一个文件中声明一个全局变量或函数。extern 修饰符通常用于当有两个或多个文件共享相同的全局变量或函数的时候

## 字符串
字符串实际上是使用 null 字符 '' 终止的一维字符数组。因此，一个以 null 结尾的字符串，包含了组成字符串的字符。
```C
    char greeting[] = "Hello";
    printf("%d", sizeof(greeting)/sizeof(char)); // 6
```
因为字符串是一个数组，不是基本类型，所以不可以通过`=`复制，只能通过strcpy，例如：`strcpy(greeting, "C Programming");`
