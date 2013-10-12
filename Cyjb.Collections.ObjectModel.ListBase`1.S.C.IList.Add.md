# ListBase&lt;T&gt;.IList.Add 方法 #

向 [ListBase&lt;T&gt;](https://github.com/CYJB/Cyjb/wiki/Cyjb.Collections.ObjectModel.ListBase`1) 中添加项。

**命名空间：** [Cyjb.Collections.ObjectModel](https://github.com/CYJB/Cyjb/wiki/Cyjb.Collections.ObjectModel)  
**程序集：**Cyjb（在 Cyjb.dll 中）

## 语法 ##

	public int IList.Add (
		object value
	)


**参数**

*value*  
&nbsp;&nbsp;类型：[System.Object](http://msdn2.microsoft.com/zh-CN/library/e5kfa45b)  
&nbsp;&nbsp;要添加到 [ListBase&lt;T&gt;](https://github.com/CYJB/Cyjb/wiki/Cyjb.Collections.ObjectModel.ListBase`1) 的对象。

**返回值**  

&nbsp;&nbsp;类型：[System.Int32](http://msdn2.microsoft.com/zh-CN/library/td2s409d)  
&nbsp;&nbsp;新元素所插入到的位置，或为 ``-1`` 以指示未将该项插入到集合中。

**实现**

[IList.Add(object)](http://msdn2.microsoft.com/zh-CN/library/y7w723z6)

## 异常 ##

 - [NotSupportedException](http://msdn2.microsoft.com/zh-CN/library/8a7a4e64)
 : 
[ListBase&lt;T&gt;](https://github.com/CYJB/Cyjb/wiki/Cyjb.Collections.ObjectModel.ListBase`1) 是只读的。

## 请参见 ##

**参考**

 - [ListBase&lt;T&gt; 类](https://github.com/CYJB/Cyjb/wiki/Cyjb.Collections.ObjectModel.ListBase`1)
 - [Cyjb.Collections.ObjectModel 命名空间](https://github.com/CYJB/Cyjb/wiki/Cyjb.Collections.ObjectModel)

***
[Cyjb 类库](https://github.com/CYJB/Cyjb)文档，欢迎访问我的[博客](http://www.cnblogs.com/cyjb/)。
