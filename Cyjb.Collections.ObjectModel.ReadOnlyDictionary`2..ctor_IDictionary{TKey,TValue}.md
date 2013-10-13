# ReadOnlyDictionary&lt;TKey, TValue&gt; 构造函数 (IDictionary&lt;TKey, TValue&gt;) #

将 [ReadOnlyDictionary&lt;TKey, TValue&gt;](https://github.com/CYJB/Cyjb/wiki/Cyjb.Collections.ObjectModel.ReadOnlyDictionary`2) 类的新实例初始化为指定字典的包装。

**命名空间：** [Cyjb.Collections.ObjectModel](https://github.com/CYJB/Cyjb/wiki/Cyjb.Collections.ObjectModel)  
**程序集：**Cyjb（在 Cyjb.dll 中）

## 语法 ##

	public ReadOnlyDictionary<TKey, TValue> (
		IDictionary<TKey, TValue> dict
	)


**参数**

*dict*  
&nbsp;&nbsp;类型：[System.Collections.Generic.IDictionary](http://msdn2.microsoft.com/zh-CN/library/s4ys34ea)<[TKey](https://github.com/CYJB/Cyjb/wiki/Cyjb.Collections.ObjectModel.ReadOnlyDictionary`2), [TValue](https://github.com/CYJB/Cyjb/wiki/Cyjb.Collections.ObjectModel.ReadOnlyDictionary`2)>  
&nbsp;&nbsp;由新的字典包装的字典。

## 异常 ##

 - [ArgumentNullException](http://msdn2.microsoft.com/zh-CN/library/27426hcy)
 : 
*dict* 为 ``null``。

## 请参见 ##

**参考**

 - [ReadOnlyDictionary&lt;TKey, TValue&gt; 重载](https://github.com/CYJB/Cyjb/wiki/Cyjb.Collections.ObjectModel.ReadOnlyDictionary`2..ctor)
 - [ReadOnlyDictionary&lt;TKey, TValue&gt; 类](https://github.com/CYJB/Cyjb/wiki/Cyjb.Collections.ObjectModel.ReadOnlyDictionary`2)
 - [Cyjb.Collections.ObjectModel 命名空间](https://github.com/CYJB/Cyjb/wiki/Cyjb.Collections.ObjectModel)

***
[Cyjb 类库](https://github.com/CYJB/Cyjb)文档，欢迎访问我的[博客](http://www.cnblogs.com/cyjb/)。
