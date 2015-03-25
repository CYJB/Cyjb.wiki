# ReadOnlyList&lt;T&gt; 构造函数 (IEnumerable&lt;T&gt;) #

将 [ReadOnlyList&lt;T&gt;](https://github.com/CYJB/Cyjb/wiki/Cyjb.Collections.ObjectModel.ReadOnlyList`1) 类的新实例初始化为指定数据的包装。

**命名空间：** [Cyjb.Collections.ObjectModel](https://github.com/CYJB/Cyjb/wiki/Cyjb.Collections.ObjectModel)  
**程序集：**Cyjb（在 Cyjb.dll 中）

## 语法 ##

	public ReadOnlyList<T> (
		IEnumerable<T> list
	)


**参数**

*list*  
&nbsp;&nbsp;类型：[System.Collections.Generic.IEnumerable](http://msdn2.microsoft.com/zh-CN/library/9eekhta0)<[T](https://github.com/CYJB/Cyjb/wiki/Cyjb.Collections.ObjectModel.ReadOnlyList`1)>  
&nbsp;&nbsp;由新的列表包装的集合。

## 备注 ##

如果 *list* 实现了 [IList&lt;T&gt;](http://msdn2.microsoft.com/zh-CN/library/5y536ey6)接口，则使用 *list* 作为内部集合；否则使用 [List&lt;T&gt;](http://msdn2.microsoft.com/zh-CN/library/6sh2ey19) 作为内部集合。

## 请参见 ##

**参考**

 - [ReadOnlyList&lt;T&gt; 重载](https://github.com/CYJB/Cyjb/wiki/Cyjb.Collections.ObjectModel.ReadOnlyList`1..ctor)
 - [ReadOnlyList&lt;T&gt; 类](https://github.com/CYJB/Cyjb/wiki/Cyjb.Collections.ObjectModel.ReadOnlyList`1)
 - [Cyjb.Collections.ObjectModel 命名空间](https://github.com/CYJB/Cyjb/wiki/Cyjb.Collections.ObjectModel)

***
[Cyjb 类库](https://github.com/CYJB/Cyjb)文档，欢迎访问我的[博客](http://www.cnblogs.com/cyjb/)。
