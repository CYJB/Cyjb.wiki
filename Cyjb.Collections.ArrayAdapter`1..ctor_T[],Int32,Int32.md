# ArrayAdapter&lt;T&gt; 构造函数 (T[], int, int) #

使用给定的数组初始化 [ArrayAdapter&lt;T&gt;](https://github.com/CYJB/Cyjb/wiki/Cyjb.Collections.ArrayAdapter`1) 类的新实例。它分割指定数组中指定的元素范围。

**命名空间：** [Cyjb.Collections](https://github.com/CYJB/Cyjb/wiki/Cyjb.Collections)  
**程序集：**Cyjb（在 Cyjb.dll 中）

## 语法 ##

	public ArrayAdapter<T> (
		T[] array,
		int offset,
		int count
	)


**参数**

*array*  
&nbsp;&nbsp;类型：[T](https://github.com/CYJB/Cyjb/wiki/Cyjb.Collections.ArrayAdapter`1)[]  
&nbsp;&nbsp;初始化使用的数组。

*offset*  
&nbsp;&nbsp;类型：[System.Int32](http://msdn2.microsoft.com/zh-CN/library/td2s409d)  
&nbsp;&nbsp;相应范围中第一个元素的从零开始的索引。

*count*  
&nbsp;&nbsp;类型：[System.Int32](http://msdn2.microsoft.com/zh-CN/library/td2s409d)  
&nbsp;&nbsp;范围中的元素数。

## 异常 ##

 - [ArgumentNullException](http://msdn2.microsoft.com/zh-CN/library/27426hcy)
 : 
*array* 为 ``null``。
 - [ArgumentOutOfRangeException](http://msdn2.microsoft.com/zh-CN/library/8xt94y6e)
 : 
*offset* 或 *count* 小于 ``0``。
 - [ArgumentException](http://msdn2.microsoft.com/zh-CN/library/3w1b3114)
 : 
*offset* 和 *count* 不指定 *array* 中的有效范围。

## 请参见 ##

**参考**

 - [ArrayAdapter&lt;T&gt; 重载](https://github.com/CYJB/Cyjb/wiki/Cyjb.Collections.ArrayAdapter`1..ctor)
 - [ArrayAdapter&lt;T&gt; 类](https://github.com/CYJB/Cyjb/wiki/Cyjb.Collections.ArrayAdapter`1)
 - [Cyjb.Collections 命名空间](https://github.com/CYJB/Cyjb/wiki/Cyjb.Collections)

***
[Cyjb 类库](https://github.com/CYJB/Cyjb)文档，欢迎访问我的[博客](http://www.cnblogs.com/cyjb/)。
