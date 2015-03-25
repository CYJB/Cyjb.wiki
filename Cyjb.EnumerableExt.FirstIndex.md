# EnumerableExt.FirstIndex&lt;TSource&gt; 方法 #

返回序列中满足指定条件的第一个元素的索引。

**命名空间：** [Cyjb](https://github.com/CYJB/Cyjb/wiki/Cyjb)  
**程序集：**Cyjb（在 Cyjb.dll 中）

## 语法 ##

	public static int FirstIndex<TSource> (
		this IEnumerable<TSource> source,
		Func<TSource, bool> predicate
	)


**类型参数**

TSource : *source* 中的元素的类型。

**参数**

*source*  
&nbsp;&nbsp;类型：[System.Collections.Generic.IEnumerable](http://msdn2.microsoft.com/zh-CN/library/9eekhta0)<[TSource](https://github.com/CYJB/Cyjb/wiki/Cyjb.EnumerableExt.FirstIndex)>  
&nbsp;&nbsp;要从中返回元素索引的 [IEnumerable&lt;T&gt;](http://msdn2.microsoft.com/zh-CN/library/9eekhta0)。

*predicate*  
&nbsp;&nbsp;类型：[System.Func](http://msdn2.microsoft.com/zh-CN/library/bb549151)<[TSource](https://github.com/CYJB/Cyjb/wiki/Cyjb.EnumerableExt.FirstIndex), [Boolean](http://msdn2.microsoft.com/zh-CN/library/a28wyd50)>  
&nbsp;&nbsp;用于测试每个元素是否满足条件的函数。

**返回值**  

&nbsp;&nbsp;类型：[System.Int32](http://msdn2.microsoft.com/zh-CN/library/td2s409d)  
&nbsp;&nbsp;序列中通过指定谓词函数中的测试的第一个元素的索引。如果没有这样的元素，则返回 ``-1``。

## 异常 ##

 - [ArgumentNullException](http://msdn2.microsoft.com/zh-CN/library/27426hcy)
 : 
*source* 为 ``null``。
 - [ArgumentNullException](http://msdn2.microsoft.com/zh-CN/library/27426hcy)
 : 
*predicate* 为 ``null``。

## 请参见 ##

**参考**

 - [EnumerableExt 类](https://github.com/CYJB/Cyjb/wiki/Cyjb.EnumerableExt)
 - [Cyjb 命名空间](https://github.com/CYJB/Cyjb/wiki/Cyjb)

***
[Cyjb 类库](https://github.com/CYJB/Cyjb)文档，欢迎访问我的[博客](http://www.cnblogs.com/cyjb/)。
