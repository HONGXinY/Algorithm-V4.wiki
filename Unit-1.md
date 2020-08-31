# 1.1 基础编程模型
## 概念
* 基础编程模型：描述和实现算法所用到的语言特性，软件库和操作系统总称  
* Java**程序**（类）：或者是一个静态方法，或者定义了一个数据类型  
* Java程序是由一系列声明、赋值、条件、循环、调用和返回语句组成。
* 静态方法：静态方法可以封装并重用代码，使我们可以用独立的模块开发程序  
  * 每个静态方法都是由签名和函数体组成的
  * 签名：关键字public static 以及函数的返回值，如，`public static double sqrt (double c)`  
  * 函数体：在花括号中的代码  
* 静态方法库：是帝国一再一个Java类中的一组静态方法。类的声明是public class加上类名以及花括号包含的静态方法。  
Java开发的基本模式就是编写一个静态方法库（包含一个main），来完成一个任务。  
如以下二分法代码中BinarySearch就是一个由两个静态方法rank和main组成的Java程序。  
静态方法库实现了模块化编程。
* 递归调用总是尝试解决一个规模更小的子问题。  
* 外用库  
  * 系统标准库java.lang.*：  
包含Math库，实现了常用的数学函数，Integer和Double库，调用时加上Math `Math.max(3,4)`
String和StringBuilder库
  * 导入的系统库：例如java.util.Arrays，要在程序的开头使用import语句才能导入(import java.util.Arrays)
  * 本书的其他库，可以从网站上下载（但我没用）
  * 要调用一个库的方法（存放在相同或者指定目录中，或是一个系统标准库，或是在类顶以前用import语句导入的库），我们 需要在方法前制定库的名称。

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
**2. 起别名**  
数组名表示的是整个数组————如果我们将一个数组变量**直接**赋予另一个变量，那么两个变量将会指向同一个数组。即 `int[] a; (...a赋值;) int[] b = a; b[3] = 123;    // a[3] 也会变成123`  
正确做法是，声明创建并初始化一个数组后用for循环挨个复制  

**3. 一些操作**
* 颠倒数组元素的顺序
```ruby
double[] a = {1, 2, 3, 4, 5, 6, 7};
N = a.length;
for (int i = 0; i < N/2; i++)
        {
            double x = a[i];
            a[i] = a[N-i-1];    //主要要注意**N-i-1**
            a[N-i-1] = x;
        }
```

* 矩阵相乘（方阵）
```ruby
N=5
double[][] aa = new double[N][N];    //假设己经赋值
        double[][] bb = new double[N][N];    //假设己经赋值
        double[][] cc = new double[N][N];
        for (int i = 0; i < N; i++)
            for (int j = 0; j <N; j++)
                for (int k = 0; k < N; k++)
                    cc[i][j] += aa[i][k] * bb[k][j];
```

### 字符串
* String并不是原始数据类型
* + ： 拼接，并且 + 左右只要由一个参数是字符串，那Java会把其他的都转换为字符串

### 输入输出
* 输出：
  * System.out.print(s): 打印s  
  * System.out.println(s): 打印s并接一个换行符  
  * System.out.printf(s): 格式化输出s  
printf("%3.2f\n", x)  ->  3表示转换之后值的宽度，即输出字符串的长度。打出float型x，保留两位数，并换行（printf需要明确地用\n换行）  
想要右边空格 -> -3，如果字符串比设定的宽度要长则宽度会被忽略  

* 输入
  * Scanner sc = new Scanner(System.in); int num = sc.nextInt();
* 重定向
  * `% java RandomSeq 100 100.0 200.0 > data.txt`输出到文件data.txt  
  * `% java Average < data.txt` 从文件data.txt中读取一系列数值并计算他们的平均值
  * 将一个程序的输出重定向为另一个程序的输入叫做管道 `% java RandomSeq 100 100.0 200.0 | java Average`  
它突破了我们能够处理的输入输出流的长度限制，操作系统可能会先运行RandomSeq并产生那个一些输出，然后再运行Average来消耗这些输出，或者它也可以先运行Average直到她需要一些输入再运行RandomSeq来产生一些输出，我们不需要知道这里面的细节。 

## 运算符
### 符号  
-- 5 / 3 = 1  
-- 5.0 / 3.0 = 1.66666666666667  
-- 5 % 3 = 2 （取余数） 
-- 2.0 - 2.0e-7 = 1.9999998  
-- 在逻辑算法符中，！拥有最高等级，之后是&&，接下来是||  
-- (int)3.7 = 3 截断小数部分而非四舍五入  
-- i /= 2 等价于 i = i / 2 : 左边变量放在等号右边并作为第一个操作数

### 函数
abs(int x) 绝对值  
isPrime(int x) 素数  
```ruby
    public static boolean isPrime(int x)
    {
        if (x < 2) return false;
        for (int i = 2; i*i < x; i++)
            if(x % i == 0) return false;
        return true;
    }
```
sqrt(double N) 平方根  
hypotenuse(double a, double b) 三角形的斜边  
H(int N) 调和级数  

## 二分查找
```ruby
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
```
  
  
  # 1.2数据抽象
1.2.1 使用抽象数据类型  
1.2.2 抽象数据类型举例  
1.2.3 抽象数据类型的实现  
1.2.4 更多抽象数据类型的实现  
1.2.5 数据类型的设计  



