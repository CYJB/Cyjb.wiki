# ArrayExt.Fill&lt;T&gt; 方法 (T[][][], Func&lt;int, int, int, T&gt;) #

将数组使用指定函数的返回的值填充。

**命名空间：** [Cyjb](https://github.com/CYJB/Cyjb/wiki/Cyjb)  
**程序集：**Cyjb（在 Cyjb.dll 中）

## 语法 ##

	public static T[][][] Fill<T> (
		this T[][][] array,
		Func<int, int, int, T> value
	)


**类型参数**

T : 数组中元素的类型。

**参数**

*array*  
&nbsp;&nbsp;类型：[T](https://github.com/CYJB/Cyjb/wiki/Cyjb.ArrayExt.Fill_T[][][],Func{Int32,Int32,Int32,T})[][][]  
&nbsp;&nbsp;要填充的数组。

*value*  
&nbsp;&nbsp;类型：[System.Func](http://msdn2.microsoft.com/zh-CN/library/bb549430)<[Int32](http://msdn2.microsoft.com/zh-CN/library/td2s409d), [Int32](http://msdn2.microsoft.com/zh-CN/library/td2s409d), [Int32](http://msdn2.microsoft.com/zh-CN/library/td2s409d), [T](https://github.com/CYJB/Cyjb/wiki/Cyjb.ArrayExt.Fill_T[][][],Func{Int32,Int32,Int32,T})>  
&nbsp;&nbsp;返回要填充数组指定索引的值的函数，其参数是当前填充到的索引。

**返回值**  

&nbsp;&nbsp;类型：[T](https://github.com/CYJB/Cyjb/wiki/Cyjb.ArrayExt.Fill_T[][][],Func{Int32,Int32,Int32,T})[][][]  
&nbsp;&nbsp;填充完毕的数组。

## 异常 ##

 - [ArgumentNullException](http://msdn2.microsoft.com/zh-CN/library/27426hcy)
 : 
*array* 为 ``null``。
 - [ArgumentNullException](http://msdn2.microsoft.com/zh-CN/library/27426hcy)
 : 
*value* 为 ``null``。

## 请参见 ##

**参考**

 - [Fill 重载](https://github.com/CYJB/Cyjb/wiki/Cyjb.ArrayExt.Fill)
 - [ArrayExt 类](https://github.com/CYJB/Cyjb/wiki/Cyjb.ArrayExt)
 - [Cyjb 命名空间](https://github.com/CYJB/Cyjb/wiki/Cyjb)

***
[Cyjb 类库](https://github.com/CYJB/Cyjb)文档，欢迎访问我的[博客](http://www.cnblogs.com/cyjb/)。
