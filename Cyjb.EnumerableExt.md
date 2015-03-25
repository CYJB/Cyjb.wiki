# EnumerableExt 类 #

提供对 [IEnumerable&lt;T&gt;](http://msdn2.microsoft.com/zh-CN/library/9eekhta0) 接口的扩展方法。

## 继承层次结构 ##

 - [System.Object](http://msdn2.microsoft.com/zh-CN/library/e5kfa45b)
 - &nbsp;&nbsp;[Cyjb.EnumerableExt](https://github.com/CYJB/Cyjb/wiki/Cyjb.EnumerableExt)

**命名空间：** [Cyjb](https://github.com/CYJB/Cyjb/wiki/Cyjb)  
**程序集：**Cyjb（在 Cyjb.dll 中）

## 语法 ##

	public static class EnumerableExt

**EnumerableExt** 类公开以下成员。

## 方法 ##

![公共方法](http://i.msdn.microsoft.com/dynimg/IC91302.gif)
![静态成员](http://i.msdn.microsoft.com/dynimg/IC130242.gif)
&nbsp; 
[FirstIndex&lt;TSource&gt;](https://github.com/CYJB/Cyjb/wiki/Cyjb.EnumerableExt.FirstIndex)
&nbsp; 
返回序列中满足指定条件的第一个元素的索引。


![公共方法](http://i.msdn.microsoft.com/dynimg/IC91302.gif)
![静态成员](http://i.msdn.microsoft.com/dynimg/IC130242.gif)
&nbsp; 
[IsDistinct&lt;TSource&gt;(IEnumerable&lt;TSource&gt;)](https://github.com/CYJB/Cyjb/wiki/Cyjb.EnumerableExt.IsDistinct_IEnumerable{TSource})
&nbsp; 
通过使用默认的相等比较器判断序列中是否不包含重复元素。


![公共方法](http://i.msdn.microsoft.com/dynimg/IC91302.gif)
![静态成员](http://i.msdn.microsoft.com/dynimg/IC130242.gif)
&nbsp; 
[IsDistinct&lt;TSource&gt;(IEnumerable&lt;TSource&gt;, IEqualityComparer&lt;TSource&gt;)](https://github.com/CYJB/Cyjb/wiki/Cyjb.EnumerableExt.IsDistinct_IEnumerable{TSource},IEqualityComparer{TSource})
&nbsp; 
通过使用指定的 [IEqualityComparer&lt;T&gt;](http://msdn2.microsoft.com/zh-CN/library/ms132151) 判断序列中是否不包含重复元素。


![公共方法](http://i.msdn.microsoft.com/dynimg/IC91302.gif)
![静态成员](http://i.msdn.microsoft.com/dynimg/IC130242.gif)
&nbsp; 
[Iterative&lt;TSource&gt;(IEnumerable&lt;TSource&gt;)](https://github.com/CYJB/Cyjb/wiki/Cyjb.EnumerableExt.Iterative_IEnumerable{TSource})
&nbsp; 
通过使用默认的相等比较器对值进行比较返回序列中的重复元素。


![公共方法](http://i.msdn.microsoft.com/dynimg/IC91302.gif)
![静态成员](http://i.msdn.microsoft.com/dynimg/IC130242.gif)
&nbsp; 
[Iterative&lt;TSource&gt;(IEnumerable&lt;TSource&gt;, IEqualityComparer&lt;TSource&gt;)](https://github.com/CYJB/Cyjb/wiki/Cyjb.EnumerableExt.Iterative_IEnumerable{TSource},IEqualityComparer{TSource})
&nbsp; 
通过使用指定的 [IEqualityComparer&lt;T&gt;](http://msdn2.microsoft.com/zh-CN/library/ms132151) 对值进行比较返回序列中的重复元素。


![公共方法](http://i.msdn.microsoft.com/dynimg/IC91302.gif)
![静态成员](http://i.msdn.microsoft.com/dynimg/IC130242.gif)
&nbsp; 
[LastIndex&lt;TSource&gt;](https://github.com/CYJB/Cyjb/wiki/Cyjb.EnumerableExt.LastIndex)
&nbsp; 
返回序列中满足指定条件的最后一个元素的索引。


![公共方法](http://i.msdn.microsoft.com/dynimg/IC91302.gif)
![静态成员](http://i.msdn.microsoft.com/dynimg/IC130242.gif)
&nbsp; 
[RandomOrder&lt;TSource&gt;](https://github.com/CYJB/Cyjb/wiki/Cyjb.EnumerableExt.RandomOrder)
&nbsp; 
随机打乱转序列中元素的顺序。


## 请参见 ##

**参考**

 - [Cyjb 命名空间](https://github.com/CYJB/Cyjb/wiki/Cyjb)

***
[Cyjb 类库](https://github.com/CYJB/Cyjb)文档，欢迎访问我的[博客](http://www.cnblogs.com/cyjb/)。
