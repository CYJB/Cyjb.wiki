# KeyedCollectionBase&lt;TKey, TItem&gt;.Remove 方法 (TKey) #

从 [KeyedCollectionBase&lt;TKey, TItem&gt;](https://github.com/CYJB/Cyjb/wiki/Cyjb.Collections.ObjectModel.KeyedCollectionBase`2) 中移除具有指定键的元素。

**命名空间：** [Cyjb.Collections.ObjectModel](https://github.com/CYJB/Cyjb/wiki/Cyjb.Collections.ObjectModel)  
**程序集：**Cyjb（在 Cyjb.dll 中）

## 语法 ##

	public bool Remove (
		TKey key
	)


**参数**

*key*  
&nbsp;&nbsp;类型：[TKey](https://github.com/CYJB/Cyjb/wiki/Cyjb.Collections.ObjectModel.KeyedCollectionBase`2)  
&nbsp;&nbsp;要移除的元素的键。

**返回值**  

&nbsp;&nbsp;类型：[System.Boolean](http://msdn2.microsoft.com/zh-CN/library/a28wyd50)  
&nbsp;&nbsp;如果已从 [KeyedCollectionBase&lt;TKey, TItem&gt;](https://github.com/CYJB/Cyjb/wiki/Cyjb.Collections.ObjectModel.KeyedCollectionBase`2) 中成功移除元素，则为 ``true``；否则为 ``false``。如果在原始 [KeyedCollectionBase&lt;TKey, TItem&gt;](https://github.com/CYJB/Cyjb/wiki/Cyjb.Collections.ObjectModel.KeyedCollectionBase`2) 中没有找到指定的键，该方法也会返回 ``false``。

## 异常 ##

 - [ArgumentNullException](http://msdn2.microsoft.com/zh-CN/library/27426hcy)
 : 
*key* 为 ``null``。

## 请参见 ##

**参考**

 - [Remove 重载](https://github.com/CYJB/Cyjb/wiki/Cyjb.Collections.ObjectModel.KeyedCollectionBase`2.Remove)
 - [KeyedCollectionBase&lt;TKey, TItem&gt; 类](https://github.com/CYJB/Cyjb/wiki/Cyjb.Collections.ObjectModel.KeyedCollectionBase`2)
 - [Cyjb.Collections.ObjectModel 命名空间](https://github.com/CYJB/Cyjb/wiki/Cyjb.Collections.ObjectModel)

***
[Cyjb 类库](https://github.com/CYJB/Cyjb)文档，欢迎访问我的[博客](http://www.cnblogs.com/cyjb/)。
