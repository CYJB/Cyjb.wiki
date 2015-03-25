# ArrayExt.Subarray&lt;T&gt; 方法 (T[], int, int) #

从当前数组的指定索引开始截取指定长度的一部分。如果 *startIndex* 小于 ``0``，那么表示从字符串结束位置向前计算的位置。

**命名空间：** [Cyjb](https://github.com/CYJB/Cyjb/wiki/Cyjb)  
**程序集：**Cyjb（在 Cyjb.dll 中）

## 语法 ##

	public static T[] Subarray<T> (
		this T[] array,
		int startIndex,
		int length
	)


**类型参数**

T : 数组中元素的类型。

**参数**

*array*  
&nbsp;&nbsp;类型：[T](https://github.com/CYJB/Cyjb/wiki/Cyjb.ArrayExt.Subarray_T[],Int32,Int32)[]  
&nbsp;&nbsp;要截取的数组。

*startIndex*  
&nbsp;&nbsp;类型：[System.Int32](http://msdn2.microsoft.com/zh-CN/library/td2s409d)  
&nbsp;&nbsp;要截取的起始索引。

*length*  
&nbsp;&nbsp;类型：[System.Int32](http://msdn2.microsoft.com/zh-CN/library/td2s409d)  
&nbsp;&nbsp;要截取的数组元素个数。

**返回值**  

&nbsp;&nbsp;类型：[T](https://github.com/CYJB/Cyjb/wiki/Cyjb.ArrayExt.Subarray_T[],Int32,Int32)[]  
&nbsp;&nbsp;截取得到的数组。

## 异常 ##

 - [ArgumentNullException](http://msdn2.microsoft.com/zh-CN/library/27426hcy)
 : 
*array* 为 ``null``。
 - [ArgumentOutOfRangeException](http://msdn2.microsoft.com/zh-CN/library/8xt94y6e)
 : 
*startIndex* 小于负的此数组的长度。
 - [ArgumentOutOfRangeException](http://msdn2.microsoft.com/zh-CN/library/8xt94y6e)
 : 
*length* 小于 ``0``。
 - [ArgumentOutOfRangeException](http://msdn2.microsoft.com/zh-CN/library/8xt94y6e)
 : 
*startIndex* 加 *length*之和指示的位置不在此数组中。

## 请参见 ##

**参考**

 - [Subarray 重载](https://github.com/CYJB/Cyjb/wiki/Cyjb.ArrayExt.Subarray)
 - [ArrayExt 类](https://github.com/CYJB/Cyjb/wiki/Cyjb.ArrayExt)
 - [Cyjb 命名空间](https://github.com/CYJB/Cyjb/wiki/Cyjb)

***
[Cyjb 类库](https://github.com/CYJB/Cyjb)文档，欢迎访问我的[博客](http://www.cnblogs.com/cyjb/)。
