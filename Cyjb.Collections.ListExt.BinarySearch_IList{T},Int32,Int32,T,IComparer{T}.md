# ListExt.BinarySearch&lt;T&gt; 方法 (IList&lt;T&gt;, int, int, T, IComparer&lt;T&gt;) #

使用指定的 [IComparer&lt;T&gt;](http://msdn2.microsoft.com/zh-CN/library/8ehhxeaf) 泛型接口，在排序 [IList&lt;T&gt;](http://msdn2.microsoft.com/zh-CN/library/5y536ey6) 的某个元素范围中搜索值。

**命名空间：** [Cyjb.Collections](https://github.com/CYJB/Cyjb/wiki/Cyjb.Collections)  
**程序集：**Cyjb（在 Cyjb.dll 中）

## 语法 ##

	public static int BinarySearch<T> (
		this IList<T> list,
		int index,
		int length,
		T value,
		IComparer<T> comparer
	)


**类型参数**

T : 列表元素的类型。

**参数**

*list*  
&nbsp;&nbsp;类型：[System.Collections.Generic.IList](http://msdn2.microsoft.com/zh-CN/library/5y536ey6)<[T](https://github.com/CYJB/Cyjb/wiki/Cyjb.Collections.ListExt.BinarySearch_IList{T},Int32,Int32,T,IComparer{T})>  
&nbsp;&nbsp;要搜索的从零开始的排序 [IList&lt;T&gt;](http://msdn2.microsoft.com/zh-CN/library/5y536ey6)。

*index*  
&nbsp;&nbsp;类型：[System.Int32](http://msdn2.microsoft.com/zh-CN/library/td2s409d)  
&nbsp;&nbsp;要搜索的范围的起始索引。

*length*  
&nbsp;&nbsp;类型：[System.Int32](http://msdn2.microsoft.com/zh-CN/library/td2s409d)  
&nbsp;&nbsp;要搜索的范围的长度。

*value*  
&nbsp;&nbsp;类型：[T](https://github.com/CYJB/Cyjb/wiki/Cyjb.Collections.ListExt.BinarySearch_IList{T},Int32,Int32,T,IComparer{T})  
&nbsp;&nbsp;要搜索的对象。

*comparer*  
&nbsp;&nbsp;类型：[System.Collections.Generic.IComparer](http://msdn2.microsoft.com/zh-CN/library/8ehhxeaf)<[T](https://github.com/CYJB/Cyjb/wiki/Cyjb.Collections.ListExt.BinarySearch_IList{T},Int32,Int32,T,IComparer{T})>  
&nbsp;&nbsp;比较元素时要使用的 [IComparer&lt;T&gt;](http://msdn2.microsoft.com/zh-CN/library/8ehhxeaf) 实现。

**返回值**  

&nbsp;&nbsp;类型：[System.Int32](http://msdn2.microsoft.com/zh-CN/library/td2s409d)  
&nbsp;&nbsp;如果找到 *value*，则为指定 *list* 中的指定 *value* 的索引。如果找不到 *value* 且 *value* 小于 *list* 中的一个或多个元素，则为一个负数，该负数是大于 *value* 的第一个元素的索引的按位求补。如果找不到 *value* 且 *value* 大于 *list* 中的任何元素，则为一个负数，该负数是（最后一个元素的索引加 1）的按位求补。

## 异常 ##

 - [ArgumentNullException](http://msdn2.microsoft.com/zh-CN/library/27426hcy)
 : 
*list* 为 ``null``。
 - [ArgumentOutOfRangeException](http://msdn2.microsoft.com/zh-CN/library/8xt94y6e)
 : 
*index* 或 *length* 小于 ``0``。
 - [ArgumentException](http://msdn2.microsoft.com/zh-CN/library/3w1b3114)
 : 
*index* 和 *length* 不指定 *list* 中的有效范围。
 - [InvalidOperationException](http://msdn2.microsoft.com/zh-CN/library/2asft85a)
 : 
*comparer* 为 ``null``，且 *T* 类型没有实现 [IComparable&lt;T&gt;](http://msdn2.microsoft.com/zh-CN/library/4d7sx9hd) 泛型接口。

## 请参见 ##

**参考**

 - [BinarySearch 重载](https://github.com/CYJB/Cyjb/wiki/Cyjb.Collections.ListExt.BinarySearch)
 - [ListExt 类](https://github.com/CYJB/Cyjb/wiki/Cyjb.Collections.ListExt)
 - [Cyjb.Collections 命名空间](https://github.com/CYJB/Cyjb/wiki/Cyjb.Collections)

***
[Cyjb 类库](https://github.com/CYJB/Cyjb)文档，欢迎访问我的[博客](http://www.cnblogs.com/cyjb/)。
