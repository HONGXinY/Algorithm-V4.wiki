# 1.1 基础编程模型
## 概念
* 基础编程模型：描述和实现算法所用到的语言特性，软件库和操作系统总称  
* Java**程序**（类）：或者是一个静态方法，或者定义了一个数据类型  
* Java程序是由一系列声明、赋值、条件、循环、调用和返回语句组成。
* 静态方法：静态方法可以封装并重用代码，使我们可以用独立的模块开发程序  
* 数据抽象：数据抽象封装和重用代码，使我们可以定义非原始数据类型，进而支持面向对象编程  
* Java是一种**强类型**的语言：编译器会检查类型的一致性
* 出现的一段代码  
```ruby
import java.util.Arrays;

public class BinarySearch
{
  public static int rank(int key, int[] a)
  {
    int lo = 0;
    int hi = a.length - 1;
    while (lo <= hi)
    {
        int mid = lo + (hi - lo) / 2;
        if (key < a[mid]) hi = mid - 1;
        else if (key > a[mid]) lo = mid + 1;
        else return mid;
    }
    return -1;
  }

  public static void main(String[] args)
  {
      int[] whitelist = In.readInts(args[0]);

      Arrays.sort(whitelist);
      while (!StdIn.isEmpty())
      {
          int key = StdIn.readInt();
          if (rank(key.whitelist) == -1) StdOut.println(key);
      }
  }
}

```  
## Java语法
### 基本语法
for  `for (int i = 1; i<=N; i++) sum += 1.0 / i;`  
while  `int v = 0; while (v <= N)  v = 2 * v;`   
if  
```
if (x<0) { x = -x; }
else if {...}
else {...}
```
### 数组 
**1. 声明，创建，初始化**  
* 完整模式（如果使用这种方式一定要依次声明 -> 创建 -> 初始化）
```
double[] a; // 声明：指定数组名称和包含的数据类型
a = new double[N]; //创建：指定数组长度
for (int i =0; i < N; i++) a[i] = 0.0; // 初始化：初始值
```  
* 简化写法
```
double[] a = new double[N]; // 默认初始值为 0.0
```
* 声明加初始化
```
int[] a = {1, 1, 2, 3, 5, 8};
```
2. 






### 运算符  
-- 5 / 3 = 1  
-- 5.0 / 3.0 = 1.66666666666667  
-- 5 % 3 = 2 （取余数） 
-- 2.0 - 2.0e-7 = 1.9999998  
-- 在逻辑算法符中，！拥有最高等级，之后是&&，接下来是||  
-- (int)3.7 = 3 截断小数部分而非四舍五入  
-- i /= 2 等价于 i = i / 2 : 左边变量放在等号右边并作为第一个操作数





