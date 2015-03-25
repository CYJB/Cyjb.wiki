# IntegerExt.Times&lt;T&gt; 方法 (int, Func&lt;int, T&gt;) #

返回将指定函数的返回值重复多次的序列。

**命名空间：** [Cyjb](https://github.com/CYJB/Cyjb/wiki/Cyjb)  
**程序集：**Cyjb（在 Cyjb.dll 中）

## 语法 ##

	public static IEnumerable<T> Times<T> (
		this int source,
		Func<int, T> value
	)


**类型参数**

T : 要重复的值的类型。

**参数**

*source*  
&nbsp;&nbsp;类型：[System.Int32](http://msdn2.microsoft.com/zh-CN/library/td2s409d)  
&nbsp;&nbsp;要重复的次数。只有大于 ``0`` 时才有效。

*value*  
&nbsp;&nbsp;类型：[System.Func](http://msdn2.microsoft.com/zh-CN/library/bb549151)<[Int32](http://msdn2.microsoft.com/zh-CN/library/td2s409d), [T](https://github.com/CYJB/Cyjb/wiki/Cyjb.IntegerExt.Times_Int32,Func{Int32,T})>  
&nbsp;&nbsp;返回要重复的值的函数，参数为已执行的次数。

**返回值**  

&nbsp;&nbsp;类型：[System.Collections.Generic.IEnumerable](http://msdn2.microsoft.com/zh-CN/library/9eekhta0)<[T](https://github.com/CYJB/Cyjb/wiki/Cyjb.IntegerExt.Times_Int32,Func{Int32,T})>  
&nbsp;&nbsp;将指定函数的返回值重复多次的序列。

## 异常 ##

 - [ArgumentNullException](http://msdn2.microsoft.com/zh-CN/library/27426hcy)
 : 
*value* 为 ``null``。

## 请参见 ##

**参考**

 - [Times 重载](https://github.com/CYJB/Cyjb/wiki/Cyjb.IntegerExt.Times)
 - [IntegerExt 类](https://github.com/CYJB/Cyjb/wiki/Cyjb.IntegerExt)
 - [Cyjb 命名空间](https://github.com/CYJB/Cyjb/wiki/Cyjb)

***
[Cyjb 类库](https://github.com/CYJB/Cyjb)文档，欢迎访问我的[博客](http://www.cnblogs.com/cyjb/)。
