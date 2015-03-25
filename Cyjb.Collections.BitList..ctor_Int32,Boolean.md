# BitList 构造函数 (int, bool) #

初始化 [BitList](https://github.com/CYJB/Cyjb/wiki/Cyjb.Collections.BitList) 类的新实例，该实例包含指定数目的位值，并设定为指定的初始值。

**命名空间：** [Cyjb.Collections](https://github.com/CYJB/Cyjb/wiki/Cyjb.Collections)  
**程序集：**Cyjb（在 Cyjb.dll 中）

## 语法 ##

	public BitList (
		int length,
		bool defaultValue
	)


**参数**

*length*  
&nbsp;&nbsp;类型：[System.Int32](http://msdn2.microsoft.com/zh-CN/library/td2s409d)  
&nbsp;&nbsp;新 [BitList](https://github.com/CYJB/Cyjb/wiki/Cyjb.Collections.BitList) 中的位值数目。

*defaultValue*  
&nbsp;&nbsp;类型：[System.Boolean](http://msdn2.microsoft.com/zh-CN/library/a28wyd50)  
&nbsp;&nbsp;要分配给每个位值的布尔值。

## 异常 ##

 - [ArgumentOutOfRangeException](http://msdn2.microsoft.com/zh-CN/library/8xt94y6e)
 : 
*length* 小于 ``0``。

## 请参见 ##

**参考**

 - [BitList 重载](https://github.com/CYJB/Cyjb/wiki/Cyjb.Collections.BitList..ctor)
 - [BitList 类](https://github.com/CYJB/Cyjb/wiki/Cyjb.Collections.BitList)
 - [Cyjb.Collections 命名空间](https://github.com/CYJB/Cyjb/wiki/Cyjb.Collections)

***
[Cyjb 类库](https://github.com/CYJB/Cyjb)文档，欢迎访问我的[博客](http://www.cnblogs.com/cyjb/)。
