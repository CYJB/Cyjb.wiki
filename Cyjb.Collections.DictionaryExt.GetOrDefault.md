# DictionaryExt.GetOrDefault&lt;TKey, TValue&gt; 方法 #

获取与指定的键相关联的值。

**命名空间：** [Cyjb.Collections](https://github.com/CYJB/Cyjb/wiki/Cyjb.Collections)  
**程序集：**Cyjb（在 Cyjb.dll 中）

## 语法 ##

	public static TValue GetOrDefault<TKey, TValue> (
		this IDictionary<TKey, TValue> dict,
		TKey key
	)


**类型参数**

TKey : 字典中键的类型。

TValue : 字典中值的类型。

**参数**

*dict*  
&nbsp;&nbsp;类型：[System.Collections.Generic.IDictionary](http://msdn2.microsoft.com/zh-CN/library/s4ys34ea)<[TKey](https://github.com/CYJB/Cyjb/wiki/Cyjb.Collections.DictionaryExt.GetOrDefault), [TValue](https://github.com/CYJB/Cyjb/wiki/Cyjb.Collections.DictionaryExt.GetOrDefault)>  
&nbsp;&nbsp;要获取值的字典。

*key*  
&nbsp;&nbsp;类型：[TKey](https://github.com/CYJB/Cyjb/wiki/Cyjb.Collections.DictionaryExt.GetOrDefault)  
&nbsp;&nbsp;要获取其值的键。

**返回值**  

&nbsp;&nbsp;类型：[TValue](https://github.com/CYJB/Cyjb/wiki/Cyjb.Collections.DictionaryExt.GetOrDefault)  
&nbsp;&nbsp;当此方法返回时，如果找到指定键，则返回与该键相关联的值；否则，将返回 *TValue* 类型的默认值。

## 异常 ##

 - [ArgumentNullException](http://msdn2.microsoft.com/zh-CN/library/27426hcy)
 : 
*dict* 为 ``null``。

## 请参见 ##

**参考**

 - [DictionaryExt 类](https://github.com/CYJB/Cyjb/wiki/Cyjb.Collections.DictionaryExt)
 - [Cyjb.Collections 命名空间](https://github.com/CYJB/Cyjb/wiki/Cyjb.Collections)

***
[Cyjb 类库](https://github.com/CYJB/Cyjb)文档，欢迎访问我的[博客](http://www.cnblogs.com/cyjb/)。
