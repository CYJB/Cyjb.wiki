# DictionaryBase&lt;TKey, TValue&gt;.TryGetValue 方法 (TKey, bool, TValue) #

获取与指定的键相关联的值。

**命名空间：** [Cyjb.Collections.ObjectModel](https://github.com/CYJB/Cyjb/wiki/Cyjb.Collections.ObjectModel)  
**程序集：**Cyjb（在 Cyjb.dll 中）

## 语法 ##

	protected bool TryGetValue (
		TKey key,
		bool queryValue,
		out TValue value
	)


**参数**

*key*  
&nbsp;&nbsp;类型：[TKey](https://github.com/CYJB/Cyjb/wiki/Cyjb.Collections.ObjectModel.DictionaryBase`2)  
&nbsp;&nbsp;要获取其值的键。

*queryValue*  
&nbsp;&nbsp;类型：[System.Boolean](http://msdn2.microsoft.com/zh-CN/library/a28wyd50)  
&nbsp;&nbsp;是否需要获取值。如果为 ``true``，则需要获取值；否则只需要返回是否存在的布尔值。

*value*  
&nbsp;&nbsp;类型：[TValue](https://github.com/CYJB/Cyjb/wiki/Cyjb.Collections.ObjectModel.DictionaryBase`2)  
&nbsp;&nbsp;当此方法返回时，如果找到指定键，则返回与该键相关联的值；否则，将返回 *key* 参数的类型的默认值。该参数未经初始化即被传递。

**返回值**  

&nbsp;&nbsp;类型：[System.Boolean](http://msdn2.microsoft.com/zh-CN/library/a28wyd50)  
&nbsp;&nbsp;如果 [DictionaryBase&lt;TKey, TValue&gt;](https://github.com/CYJB/Cyjb/wiki/Cyjb.Collections.ObjectModel.DictionaryBase`2) 对象包含具有指定键的元素，则为 ``true``；否则，为 ``false``。

## 请参见 ##

**参考**

 - [TryGetValue 重载](https://github.com/CYJB/Cyjb/wiki/Cyjb.Collections.ObjectModel.DictionaryBase`2.TryGetValue)
 - [DictionaryBase&lt;TKey, TValue&gt; 类](https://github.com/CYJB/Cyjb/wiki/Cyjb.Collections.ObjectModel.DictionaryBase`2)
 - [Cyjb.Collections.ObjectModel 命名空间](https://github.com/CYJB/Cyjb/wiki/Cyjb.Collections.ObjectModel)

***
[Cyjb 类库](https://github.com/CYJB/Cyjb)文档，欢迎访问我的[博客](http://www.cnblogs.com/cyjb/)。
