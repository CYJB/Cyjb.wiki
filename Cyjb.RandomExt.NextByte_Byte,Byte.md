# RandomExt.NextByte 方法 (byte, byte) #

返回一个指定范围内的随机数。

**命名空间：** [Cyjb](https://github.com/CYJB/Cyjb/wiki/Cyjb)  
**程序集：**Cyjb（在 Cyjb.dll 中）

## 语法 ##

	public static byte NextByte (
		byte minValue,
		byte maxValue
	)


**参数**

*minValue*  
&nbsp;&nbsp;类型：[System.Byte](http://msdn2.microsoft.com/zh-CN/library/yyb1w04y)  
&nbsp;&nbsp;返回的随机数的下界（随机数可取该下界值）。

*maxValue*  
&nbsp;&nbsp;类型：[System.Byte](http://msdn2.microsoft.com/zh-CN/library/yyb1w04y)  
&nbsp;&nbsp;返回的随机数的上界（随机数不能取该上界值）。*maxValue* 必须大于或等于 *minValue*。

**返回值**  

&nbsp;&nbsp;类型：[System.Byte](http://msdn2.microsoft.com/zh-CN/library/yyb1w04y)  
&nbsp;&nbsp;一个大于等于 *minValue* 且小于 *maxValue* 的 ``8`` 位无符号整数，即：返回的值范围包括 *minValue* 但不包括 *maxValue*。如果 *minValue* 等于 *maxValue*，则返回 *minValue*。

## 异常 ##

 - [ArgumentOutOfRangeException](http://msdn2.microsoft.com/zh-CN/library/8xt94y6e)
 : 
*minValue* 大于 *maxValue*。

## 请参见 ##

**参考**

 - [NextByte 重载](https://github.com/CYJB/Cyjb/wiki/Cyjb.RandomExt.NextByte)
 - [RandomExt 类](https://github.com/CYJB/Cyjb/wiki/Cyjb.RandomExt)
 - [Cyjb 命名空间](https://github.com/CYJB/Cyjb/wiki/Cyjb)

***
[Cyjb 类库](https://github.com/CYJB/Cyjb)文档，欢迎访问我的[博客](http://www.cnblogs.com/cyjb/)。
