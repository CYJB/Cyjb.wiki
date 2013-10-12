# CacheFactory.CreateCache&lt;TKey, TValue&gt; 方法 #

返回与指定的键关联的缓冲池。如果配置信息不存在，则返回 ``null``。如果配置文件出现错误，同样返回 ``null``，这时候会发生 [CacheResolve](https://github.com/CYJB/Cyjb/wiki/Cyjb.Utility.CacheFactory.CacheResolve) 事件。

**命名空间：** [Cyjb.Utility](https://github.com/CYJB/Cyjb/wiki/Cyjb.Utility)  
**程序集：**Cyjb（在 Cyjb.dll 中）

## 语法 ##

	public static ICache<TKey, TValue> CreateCache<TKey, TValue> (
		string key
	)


**类型参数**

TKey : 缓冲对象的键的类型。

TValue : 缓冲对象的类型。

**参数**

*key*  
&nbsp;&nbsp;类型：[System.String](http://msdn2.microsoft.com/zh-CN/library/s1wwdcbf)  
&nbsp;&nbsp;要获取的缓冲池的键。

**返回值**  

&nbsp;&nbsp;类型：[Cyjb.Utility.ICache](https://github.com/CYJB/Cyjb/wiki/Cyjb.Utility.ICache`2)<[TKey](https://github.com/CYJB/Cyjb/wiki/Cyjb.Utility.CacheFactory.CreateCache), [TValue](https://github.com/CYJB/Cyjb/wiki/Cyjb.Utility.CacheFactory.CreateCache)>  
&nbsp;&nbsp;与指定的键关联的缓冲池。如果配置不存在或非法，则返回 ``null``。

## 异常 ##

 - [ConfigurationErrorsException](http://msdn2.microsoft.com/zh-CN/library/ms134182)
 : 
配置文件错误。

## 请参见 ##

**参考**

 - [CacheFactory 类](https://github.com/CYJB/Cyjb/wiki/Cyjb.Utility.CacheFactory)
 - [Cyjb.Utility 命名空间](https://github.com/CYJB/Cyjb/wiki/Cyjb.Utility)

***
[Cyjb 类库](https://github.com/CYJB/Cyjb)文档，欢迎访问我的[博客](http://www.cnblogs.com/cyjb/)。
