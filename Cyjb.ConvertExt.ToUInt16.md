# ConvertExt.ToUInt16 方法 #

将指定基的数字的字符串表示形式转换为等效的 ``16`` 位无符号整数。

**命名空间：** [Cyjb](https://github.com/CYJB/Cyjb/wiki/Cyjb)  
**程序集：**Cyjb（在 Cyjb.dll 中）

## 语法 ##

	public static ushort ToUInt16 (
		string value,
		int fromBase
	)


**参数**

*value*  
&nbsp;&nbsp;类型：[System.String](http://msdn2.microsoft.com/zh-CN/library/s1wwdcbf)  
&nbsp;&nbsp;包含要转换的数字的字符串，使用不区分大小写的字母表示大于 ``10`` 的数。

*fromBase*  
&nbsp;&nbsp;类型：[System.Int32](http://msdn2.microsoft.com/zh-CN/library/td2s409d)  
&nbsp;&nbsp;*value* 中数字的基数，它必须位于 ``2`` 到 ``36`` 之间。

**返回值**  

&nbsp;&nbsp;类型：[System.UInt16](http://msdn2.microsoft.com/zh-CN/library/s6eyk10z)  
&nbsp;&nbsp;与 *value* 中数字等效的 ``16`` 位无符号整数，如果 *value* 为 ``null``，则为 ``0``（零）。

## 异常 ##

 - [ArgumentException](http://msdn2.microsoft.com/zh-CN/library/3w1b3114)
 : 
*fromBase* 不是 ``2`` 到 ``36`` 之间的数字。
 - [ArgumentException](http://msdn2.microsoft.com/zh-CN/library/3w1b3114)
 : 
*value* 表示一个非 ``10`` 为基的有符号数，但前面带一个负号。
 - [FormatException](http://msdn2.microsoft.com/zh-CN/library/b5s9cs7s)
 : 
*value* 包含的一个字符不是 *fromBase* 指定的基中的有效数字。如果 *value* 中的第一个字符无效，异常消息则指示没有可转换的数字；否则，该消息将指示 *value* 包含无效的尾随字符。
 - [OverflowException](http://msdn2.microsoft.com/zh-CN/library/41ktf3wy)
 : 
*value* 表示小于 [MinValue](http://msdn2.microsoft.com/zh-CN/library/kbbwebb0) 或大于 [MaxValue](http://msdn2.microsoft.com/zh-CN/library/8e48bx97) 的数字。

## 请参见 ##

**参考**

 - [ConvertExt 类](https://github.com/CYJB/Cyjb/wiki/Cyjb.ConvertExt)
 - [Cyjb 命名空间](https://github.com/CYJB/Cyjb/wiki/Cyjb)

***
[Cyjb 类库](https://github.com/CYJB/Cyjb)文档，欢迎访问我的[博客](http://www.cnblogs.com/cyjb/)。
