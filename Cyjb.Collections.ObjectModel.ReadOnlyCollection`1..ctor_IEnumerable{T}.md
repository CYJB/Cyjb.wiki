# ReadOnlyCollection&lt;T&gt; 构造函数 (IEnumerable&lt;T&gt;) #

将 [ReadOnlyCollection&lt;T&gt;](https://github.com/CYJB/Cyjb/wiki/Cyjb.Collections.ObjectModel.ReadOnlyCollection`1) 类的新实例初始化为指定数据的包装。

**命名空间：** [Cyjb.Collections.ObjectModel](https://github.com/CYJB/Cyjb/wiki/Cyjb.Collections.ObjectModel)  
**程序集：**Cyjb（在 Cyjb.dll 中）

## 语法 ##

	public ReadOnlyCollection<T> (
		IEnumerable<T> collection
	)


**参数**

*collection*  
&nbsp;&nbsp;类型：[System.Collections.Generic.IEnumerable](http://msdn2.microsoft.com/zh-CN/library/9eekhta0)<[T](https://github.com/CYJB/Cyjb/wiki/Cyjb.Collections.ObjectModel.ReadOnlyCollection`1)>  
&nbsp;&nbsp;由新的集合包装的数据。

## 备注 ##

如果 *collection* 实现了 [ICollection&lt;T&gt;](http://msdn2.microsoft.com/zh-CN/library/92t2ye13)接口，则使用 *collection* 作为内部集合；否则使用 [List&lt;T&gt;](http://msdn2.microsoft.com/zh-CN/library/6sh2ey19) 作为内部集合。

## 请参见 ##

**参考**

 - [ReadOnlyCollection&lt;T&gt; 重载](https://github.com/CYJB/Cyjb/wiki/Cyjb.Collections.ObjectModel.ReadOnlyCollection`1..ctor)
 - [ReadOnlyCollection&lt;T&gt; 类](https://github.com/CYJB/Cyjb/wiki/Cyjb.Collections.ObjectModel.ReadOnlyCollection`1)
 - [Cyjb.Collections.ObjectModel 命名空间](https://github.com/CYJB/Cyjb/wiki/Cyjb.Collections.ObjectModel)

***
[Cyjb 类库](https://github.com/CYJB/Cyjb)文档，欢迎访问我的[博客](http://www.cnblogs.com/cyjb/)。
