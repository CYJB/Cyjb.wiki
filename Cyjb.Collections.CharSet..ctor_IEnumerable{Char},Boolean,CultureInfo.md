# CharSet 构造函数 (IEnumerable&lt;Char&gt;, bool, CultureInfo) #

使用指定的是否区分大小写和区域信息初始化 [CharSet](https://github.com/CYJB/Cyjb/wiki/Cyjb.Collections.CharSet) 类的新实例，该实例包含从指定的集合复制的元素。

**命名空间：** [Cyjb.Collections](https://github.com/CYJB/Cyjb/wiki/Cyjb.Collections)  
**程序集：**Cyjb（在 Cyjb.dll 中）

## 语法 ##

	public CharSet (
		IEnumerable<Char> collection,
		bool ignoreCase,
		CultureInfo culture
	)


**参数**

*collection*  
&nbsp;&nbsp;类型：[System.Collections.Generic.IEnumerable](http://msdn2.microsoft.com/zh-CN/library/9eekhta0)<[Char](http://msdn2.microsoft.com/zh-CN/library/k493b04s)>  
&nbsp;&nbsp;其元素被复制到新集中的集合。

*ignoreCase*  
&nbsp;&nbsp;类型：[System.Boolean](http://msdn2.microsoft.com/zh-CN/library/a28wyd50)  
&nbsp;&nbsp;是否不区分字符的大小写。

*culture*  
&nbsp;&nbsp;类型：[System.Globalization.CultureInfo](http://msdn2.microsoft.com/zh-CN/library/kx54z3k7)  
&nbsp;&nbsp;不区分字符大小写时使用的区域信息。

## 异常 ##

 - [ArgumentNullException](http://msdn2.microsoft.com/zh-CN/library/27426hcy)
 : 
*collection* 为 ``null``。

## 请参见 ##

**参考**

 - [CharSet 重载](https://github.com/CYJB/Cyjb/wiki/Cyjb.Collections.CharSet..ctor)
 - [CharSet 类](https://github.com/CYJB/Cyjb/wiki/Cyjb.Collections.CharSet)
 - [Cyjb.Collections 命名空间](https://github.com/CYJB/Cyjb/wiki/Cyjb.Collections)

***
[Cyjb 类库](https://github.com/CYJB/Cyjb)文档，欢迎访问我的[博客](http://www.cnblogs.com/cyjb/)。
