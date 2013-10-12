# SetBase&lt;T&gt;.IntersectWith 方法 #

修改当前集，使该集仅包含指定集合中也存在的元素。

**命名空间：** [Cyjb.Collections.ObjectModel](https://github.com/CYJB/Cyjb/wiki/Cyjb.Collections.ObjectModel)  
**程序集：**Cyjb（在 Cyjb.dll 中）

## 语法 ##

	public void IntersectWith (
		IEnumerable<T> other
	)


**参数**

*other*  
&nbsp;&nbsp;类型：[System.Collections.Generic.IEnumerable](http://msdn2.microsoft.com/zh-CN/library/9eekhta0)<[T](https://github.com/CYJB/Cyjb/wiki/Cyjb.Collections.ObjectModel.SetBase`1)>  
&nbsp;&nbsp;要与当前集进行比较的集合。

## 异常 ##

 - [ArgumentNullException](http://msdn2.microsoft.com/zh-CN/library/27426hcy)
 : 
*other* 为 ``null``。
 - [NotSupportedException](http://msdn2.microsoft.com/zh-CN/library/8a7a4e64)
 : 
[SetBase&lt;T&gt;](https://github.com/CYJB/Cyjb/wiki/Cyjb.Collections.ObjectModel.SetBase`1) 是只读的。

## 请参见 ##

**参考**

 - [SetBase&lt;T&gt; 类](https://github.com/CYJB/Cyjb/wiki/Cyjb.Collections.ObjectModel.SetBase`1)
 - [Cyjb.Collections.ObjectModel 命名空间](https://github.com/CYJB/Cyjb/wiki/Cyjb.Collections.ObjectModel)

***
[Cyjb 类库](https://github.com/CYJB/Cyjb)文档，欢迎访问我的[博客](http://www.cnblogs.com/cyjb/)。
