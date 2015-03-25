# ListExt.AddRange&lt;T&gt; 方法 #

将指定集合的元素添加到当前列表中。

**命名空间：** [Cyjb.Collections](https://github.com/CYJB/Cyjb/wiki/Cyjb.Collections)  
**程序集：**Cyjb（在 Cyjb.dll 中）

## 语法 ##

	public static void AddRange<T> (
		this IList<T> list,
		IEnumerable<T> collection
	)


**类型参数**

T : 列表中元素的类型。

**参数**

*list*  
&nbsp;&nbsp;类型：[System.Collections.Generic.IList](http://msdn2.microsoft.com/zh-CN/library/5y536ey6)<[T](https://github.com/CYJB/Cyjb/wiki/Cyjb.Collections.ListExt.AddRange)>  
&nbsp;&nbsp;要添加到的列表。

*collection*  
&nbsp;&nbsp;类型：[System.Collections.Generic.IEnumerable](http://msdn2.microsoft.com/zh-CN/library/9eekhta0)<[T](https://github.com/CYJB/Cyjb/wiki/Cyjb.Collections.ListExt.AddRange)>  
&nbsp;&nbsp;要添加的元素集合。

## 异常 ##

 - [ArgumentNullException](http://msdn2.microsoft.com/zh-CN/library/27426hcy)
 : 
*list* 为 ``null``。
 - [ArgumentNullException](http://msdn2.microsoft.com/zh-CN/library/27426hcy)
 : 
*collection* 为 ``null``。

## 请参见 ##

**参考**

 - [ListExt 类](https://github.com/CYJB/Cyjb/wiki/Cyjb.Collections.ListExt)
 - [Cyjb.Collections 命名空间](https://github.com/CYJB/Cyjb/wiki/Cyjb.Collections)

***
[Cyjb 类库](https://github.com/CYJB/Cyjb)文档，欢迎访问我的[博客](http://www.cnblogs.com/cyjb/)。
