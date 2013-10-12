# ArrayExt.BinarySearch&lt;TElement, TKey&gt; 方法 (TElement[], int, int, TKey, Func&lt;TElement, TKey&gt;, IComparer&lt;TKey&gt;) #

使用指定的 [IComparer&lt;T&gt;](http://msdn2.microsoft.com/zh-CN/library/8ehhxeaf) 泛型接口，在一维排序 [Array](http://msdn2.microsoft.com/zh-CN/library/czz5hkty) 的某个元素范围中搜索键值。

**命名空间：** [Cyjb](https://github.com/CYJB/Cyjb/wiki/Cyjb)  
**程序集：**Cyjb（在 Cyjb.dll 中）

## 语法 ##

	public static int BinarySearch<TElement, TKey> (
		this TElement[] array,
		int index,
		int length,
		TKey value,
		Func<TElement, TKey> keySelector,
		IComparer<TKey> comparer
	)


**类型参数**

TElement : 数组元素的类型。

TKey : 要查找的键的类型。

**参数**

*array*  
&nbsp;&nbsp;类型：[TElement](https://github.com/CYJB/Cyjb/wiki/Cyjb.ArrayExt.BinarySearch_TElement[],Int32,Int32,TKey,Func{TElement,TKey},IComparer{TKey})[]  
&nbsp;&nbsp;要搜索的从零开始的一维排序 [Array](http://msdn2.microsoft.com/zh-CN/library/czz5hkty)。

*index*  
&nbsp;&nbsp;类型：[System.Int32](http://msdn2.microsoft.com/zh-CN/library/td2s409d)  
&nbsp;&nbsp;要搜索的范围的起始索引。

*length*  
&nbsp;&nbsp;类型：[System.Int32](http://msdn2.microsoft.com/zh-CN/library/td2s409d)  
&nbsp;&nbsp;要搜索的范围的长度。

*value*  
&nbsp;&nbsp;类型：[TKey](https://github.com/CYJB/Cyjb/wiki/Cyjb.ArrayExt.BinarySearch_TElement[],Int32,Int32,TKey,Func{TElement,TKey},IComparer{TKey})  
&nbsp;&nbsp;要搜索的键值。

*keySelector*  
&nbsp;&nbsp;类型：[System.Func](http://msdn2.microsoft.com/zh-CN/library/bb549151)<[TElement](https://github.com/CYJB/Cyjb/wiki/Cyjb.ArrayExt.BinarySearch_TElement[],Int32,Int32,TKey,Func{TElement,TKey},IComparer{TKey}), [TKey](https://github.com/CYJB/Cyjb/wiki/Cyjb.ArrayExt.BinarySearch_TElement[],Int32,Int32,TKey,Func{TElement,TKey},IComparer{TKey})>  
&nbsp;&nbsp;用于从元素中提取键的函数。

*comparer*  
&nbsp;&nbsp;类型：[System.Collections.Generic.IComparer](http://msdn2.microsoft.com/zh-CN/library/8ehhxeaf)<[TKey](https://github.com/CYJB/Cyjb/wiki/Cyjb.ArrayExt.BinarySearch_TElement[],Int32,Int32,TKey,Func{TElement,TKey},IComparer{TKey})>  
&nbsp;&nbsp;比较元素时要使用的 [IComparer&lt;T&gt;](http://msdn2.microsoft.com/zh-CN/library/8ehhxeaf) 实现。

**返回值**  

&nbsp;&nbsp;类型：[System.Int32](http://msdn2.microsoft.com/zh-CN/library/td2s409d)  
&nbsp;&nbsp;如果找到 *value*，则为指定 *array* 中的指定值的索引。如果找不到值且值小于 *array* 中的一个或多个元素，则为一个负数，该负数是大于值的第一个元素的索引的按位求补。如果找不到值且值大于 *array* 中的任何元素，则为一个负数，该负数是（最后一个元素的索引加 1）的按位求补。

## 请参见 ##

**参考**

 - [BinarySearch 重载](https://github.com/CYJB/Cyjb/wiki/Cyjb.ArrayExt.BinarySearch)
 - [ArrayExt 类](https://github.com/CYJB/Cyjb/wiki/Cyjb.ArrayExt)
 - [Cyjb 命名空间](https://github.com/CYJB/Cyjb/wiki/Cyjb)

***
[Cyjb 类库](https://github.com/CYJB/Cyjb)文档，欢迎访问我的[博客](http://www.cnblogs.com/cyjb/)。
