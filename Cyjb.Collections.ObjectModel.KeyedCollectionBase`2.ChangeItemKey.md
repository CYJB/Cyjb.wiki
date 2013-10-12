# KeyedCollectionBase&lt;TKey, TItem&gt;.ChangeItemKey 方法 #

更改与查找字典中指定元素相关联的键。

**命名空间：** [Cyjb.Collections.ObjectModel](https://github.com/CYJB/Cyjb/wiki/Cyjb.Collections.ObjectModel)  
**程序集：**Cyjb（在 Cyjb.dll 中）

## 语法 ##

	protected void ChangeItemKey (
		TItem item,
		TKey newKey
	)


**参数**

*item*  
&nbsp;&nbsp;类型：[TItem](https://github.com/CYJB/Cyjb/wiki/Cyjb.Collections.ObjectModel.KeyedCollectionBase`2)  
&nbsp;&nbsp;要更改其键的元素。

*newKey*  
&nbsp;&nbsp;类型：[TKey](https://github.com/CYJB/Cyjb/wiki/Cyjb.Collections.ObjectModel.KeyedCollectionBase`2)  
&nbsp;&nbsp;*item* 的新键。

## 异常 ##

 - [ArgumentException](http://msdn2.microsoft.com/zh-CN/library/3w1b3114)
 : 
*item* 未找到。
 - [ArgumentException](http://msdn2.microsoft.com/zh-CN/library/3w1b3114)
 : 
*newKey* 在集合中已存在。

## 请参见 ##

**参考**

 - [KeyedCollectionBase&lt;TKey, TItem&gt; 类](https://github.com/CYJB/Cyjb/wiki/Cyjb.Collections.ObjectModel.KeyedCollectionBase`2)
 - [Cyjb.Collections.ObjectModel 命名空间](https://github.com/CYJB/Cyjb/wiki/Cyjb.Collections.ObjectModel)

***
[Cyjb 类库](https://github.com/CYJB/Cyjb)文档，欢迎访问我的[博客](http://www.cnblogs.com/cyjb/)。
