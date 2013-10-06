# InsertItem 方法 #

将元素插入 [KeyedListBase&lt;TKey, TItem&gt;](https://github.com/CYJB/Cyjb/wiki/Cyjb.Collections.ObjectModel.KeyedListBase`2) 的指定索引处。

**命名空间：** [Cyjb.Collections.ObjectModel](https://github.com/CYJB/Cyjb/wiki/Cyjb.Collections.ObjectModel)

**程序集：**Cyjb（在 Cyjb.dll 中）

## 语法 ##

	protected Void InsertItem (
		int index,
		TItem item
	)


**参数**

*index*  
&nbsp;&nbsp;类型：**System.Int32**  
&nbsp;&nbsp;从零开始的索引，应在该位置插入 *item*。  

*item*  
&nbsp;&nbsp;类型：**TItem**  
&nbsp;&nbsp;要插入的对象。对于引用类型，该值可以为 ``null``。  
