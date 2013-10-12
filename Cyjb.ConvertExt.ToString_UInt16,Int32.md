# ConvertExt.ToString 方法 (ushort, int) #

将 ``16`` 位无符号整数的值转换为其指定基的等效字符串表示形式。

**命名空间：** [Cyjb](https://github.com/CYJB/Cyjb/wiki/Cyjb)  
**程序集：**Cyjb（在 Cyjb.dll 中）

## 语法 ##

	public static string ToString (
		this ushort value,
		int toBase
	)


**参数**

*value*  
&nbsp;&nbsp;类型：[System.UInt16](http://msdn2.microsoft.com/zh-CN/library/s6eyk10z)  
&nbsp;&nbsp;要转换的 ``16`` 位无符号整数。

*toBase*  
&nbsp;&nbsp;类型：[System.Int32](http://msdn2.microsoft.com/zh-CN/library/td2s409d)  
&nbsp;&nbsp;返回值的基数，必须位于 ``2`` 到 ``36`` 之间。

**返回值**  

&nbsp;&nbsp;类型：[System.String](http://msdn2.microsoft.com/zh-CN/library/s1wwdcbf)  
&nbsp;&nbsp;以 *toBase* 为基的 *value* 的字符串表示形式。

## 异常 ##

 - [ArgumentException](http://msdn2.microsoft.com/zh-CN/library/3w1b3114)
 : 
*toBase* 不是 ``2`` 到 ``36`` 之间的数字。

## 请参见 ##

**参考**

 - [ToString 重载](https://github.com/CYJB/Cyjb/wiki/Cyjb.ConvertExt.ToString)
 - [ConvertExt 类](https://github.com/CYJB/Cyjb/wiki/Cyjb.ConvertExt)
 - [Cyjb 命名空间](https://github.com/CYJB/Cyjb/wiki/Cyjb)

***
[Cyjb 类库](https://github.com/CYJB/Cyjb)文档，欢迎访问我的[博客](http://www.cnblogs.com/cyjb/)。
