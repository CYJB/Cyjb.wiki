# SimplyCacheNoSync&lt;TKey, TValue&gt;.GetOrAdd 方法  #

从缓存中获取与指定的键关联的对象，如果不存在则将对象添加到缓存中。

**命名空间：** [Cyjb.Utility](https://github.com/CYJB/Cyjb/wiki/Cyjb.Utility)

**程序集：**Cyjb（在 Cyjb.dll 中）

## 语法 ##

	public TValue GetOrAdd (
		TKey key,
		Func<TKey, TValue> valueFactory
	)


**参数**

*key*  
&nbsp;&nbsp;类型：**TKey**  
&nbsp;&nbsp;要获取的对象的键。

*valueFactory*  
&nbsp;&nbsp;类型：**System.Func&lt;TKey, TValue&gt;**  
&nbsp;&nbsp;用于为键生成对象的函数。

**返回值**

&nbsp;&nbsp;类型：**TValue**  
&nbsp;&nbsp;如果在缓存中找到该键，则为对应的对象；否则为 
*valueFactory* 返回的新对象。

## 异常 ##

 - **ArgumentNullException**
 : 
*key* 为 
``null``。

## 请参见 ##

 - [Cyjb.Utility.SimplyCacheNoSync&lt;TKey, TValue&gt; 类](https://github.com/CYJB/Cyjb/wiki/Cyjb.Utility.SimplyCacheNoSync`2)
 - [Cyjb.Utility 命名空间](https://github.com/CYJB/Cyjb/wiki/Cyjb.Utility)

***

[Cyjb 类库](https://github.com/CYJB/Cyjb)文档，欢迎访问我的[博客](http://www.cnblogs.com/cyjb/)。
