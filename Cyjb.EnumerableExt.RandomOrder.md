# EnumerableExt.RandomOrder&lt;TSource&gt; 方法 #

随机打乱转序列中元素的顺序。

**命名空间：** [Cyjb](https://github.com/CYJB/Cyjb/wiki/Cyjb)  
**程序集：**Cyjb（在 Cyjb.dll 中）

## 语法 ##

	public static IEnumerable<TSource> RandomOrder<TSource> (
		this IEnumerable<TSource> source
	)


**类型参数**

TSource : *source* 中的元素的类型。

**参数**

*source*  
&nbsp;&nbsp;类型：[System.Collections.Generic.IEnumerable](http://msdn2.microsoft.com/zh-CN/library/9eekhta0)<[TSource](https://github.com/CYJB/Cyjb/wiki/Cyjb.EnumerableExt.RandomOrder)>  
&nbsp;&nbsp;要随机打乱顺序的值序列。

**返回值**  

&nbsp;&nbsp;类型：[System.Collections.Generic.IEnumerable](http://msdn2.microsoft.com/zh-CN/library/9eekhta0)<[TSource](https://github.com/CYJB/Cyjb/wiki/Cyjb.EnumerableExt.RandomOrder)>  
&nbsp;&nbsp;一个序列，其元素以随机顺序对应于输入序列的元素。

## 异常 ##

 - [ArgumentNullException](http://msdn2.microsoft.com/zh-CN/library/27426hcy)
 : 
*source* 为 ``null``。

## 请参见 ##

**参考**

 - [EnumerableExt 类](https://github.com/CYJB/Cyjb/wiki/Cyjb.EnumerableExt)
 - [Cyjb 命名空间](https://github.com/CYJB/Cyjb/wiki/Cyjb)

***
[Cyjb 类库](https://github.com/CYJB/Cyjb)文档，欢迎访问我的[博客](http://www.cnblogs.com/cyjb/)。
