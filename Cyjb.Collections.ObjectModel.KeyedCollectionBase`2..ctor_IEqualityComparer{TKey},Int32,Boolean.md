# KeyedCollectionBase&lt;TKey, TItem&gt; 构造函数 (IEqualityComparer&lt;TKey&gt;, int, bool) #

初始化 [KeyedCollectionBase&lt;TKey, TItem&gt;](https://github.com/CYJB/Cyjb/wiki/Cyjb.Collections.ObjectModel.KeyedCollectionBase`2) 类的新实例，该新实例使用指定的相等比较器并在超过指定阈值时创建一个查找字典。

**命名空间：** [Cyjb.Collections.ObjectModel](https://github.com/CYJB/Cyjb/wiki/Cyjb.Collections.ObjectModel)  
**程序集：**Cyjb（在 Cyjb.dll 中）

## 语法 ##

	protected KeyedCollectionBase<TKey, TItem> (
		IEqualityComparer<TKey> comparer,
		int dictionaryCreationThreshold,
		bool isReadOnly
	)


**参数**

*comparer*  
&nbsp;&nbsp;类型：[System.Collections.Generic.IEqualityComparer](http://msdn2.microsoft.com/zh-CN/library/ms132151)<[TKey](https://github.com/CYJB/Cyjb/wiki/Cyjb.Collections.ObjectModel.KeyedCollectionBase`2)>  
&nbsp;&nbsp;比较键时要使用的 [IEqualityComparer&lt;T&gt;](http://msdn2.microsoft.com/zh-CN/library/ms132151) 泛型接口的实现，如果为 ``null``，则使用从 [Default](http://msdn2.microsoft.com/zh-CN/library/ms224763) 获取的该类型的键的默认相等比较器。

*dictionaryCreationThreshold*  
&nbsp;&nbsp;类型：[System.Int32](http://msdn2.microsoft.com/zh-CN/library/td2s409d)  
&nbsp;&nbsp;在不创建查找字典的情况下集合可容纳的元素的数目（``0`` 表示添加第一项时创建查找字典）；或者为 ``-1``，表示指定永远不会创建查找字典。

*isReadOnly*  
&nbsp;&nbsp;类型：[System.Boolean](http://msdn2.microsoft.com/zh-CN/library/a28wyd50)  
&nbsp;&nbsp;集合是否是只读的。

## 异常 ##

 - [ArgumentOutOfRangeException](http://msdn2.microsoft.com/zh-CN/library/8xt94y6e)
 : 
*dictionaryCreationThreshold* 小于 ``-1``。

## 请参见 ##

**参考**

 - [KeyedCollectionBase&lt;TKey, TItem&gt; 重载](https://github.com/CYJB/Cyjb/wiki/Cyjb.Collections.ObjectModel.KeyedCollectionBase`2#ctor)
 - [KeyedCollectionBase&lt;TKey, TItem&gt; 类](https://github.com/CYJB/Cyjb/wiki/Cyjb.Collections.ObjectModel.KeyedCollectionBase`2)
 - [Cyjb.Collections.ObjectModel 命名空间](https://github.com/CYJB/Cyjb/wiki/Cyjb.Collections.ObjectModel)

***
[Cyjb 类库](https://github.com/CYJB/Cyjb)文档，欢迎访问我的[博客](http://www.cnblogs.com/cyjb/)。
