# DictionaryBase&lt;TKey, TValue&gt;.IDictionary.Add 方法 #

在 [DictionaryBase&lt;TKey, TValue&gt;](https://github.com/CYJB/Cyjb/wiki/Cyjb.Collections.ObjectModel.DictionaryBase`2) 对象中添加一个带有所提供的键和值的元素。

**命名空间：** [Cyjb.Collections.ObjectModel](https://github.com/CYJB/Cyjb/wiki/Cyjb.Collections.ObjectModel)  
**程序集：**Cyjb（在 Cyjb.dll 中）

## 语法 ##

	public void IDictionary.Add (
		object key,
		object value
	)


**参数**

*key*  
&nbsp;&nbsp;类型：[System.Object](http://msdn2.microsoft.com/zh-CN/library/e5kfa45b)  
&nbsp;&nbsp;用作要添加的元素的键的 [Object](http://msdn2.microsoft.com/zh-CN/library/e5kfa45b)。

*value*  
&nbsp;&nbsp;类型：[System.Object](http://msdn2.microsoft.com/zh-CN/library/e5kfa45b)  
&nbsp;&nbsp;用作要添加的元素的值的 [Object](http://msdn2.microsoft.com/zh-CN/library/e5kfa45b)。

**实现**

[IDictionary.Add(object, object)](http://msdn2.microsoft.com/zh-CN/library/sdk9s35c)

## 异常 ##

 - [ArgumentNullException](http://msdn2.microsoft.com/zh-CN/library/27426hcy)
 : 
[DictionaryBase&lt;TKey, TValue&gt;](https://github.com/CYJB/Cyjb/wiki/Cyjb.Collections.ObjectModel.DictionaryBase`2) 对象中已存在具有相同键的元素。
 - [NotSupportedException](http://msdn2.microsoft.com/zh-CN/library/8a7a4e64)
 : 
[DictionaryBase&lt;TKey, TValue&gt;](https://github.com/CYJB/Cyjb/wiki/Cyjb.Collections.ObjectModel.DictionaryBase`2) 是只读的。

## 请参见 ##

**参考**

 - [DictionaryBase&lt;TKey, TValue&gt; 类](https://github.com/CYJB/Cyjb/wiki/Cyjb.Collections.ObjectModel.DictionaryBase`2)
 - [Cyjb.Collections.ObjectModel 命名空间](https://github.com/CYJB/Cyjb/wiki/Cyjb.Collections.ObjectModel)

***
[Cyjb 类库](https://github.com/CYJB/Cyjb)文档，欢迎访问我的[博客](http://www.cnblogs.com/cyjb/)。
