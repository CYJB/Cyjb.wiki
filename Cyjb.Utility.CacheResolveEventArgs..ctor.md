# CacheResolveEventArgs(string, Type, Type, ConfigurationErrorsException) 构造函数 #

使用缓冲池的键、缓冲对象的类型和已发生的 **ConfigurationErrorsException** 初始化 [CacheResolveEventArgs](https://github.com/CYJB/Cyjb/wiki/Cyjb.Utility.CacheResolveEventArgs) 类的新实例。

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
&nbsp;&nbsp;类型：**System.String**  
&nbsp;&nbsp;缓冲池的键。  

*keyType*  
&nbsp;&nbsp;类型：**System.Type**  
&nbsp;&nbsp;缓冲对象的键的类型。  

*valueType*  
&nbsp;&nbsp;类型：**System.Type**  
&nbsp;&nbsp;缓冲对象的类型。  

*exception*  
&nbsp;&nbsp;类型：**System.Configuration.ConfigurationErrorsException**  
&nbsp;&nbsp;已发生的 **Exception**。  
