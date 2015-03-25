# KeyedListBase&lt;TKey, TItem&gt;.InsertItem 方法 #

将元素插入 [KeyedListBase&lt;TKey, TItem&gt;](https://github.com/CYJB/Cyjb/wiki/Cyjb.Collections.ObjectModel.KeyedListBase`2) 的指定索引处。

**命名空间：** [Cyjb.Collections.ObjectModel](https://github.com/CYJB/Cyjb/wiki/Cyjb.Collections.ObjectModel)  
**程序集：**Cyjb（在 Cyjb.dll 中）

## 语法 ##

	protected void InsertItem (
		int index,
		TItem item
	)


**参数**

*index*  
&nbsp;&nbsp;类型：[System.Int32](http://msdn2.microsoft.com/zh-CN/library/td2s409d)  
&nbsp;&nbsp;从零开始的索引，应在该位置插入 *item*。

*item*  
&nbsp;&nbsp;类型：[TItem](https://github.com/CYJB/Cyjb/wiki/Cyjb.Collections.ObjectModel.KeyedListBase`2)  
&nbsp;&nbsp;要插入的对象。对于引用类型，该值可以为 ``null``。

## 异常 ##

 - [ArgumentNullException](http://msdn2.microsoft.com/zh-CN/library/27426hcy)
 : 
*item* 为 ``null``。

## 请参见 ##

**参考**

 - [KeyedListBase&lt;TKey, TItem&gt; 类](https://github.com/CYJB/Cyjb/wiki/Cyjb.Collections.ObjectModel.KeyedListBase`2)
 - [Cyjb.Collections.ObjectModel 命名空间](https://github.com/CYJB/Cyjb/wiki/Cyjb.Collections.ObjectModel)

***
[Cyjb 类库](https://github.com/CYJB/Cyjb)文档，欢迎访问我的[博客](http://www.cnblogs.com/cyjb/)。
