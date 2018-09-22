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

## 指针 函数返回数组
因为数组不是基本类型，函数不能直接返回数组，只能返回该数组指针；
```C
int * getArray(int length){
    int *array;
    array = (int *)malloc(length*sizeof(int));
    for (int i=0; i<length; i++) {
        array[i] = i;
    }
    return array;
};

int main(int argc, const char * argv[]) {
    int *a = getArray(20);
}
```
## 内存管理
[CSND深入理解C语言内存管理](https://blog.csdn.net/lovemysea/article/details/79338678)
```C

#include <stdio.h>
#include <stdlib.h>

extern void afunc(void);
int etext, edata, end;

int bss_var; /* 未初始化全局数据存储在BSS区 */
int data_var = 42;/* 初始化全局数据区域存储在数据区 */

#define SHW_ADDR(ID, I) printf("the %8s\t is at addr: %8x\n", ID, &I);

int main(int argc, const char * argv[]) {
    
    char *p, *b, *nb;
    
    printf("Add etext: %8x\t Addr edata %8x\t Addr end %8x\t\n", &etext, &edata, &end);
    
    printf("\ntext Location:\n");
    SHW_ADDR("main", main);/* 查看代码段main函数位置 */
    SHW_ADDR("afunc", afunc);/* 查看代码段afunc函数位置 */
    
    printf("\nBSS Location:\n");
    SHW_ADDR("bss_var", bss_var);/* 查看BSS段变量的位置 */
    printf("\ndata Location:\n");
    SHW_ADDR("data_var", data_var);/* 查看数据段变量的位置 */
    printf("\nStack Location:\n");
    
    afunc();
    
    p = (char *)alloca(32); /* 从栈中分配空间 */
    if (p !=NULL){
        SHW_ADDR("start", p);
        SHW_ADDR("end", p+31);
    }
    
    b = (char *)malloc(32*sizeof(char));/* 从堆中分配空间 */
    nb = (char *)malloc(16*sizeof(char));/* 从堆中分配空间 */
    
    printf("\nHeap Locations:\n");
    printf("the Heap start: %p\n", b); /* 堆的起始位置 */
    printf("the Heap end: %p\n", (nb+16*sizeof(char))); /* 堆的结束位置 */
    printf("\nb and nb in Stack\n");
    
    SHW_ADDR("b", b);             /* 显示栈中数据b的位置 */
    SHW_ADDR("nb", nb);           /* 显示栈中数据nb的位置 */
    
    free(b);                      /* 释放申请的空间 */
    free(nb);                     /* 释放申请的空间 */
    
    return 0;
}
void afunc(void) {
    static int long level = 0;    /* 静态数据存储在数据段中 */
    int stack_var;                /* 局部变量存储在栈区 */
    
    if(++level == 5)
        return;
    
    printf("stack_var%d is at: %p\n", level, &stack_var);
    SHW_ADDR("stack_var in stack section", stack_var);
    SHW_ADDR("level in data section", level);
    
    afunc();
}

//Add etext:     103c     Addr edata     1040     Addr end     1044
//
//text Location:
//the     main     is at addr:      b20
//the    afunc     is at addr:      d90
//
//BSS Location:
//the  bss_var     is at addr:     1048
//
//data Location:
//the data_var     is at addr:     1038
//
//Stack Location:
//stack_var1 is at: 0x7ffeefbff4ac
//the stack_var in stack section     is at addr: efbff4ac
//the level in data section     is at addr:     1050
//stack_var2 is at: 0x7ffeefbff48c
//the stack_var in stack section     is at addr: efbff48c
//the level in data section     is at addr:     1050
//stack_var3 is at: 0x7ffeefbff46c
//the stack_var in stack section     is at addr: efbff46c
//the level in data section     is at addr:     1050
//stack_var4 is at: 0x7ffeefbff44c
//the stack_var in stack section     is at addr: efbff44c
//the level in data section     is at addr:     1050
//the    start     is at addr: efbff518
//the      end     is at addr: efbff610
//
//Heap Locations:
//the Heap start: 0x1020001a0
//the Heap end: 0x1020001d0
//
//b and nb in Stack
//the        b     is at addr: efbff510
//the       nb     is at addr: efbff508
//Program ended with exit code: 0

```
⚠️ 按照图示，bss_var 应该大于level的位置，在Linux上正确，但在MacOS上不正确
![结果图示](https://images2015.cnblogs.com/blog/806053/201707/806053-20170723012539965-796179889.png)
<br>
⚠️ 这个在运行时应该会报错EDOM，但是在Mac OS环境下没有！
```C
#include <stdio.h>
#include <errno.h>
#include <math.h>

int main()
{
    double val;
    
    errno = 0;
    val = sqrt(-10);
    if(errno == EDOM)
    {
        printf("Invalid value \n");
    }
    else
    {
        printf("Valid value\n");
    }
    
    return 0;
}

```