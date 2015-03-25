# ListExt.BinarySearch&lt;TElement, TKey&gt; 方法 (IList&lt;TElement&gt;, int, int, TKey, Func&lt;TElement, TKey&gt;, IComparer&lt;TKey&gt;) #

使用指定的 [IComparer&lt;T&gt;](http://msdn2.microsoft.com/zh-CN/library/8ehhxeaf) 泛型接口，在排序 [IList&lt;T&gt;](http://msdn2.microsoft.com/zh-CN/library/5y536ey6) 的某个元素范围中搜索键值。

**命名空间：** [Cyjb.Collections](https://github.com/CYJB/Cyjb/wiki/Cyjb.Collections)  
**程序集：**Cyjb（在 Cyjb.dll 中）

## 语法 ##

	public static int BinarySearch<TElement, TKey> (
		this IList<TElement> list,
		int index,
		int length,
		TKey value,
		Func<TElement, TKey> keySelector,
		IComparer<TKey> comparer
	)


**类型参数**

TElement : 列表元素的类型。

TKey : 要查找的键的类型。

**参数**

*list*  
&nbsp;&nbsp;类型：[System.Collections.Generic.IList](http://msdn2.microsoft.com/zh-CN/library/5y536ey6)<[TElement](https://github.com/CYJB/Cyjb/wiki/Cyjb.Collections.ListExt.BinarySearch_IList{TElement},Int32,Int32,TKey,Func{TElement,TKey},IComparer{TKey})>  
&nbsp;&nbsp;要搜索的从零开始的排序 [IList&lt;T&gt;](http://msdn2.microsoft.com/zh-CN/library/5y536ey6)。

*index*  
&nbsp;&nbsp;类型：[System.Int32](http://msdn2.microsoft.com/zh-CN/library/td2s409d)  
&nbsp;&nbsp;要搜索的范围的起始索引。

*length*  
&nbsp;&nbsp;类型：[System.Int32](http://msdn2.microsoft.com/zh-CN/library/td2s409d)  
&nbsp;&nbsp;要搜索的范围的长度。

*value*  
&nbsp;&nbsp;类型：[TKey](https://github.com/CYJB/Cyjb/wiki/Cyjb.Collections.ListExt.BinarySearch_IList{TElement},Int32,Int32,TKey,Func{TElement,TKey},IComparer{TKey})  
&nbsp;&nbsp;要搜索的键值。

*keySelector*  
&nbsp;&nbsp;类型：[System.Func](http://msdn2.microsoft.com/zh-CN/library/bb549151)<[TElement](https://github.com/CYJB/Cyjb/wiki/Cyjb.Collections.ListExt.BinarySearch_IList{TElement},Int32,Int32,TKey,Func{TElement,TKey},IComparer{TKey}), [TKey](https://github.com/CYJB/Cyjb/wiki/Cyjb.Collections.ListExt.BinarySearch_IList{TElement},Int32,Int32,TKey,Func{TElement,TKey},IComparer{TKey})>  
&nbsp;&nbsp;用于从元素中提取键的函数。

*comparer*  
&nbsp;&nbsp;类型：[System.Collections.Generic.IComparer](http://msdn2.microsoft.com/zh-CN/library/8ehhxeaf)<[TKey](https://github.com/CYJB/Cyjb/wiki/Cyjb.Collections.ListExt.BinarySearch_IList{TElement},Int32,Int32,TKey,Func{TElement,TKey},IComparer{TKey})>  
&nbsp;&nbsp;比较元素时要使用的 [IComparer&lt;T&gt;](http://msdn2.microsoft.com/zh-CN/library/8ehhxeaf) 实现。

**返回值**  

&nbsp;&nbsp;类型：[System.Int32](http://msdn2.microsoft.com/zh-CN/library/td2s409d)  
&nbsp;&nbsp;如果找到 *value*，则为指定 *list* 中的指定 *value* 的索引。如果找不到 *value* 且 *value* 小于 *list* 中的一个或多个元素，则为一个负数，该负数是大于 *value* 的第一个元素的索引的按位求补。如果找不到 *value* 且 *value* 大于 *list* 中的任何元素，则为一个负数，该负数是（最后一个元素的索引加 1）的按位求补。

## 异常 ##

 - [ArgumentNullException](http://msdn2.microsoft.com/zh-CN/library/27426hcy)
 : 
*list* 为 ``null``。
 - [ArgumentNullException](http://msdn2.microsoft.com/zh-CN/library/27426hcy)
 : 
*keySelector* 为 ``null``。
 - [ArgumentOutOfRangeException](http://msdn2.microsoft.com/zh-CN/library/8xt94y6e)
 : 
*index* 或 *length* 小于 ``0``。
 - [ArgumentException](http://msdn2.microsoft.com/zh-CN/library/3w1b3114)
 : 
*index* 和 *length* 不指定 *list* 中的有效范围。
 - [InvalidOperationException](http://msdn2.microsoft.com/zh-CN/library/2asft85a)
 : 
*comparer* 为 ``null``，且 *TKey* 类型没有实现 [IComparable&lt;T&gt;](http://msdn2.microsoft.com/zh-CN/library/4d7sx9hd) 泛型接口。

## 请参见 ##

**参考**

 - [BinarySearch 重载](https://github.com/CYJB/Cyjb/wiki/Cyjb.Collections.ListExt.BinarySearch)
 - [ListExt 类](https://github.com/CYJB/Cyjb/wiki/Cyjb.Collections.ListExt)
 - [Cyjb.Collections 命名空间](https://github.com/CYJB/Cyjb/wiki/Cyjb.Collections)

***
[Cyjb 类库](https://github.com/CYJB/Cyjb)文档，欢迎访问我的[博客](http://www.cnblogs.com/cyjb/)。
