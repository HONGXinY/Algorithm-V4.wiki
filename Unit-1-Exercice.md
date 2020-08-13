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


  