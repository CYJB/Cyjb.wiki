# EnumerableExt.Each&lt;TSource&gt; 方法 (IEnumerable&lt;TSource&gt;, Action&lt;TSource&gt;) #

对序列中的所有元素依次执行操作。

**命名空间：** [Cyjb](https://github.com/CYJB/Cyjb/wiki/Cyjb)  
**程序集：**Cyjb（在 Cyjb.dll 中）

## 语法 ##

	public static IEnumerable<TSource> Each<TSource> (
		this IEnumerable<TSource> source,
		Action<TSource> action
	)


**类型参数**

TSource : *source* 中的元素的类型。

**参数**

*source*  
&nbsp;&nbsp;类型：[System.Collections.Generic.IEnumerable](http://msdn2.microsoft.com/zh-CN/library/9eekhta0)<[TSource](https://github.com/CYJB/Cyjb/wiki/Cyjb.EnumerableExt.Each_IEnumerable{TSource},Action{TSource})>  
&nbsp;&nbsp;包含要应用操作的元素的 [IEnumerable&lt;T&gt;](http://msdn2.microsoft.com/zh-CN/library/9eekhta0)。

*action*  
&nbsp;&nbsp;类型：[System.Action](http://msdn2.microsoft.com/zh-CN/library/018hxwa8)<[TSource](https://github.com/CYJB/Cyjb/wiki/Cyjb.EnumerableExt.Each_IEnumerable{TSource},Action{TSource})>  
&nbsp;&nbsp;用于对每个元素执行的操作的函数。

**返回值**  

&nbsp;&nbsp;类型：[System.Collections.Generic.IEnumerable](http://msdn2.microsoft.com/zh-CN/library/9eekhta0)<[TSource](https://github.com/CYJB/Cyjb/wiki/Cyjb.EnumerableExt.Each_IEnumerable{TSource},Action{TSource})>  
&nbsp;&nbsp;类型为 [IEnumerable&lt;T&gt;](http://msdn2.microsoft.com/zh-CN/library/9eekhta0) 的输入序列。

## 请参见 ##

**参考**

 - [Each 重载](https://github.com/CYJB/Cyjb/wiki/Cyjb.EnumerableExt.Each)
 - [EnumerableExt 类](https://github.com/CYJB/Cyjb/wiki/Cyjb.EnumerableExt)
 - [Cyjb 命名空间](https://github.com/CYJB/Cyjb/wiki/Cyjb)

***
[Cyjb 类库](https://github.com/CYJB/Cyjb)文档，欢迎访问我的[博客](http://www.cnblogs.com/cyjb/)。
