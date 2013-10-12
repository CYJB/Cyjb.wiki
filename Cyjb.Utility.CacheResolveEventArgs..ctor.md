# CacheResolveEventArgs 构造函数 (string, Type, Type, ConfigurationErrorsException) #

使用缓冲池的键、缓冲对象的类型和已发生的 [ConfigurationErrorsException](http://msdn2.microsoft.com/zh-CN/library/ms134182) 初始化 [CacheResolveEventArgs](https://github.com/CYJB/Cyjb/wiki/Cyjb.Utility.CacheResolveEventArgs) 类的新实例。

**命名空间：** [Cyjb.Utility](https://github.com/CYJB/Cyjb/wiki/Cyjb.Utility)  
**程序集：**Cyjb（在 Cyjb.dll 中）

## 语法 ##

	public CacheResolveEventArgs (
		string key,
		Type keyType,
		Type valueType,
		ConfigurationErrorsException exception
	)


**参数**

*key*  
&nbsp;&nbsp;类型：[System.String](http://msdn2.microsoft.com/zh-CN/library/s1wwdcbf)  
&nbsp;&nbsp;缓冲池的键。

*keyType*  
&nbsp;&nbsp;类型：[System.Type](http://msdn2.microsoft.com/zh-CN/library/42892f65)  
&nbsp;&nbsp;缓冲对象的键的类型。

*valueType*  
&nbsp;&nbsp;类型：[System.Type](http://msdn2.microsoft.com/zh-CN/library/42892f65)  
&nbsp;&nbsp;缓冲对象的类型。

*exception*  
&nbsp;&nbsp;类型：[System.Configuration.ConfigurationErrorsException](http://msdn2.microsoft.com/zh-CN/library/ms134182)  
&nbsp;&nbsp;已发生的 [Exception](http://msdn2.microsoft.com/zh-CN/library/c18k6c59)。

## 请参见 ##

**参考**

 - [CacheResolveEventArgs 类](https://github.com/CYJB/Cyjb/wiki/Cyjb.Utility.CacheResolveEventArgs)
 - [Cyjb.Utility 命名空间](https://github.com/CYJB/Cyjb/wiki/Cyjb.Utility)

***
[Cyjb 类库](https://github.com/CYJB/Cyjb)文档，欢迎访问我的[博客](http://www.cnblogs.com/cyjb/)。
