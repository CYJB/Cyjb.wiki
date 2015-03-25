# ListExt.InsertRange&lt;T&gt; 方法 #

将指定集合的元素插入到当前列表的指定索引处。

**命名空间：** [Cyjb.Collections](https://github.com/CYJB/Cyjb/wiki/Cyjb.Collections)  
**程序集：**Cyjb（在 Cyjb.dll 中）

## 语法 ##

	public static void InsertRange<T> (
		this IList<T> list,
		int index,
		IEnumerable<T> collection
	)


**类型参数**

T : 列表中元素的类型。

**参数**

*list*  
&nbsp;&nbsp;类型：[System.Collections.Generic.IList](http://msdn2.microsoft.com/zh-CN/library/5y536ey6)<[T](https://github.com/CYJB/Cyjb/wiki/Cyjb.Collections.ListExt.InsertRange)>  
&nbsp;&nbsp;要插入到的列表。

*index*  
&nbsp;&nbsp;类型：[System.Int32](http://msdn2.microsoft.com/zh-CN/library/td2s409d)  
&nbsp;&nbsp;从零开始的索引，在此处开始插入新元素。

*collection*  
&nbsp;&nbsp;类型：[System.Collections.Generic.IEnumerable](http://msdn2.microsoft.com/zh-CN/library/9eekhta0)<[T](https://github.com/CYJB/Cyjb/wiki/Cyjb.Collections.ListExt.InsertRange)>  
&nbsp;&nbsp;要插入的元素集合。

## 异常 ##

 - [ArgumentNullException](http://msdn2.microsoft.com/zh-CN/library/27426hcy)
 : 
*list* 为 ``null``。
 - [ArgumentNullException](http://msdn2.microsoft.com/zh-CN/library/27426hcy)
 : 
*collection* 为 ``null``。
 - [ArgumentOutOfRangeException](http://msdn2.microsoft.com/zh-CN/library/8xt94y6e)
 : 
*index* 不是 *list* 中的有效索引。

## 请参见 ##

**参考**

 - [ListExt 类](https://github.com/CYJB/Cyjb/wiki/Cyjb.Collections.ListExt)
 - [Cyjb.Collections 命名空间](https://github.com/CYJB/Cyjb/wiki/Cyjb.Collections)

***
[Cyjb 类库](https://github.com/CYJB/Cyjb)文档，欢迎访问我的[博客](http://www.cnblogs.com/cyjb/)。
