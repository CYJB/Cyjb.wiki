# Iterative&lt;TSource&gt;(IEnumerable&lt;TSource&gt;) 方法 #

通过使用默认的相等比较器对值进行比较返回序列中的重复元素。重复多次的元素只得到其中的第一个。

**命名空间：** [Cyjb](https://github.com/CYJB/Cyjb/wiki/Cyjb)

**程序集：**Cyjb（在 Cyjb.dll 中）

## 语法 ##

	public static IEnumerable<TSource> Iterative<TSource> (
		IEnumerable<TSource> source
	)


**类型参数**

TSource : *source* 中的元素的类型。

**参数**

*source*  
&nbsp;&nbsp;类型：**System.Collections.Generic.IEnumerable{`&lt;TSource&gt;**  
&nbsp;&nbsp;要从中得到重复元素的序列。  

**返回值**

&nbsp;&nbsp;类型：**System.Collections.Generic.IEnumerable{`&lt;TSource&gt;**  
&nbsp;&nbsp;一个序列，包含源序列中的重复元素。  
