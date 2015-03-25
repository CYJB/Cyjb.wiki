# ArrayExt.Slice&lt;T&gt; 方法 (T[], int, int) #

从当前数组的指定索引开始截取到指定索引结束的一部分。如果 *startIndex* 或 *endIndex*小于 ``0``，那么表示从数组末尾向前计算的位置。

**命名空间：** [Cyjb](https://github.com/CYJB/Cyjb/wiki/Cyjb)  
**程序集：**Cyjb（在 Cyjb.dll 中）

## 语法 ##

	public static T[] Slice<T> (
		this T[] array,
		int startIndex,
		int endIndex
	)


**类型参数**

T : 数组中元素的类型。

**参数**

*array*  
&nbsp;&nbsp;类型：[T](https://github.com/CYJB/Cyjb/wiki/Cyjb.ArrayExt.Slice_T[],Int32,Int32)[]  
&nbsp;&nbsp;要截取的数组。

*startIndex*  
&nbsp;&nbsp;类型：[System.Int32](http://msdn2.microsoft.com/zh-CN/library/td2s409d)  
&nbsp;&nbsp;要截取的起始索引。

*endIndex*  
&nbsp;&nbsp;类型：[System.Int32](http://msdn2.microsoft.com/zh-CN/library/td2s409d)  
&nbsp;&nbsp;要截取的结束索引，但不包括该位置的元素。

**返回值**  

&nbsp;&nbsp;类型：[T](https://github.com/CYJB/Cyjb/wiki/Cyjb.ArrayExt.Slice_T[],Int32,Int32)[]  
&nbsp;&nbsp;截取得到的数组。如果 *startIndex* 等于数组的长度或大于等于 *endIndex* ，则为空数组。

## 异常 ##

 - [ArgumentNullException](http://msdn2.microsoft.com/zh-CN/library/27426hcy)
 : 
*array* 为 ``null``。
 - [ArgumentOutOfRangeException](http://msdn2.microsoft.com/zh-CN/library/8xt94y6e)
 : 
*startIndex* 或 *endIndex*指示的位置不在此数组中。

## 请参见 ##

**参考**

 - [Slice 重载](https://github.com/CYJB/Cyjb/wiki/Cyjb.ArrayExt.Slice)
 - [ArrayExt 类](https://github.com/CYJB/Cyjb/wiki/Cyjb.ArrayExt)
 - [Cyjb 命名空间](https://github.com/CYJB/Cyjb/wiki/Cyjb)

***
[Cyjb 类库](https://github.com/CYJB/Cyjb)文档，欢迎访问我的[博客](http://www.cnblogs.com/cyjb/)。
