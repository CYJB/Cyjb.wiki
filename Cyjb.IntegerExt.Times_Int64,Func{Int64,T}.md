# IntegerExt.Times&lt;T&gt; 方法 (long, Func&lt;long, T&gt;) #

返回将指定函数的返回值重复多次的序列。

**命名空间：** [Cyjb](https://github.com/CYJB/Cyjb/wiki/Cyjb)  
**程序集：**Cyjb（在 Cyjb.dll 中）

## 语法 ##

	public static IEnumerable<T> Times<T> (
		this long source,
		Func<long, T> value
	)


**类型参数**

T : 要重复的值的类型。

**参数**

*source*  
&nbsp;&nbsp;类型：[System.Int64](http://msdn2.microsoft.com/zh-CN/library/6yy583ek)  
&nbsp;&nbsp;要重复的次数。只有大于``0``时才有效。

*value*  
&nbsp;&nbsp;类型：[System.Func](http://msdn2.microsoft.com/zh-CN/library/bb549151)<[Int64](http://msdn2.microsoft.com/zh-CN/library/6yy583ek), [T](https://github.com/CYJB/Cyjb/wiki/Cyjb.IntegerExt.Times_Int64,Func{Int64,T})>  
&nbsp;&nbsp;返回要重复的值的函数，参数为当前执行的次数。

**返回值**  

&nbsp;&nbsp;类型：[System.Collections.Generic.IEnumerable](http://msdn2.microsoft.com/zh-CN/library/9eekhta0)<[T](https://github.com/CYJB/Cyjb/wiki/Cyjb.IntegerExt.Times_Int64,Func{Int64,T})>  
&nbsp;&nbsp;将指定函数的返回值重复多次的序列。

## 请参见 ##

**参考**

 - [Times 重载](https://github.com/CYJB/Cyjb/wiki/Cyjb.IntegerExt.Times)
 - [IntegerExt 类](https://github.com/CYJB/Cyjb/wiki/Cyjb.IntegerExt)
 - [Cyjb 命名空间](https://github.com/CYJB/Cyjb/wiki/Cyjb)

***
[Cyjb 类库](https://github.com/CYJB/Cyjb)文档，欢迎访问我的[博客](http://www.cnblogs.com/cyjb/)。
