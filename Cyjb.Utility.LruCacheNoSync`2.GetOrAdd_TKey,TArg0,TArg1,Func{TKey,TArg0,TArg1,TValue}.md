# LruCacheNoSync&lt;TKey, TValue&gt;.GetOrAdd&lt;TArg0, TArg1&gt; 方法 (TKey, TArg0, TArg1, Func&lt;TKey, TArg0, TArg1, TValue&gt;) #

从缓存中获取与指定的键关联的对象，如果不存在则将新对象添加到缓存中。

**命名空间：** [Cyjb.Utility](https://github.com/CYJB/Cyjb/wiki/Cyjb.Utility)  
**程序集：**Cyjb（在 Cyjb.dll 中）

## 语法 ##

	public TValue GetOrAdd<TArg0, TArg1> (
		TKey key,
		TArg0 arg0,
		TArg1 arg1,
		Func<TKey, TArg0, TArg1, TValue> valueFactory
	)


**类型参数**

TArg0 : 第一个参数的类型。

TArg1 : 第二个参数的类型。

**参数**

*key*  
&nbsp;&nbsp;类型：[TKey](https://github.com/CYJB/Cyjb/wiki/Cyjb.Utility.LruCacheNoSync`2)  
&nbsp;&nbsp;要获取的对象的键。

*arg0*  
&nbsp;&nbsp;类型：[TArg0](https://github.com/CYJB/Cyjb/wiki/Cyjb.Utility.LruCacheNoSync`2.GetOrAdd_TKey,TArg0,TArg1,Func{TKey,TArg0,TArg1,TValue})  
&nbsp;&nbsp;用于生成新对象的第一个参数。

*arg1*  
&nbsp;&nbsp;类型：[TArg1](https://github.com/CYJB/Cyjb/wiki/Cyjb.Utility.LruCacheNoSync`2.GetOrAdd_TKey,TArg0,TArg1,Func{TKey,TArg0,TArg1,TValue})  
&nbsp;&nbsp;用于生成新对象的第二个参数。

*valueFactory*  
&nbsp;&nbsp;类型：[System.Func](http://msdn2.microsoft.com/zh-CN/library/bb549430)<[TKey](https://github.com/CYJB/Cyjb/wiki/Cyjb.Utility.LruCacheNoSync`2), [TArg0](https://github.com/CYJB/Cyjb/wiki/Cyjb.Utility.LruCacheNoSync`2.GetOrAdd_TKey,TArg0,TArg1,Func{TKey,TArg0,TArg1,TValue}), [TArg1](https://github.com/CYJB/Cyjb/wiki/Cyjb.Utility.LruCacheNoSync`2.GetOrAdd_TKey,TArg0,TArg1,Func{TKey,TArg0,TArg1,TValue}), [TValue](https://github.com/CYJB/Cyjb/wiki/Cyjb.Utility.LruCacheNoSync`2)>  
&nbsp;&nbsp;用于根据键和参数生成新对象的函数。

**返回值**  

&nbsp;&nbsp;类型：[TValue](https://github.com/CYJB/Cyjb/wiki/Cyjb.Utility.LruCacheNoSync`2)  
&nbsp;&nbsp;如果在缓存中找到该键，则为对应的对象；否则为 *valueFactory* 返回的新对象。

## 异常 ##

 - [ArgumentNullException](http://msdn2.microsoft.com/zh-CN/library/27426hcy)
 : 
*key* 为 ``null``。
 - [ArgumentNullException](http://msdn2.microsoft.com/zh-CN/library/27426hcy)
 : 
*valueFactory* 为 ``null``。

## 请参见 ##

**参考**

 - [GetOrAdd 重载](https://github.com/CYJB/Cyjb/wiki/Cyjb.Utility.LruCacheNoSync`2.GetOrAdd)
 - [LruCacheNoSync&lt;TKey, TValue&gt; 类](https://github.com/CYJB/Cyjb/wiki/Cyjb.Utility.LruCacheNoSync`2)
 - [Cyjb.Utility 命名空间](https://github.com/CYJB/Cyjb/wiki/Cyjb.Utility)

***
[Cyjb 类库](https://github.com/CYJB/Cyjb)文档，欢迎访问我的[博客](http://www.cnblogs.com/cyjb/)。
