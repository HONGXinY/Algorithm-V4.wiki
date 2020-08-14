# 1.1
1. 编译中可能出现ClassNotFoundException，可能是刚创建了文件还没添加路径到run里面  
VSCode还不知道新路径，但点击main函数左上的run可以自己添加路径  
  
2. `public static void main(String[] args)` 当运行java文件时的语句为 java Answer01_15 1 3 4 5，args自动有值1 3 4 5，type为String[]  
使用案例  
```ruby
public static void isEqual(...){...}
public static void main(String[] args)
    {
        int integer1 = Integer.parseInt(args[0]);
		int integer2 = Integer.parseInt(args[1]);
		int integer3 = Integer.parseInt(args[2]);

		isEqual(integer1, integer2, integer3);
    }
```  
`java Answer01_15 1 3 4 5   // 运行输出not equal`

3. 不能三连等，即a == b == c，要改成a == b && b == c  
  
4. 用完Scanner 要记得s.close();
  
5. 想要打出"Average is %.5f\n", avg 这种效果（文字加变量），只能用printf  
整数 %d  
  
6. String想要什么也不加的初始化不是null 而是`String s = "";`  
  
7. 1.1.10 下面这段代码有什么问题？  
`int[] a; for (int i = 0; i < 10; i++) a[i] = i * i; `  
  
8.  