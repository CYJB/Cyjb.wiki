# EnumerableExt.Iterative&lt;TSource&gt; 方法 (IEnumerable&lt;TSource&gt;, IEqualityComparer&lt;TSource&gt;) #

通过使用指定的 [IEqualityComparer&lt;T&gt;](http://msdn2.microsoft.com/zh-CN/library/ms132151) 对值进行比较返回序列中的重复元素。

**命名空间：** [Cyjb](https://github.com/CYJB/Cyjb/wiki/Cyjb)  
**程序集：**Cyjb（在 Cyjb.dll 中）

## 语法 ##

	public static IEnumerable<TSource> Iterative<TSource> (
		this IEnumerable<TSource> source,
		IEqualityComparer<TSource> comparer
	)


**类型参数**

TSource : *source* 中的元素的类型。

**参数**

*source*  
&nbsp;&nbsp;类型：[System.Collections.Generic.IEnumerable](http://msdn2.microsoft.com/zh-CN/library/9eekhta0)<[TSource](https://github.com/CYJB/Cyjb/wiki/Cyjb.EnumerableExt.Iterative_IEnumerable{TSource},IEqualityComparer{TSource})>  
&nbsp;&nbsp;要从中得到重复元素的序列。

*comparer*  
&nbsp;&nbsp;类型：[System.Collections.Generic.IEqualityComparer](http://msdn2.microsoft.com/zh-CN/library/ms132151)<[TSource](https://github.com/CYJB/Cyjb/wiki/Cyjb.EnumerableExt.Iterative_IEnumerable{TSource},IEqualityComparer{TSource})>  
&nbsp;&nbsp;用于比较值的 [IEqualityComparer&lt;T&gt;](http://msdn2.microsoft.com/zh-CN/library/ms132151)。

**返回值**  

&nbsp;&nbsp;类型：[System.Collections.Generic.IEnumerable](http://msdn2.microsoft.com/zh-CN/library/9eekhta0)<[TSource](https://github.com/CYJB/Cyjb/wiki/Cyjb.EnumerableExt.Iterative_IEnumerable{TSource},IEqualityComparer{TSource})>  
&nbsp;&nbsp;一个序列，包含源序列中的重复元素。

## 异常 ##

 - [ArgumentNullException](http://msdn2.microsoft.com/zh-CN/library/27426hcy)
 : 
*source* 为 ``null``。

## 请参见 ##

**参考**

 - [Iterative 重载](https://github.com/CYJB/Cyjb/wiki/Cyjb.EnumerableExt.Iterative)
 - [EnumerableExt 类](https://github.com/CYJB/Cyjb/wiki/Cyjb.EnumerableExt)
 - [Cyjb 命名空间](https://github.com/CYJB/Cyjb/wiki/Cyjb)

***
[Cyjb 类库](https://github.com/CYJB/Cyjb)文档，欢迎访问我的[博客](http://www.cnblogs.com/cyjb/)。
