# ArrayExt.Fill&lt;T&gt; 方法 (T[], Func&lt;int, T&gt;, int, int) #

将数组从指定的索引位置开始使用指定的函数的返回值填充指定的长度。

**命名空间：** [Cyjb](https://github.com/CYJB/Cyjb/wiki/Cyjb)  
**程序集：**Cyjb（在 Cyjb.dll 中）

## 语法 ##

	public static T[] Fill<T> (
		this T[] array,
		Func<int, T> value,
		int startIndex,
		int length
	)


**类型参数**

T : 数组中元素的类型。

**参数**

*array*  
&nbsp;&nbsp;类型：[T](https://github.com/CYJB/Cyjb/wiki/Cyjb.ArrayExt.Fill_T[],Func{Int32,T},Int32,Int32)[]  
&nbsp;&nbsp;要填充的数组。

*value*  
&nbsp;&nbsp;类型：[System.Func](http://msdn2.microsoft.com/zh-CN/library/bb549151)<[Int32](http://msdn2.microsoft.com/zh-CN/library/td2s409d), [T](https://github.com/CYJB/Cyjb/wiki/Cyjb.ArrayExt.Fill_T[],Func{Int32,T},Int32,Int32)>  
&nbsp;&nbsp;返回要填充数组指定索引的值的函数，其参数是当前填充到的索引。

*startIndex*  
&nbsp;&nbsp;类型：[System.Int32](http://msdn2.microsoft.com/zh-CN/library/td2s409d)  
&nbsp;&nbsp;要开始填充的起始索引。

*length*  
&nbsp;&nbsp;类型：[System.Int32](http://msdn2.microsoft.com/zh-CN/library/td2s409d)  
&nbsp;&nbsp;要填充的数组元素个数。

**返回值**  

&nbsp;&nbsp;类型：[T](https://github.com/CYJB/Cyjb/wiki/Cyjb.ArrayExt.Fill_T[],Func{Int32,T},Int32,Int32)[]  
&nbsp;&nbsp;填充完毕的数组。

## 异常 ##

 - [ArgumentNullException](http://msdn2.microsoft.com/zh-CN/library/27426hcy)
 : 
*array* 为 ``null``。
 - [ArgumentNullException](http://msdn2.microsoft.com/zh-CN/library/27426hcy)
 : 
*value* 为 ``null``。
 - [ArgumentOutOfRangeException](http://msdn2.microsoft.com/zh-CN/library/8xt94y6e)
 : 
*startIndex*加 *length* 之和大于数组的长度。
 - [ArgumentOutOfRangeException](http://msdn2.microsoft.com/zh-CN/library/8xt94y6e)
 : 
*startIndex*或 *length* 小于零。

## 请参见 ##

**参考**

 - [Fill 重载](https://github.com/CYJB/Cyjb/wiki/Cyjb.ArrayExt.Fill)
 - [ArrayExt 类](https://github.com/CYJB/Cyjb/wiki/Cyjb.ArrayExt)
 - [Cyjb 命名空间](https://github.com/CYJB/Cyjb/wiki/Cyjb)

***
[Cyjb 类库](https://github.com/CYJB/Cyjb)文档，欢迎访问我的[博客](http://www.cnblogs.com/cyjb/)。
