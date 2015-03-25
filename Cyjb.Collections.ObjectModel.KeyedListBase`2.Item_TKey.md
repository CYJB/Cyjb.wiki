# KeyedListBase&lt;TKey, TItem&gt;.Item 属性 [TKey] #

获取具有指定键的元素。

**命名空间：** [Cyjb.Collections.ObjectModel](https://github.com/CYJB/Cyjb/wiki/Cyjb.Collections.ObjectModel)  
**程序集：**Cyjb（在 Cyjb.dll 中）

## 语法 ##

	public TItem Item { get; }

**属性值**

类型：[TItem](https://github.com/CYJB/Cyjb/wiki/Cyjb.Collections.ObjectModel.KeyedListBase`2)  
带有指定键的元素。如果未找到具有指定键的元素，则引发异常。

## 异常 ##

 - [ArgumentNullException](http://msdn2.microsoft.com/zh-CN/library/27426hcy)
 : 
*key* 为 ``null``。
 - [KeyNotFoundException](http://msdn2.microsoft.com/zh-CN/library/9a35cy81)
 : 
在列表中不存在 *key*。

## 请参见 ##

**参考**

 - [Item 重载](https://github.com/CYJB/Cyjb/wiki/Cyjb.Collections.ObjectModel.KeyedListBase`2.Item)
 - [KeyedListBase&lt;TKey, TItem&gt; 类](https://github.com/CYJB/Cyjb/wiki/Cyjb.Collections.ObjectModel.KeyedListBase`2)
 - [Cyjb.Collections.ObjectModel 命名空间](https://github.com/CYJB/Cyjb/wiki/Cyjb.Collections.ObjectModel)

***
[Cyjb 类库](https://github.com/CYJB/Cyjb)文档，欢迎访问我的[博客](http://www.cnblogs.com/cyjb/)。
