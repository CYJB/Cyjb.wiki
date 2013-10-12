# RandomExt.NextUInt16 方法 (ushort, ushort) #

返回一个指定范围内的随机数。

**命名空间：** [Cyjb](https://github.com/CYJB/Cyjb/wiki/Cyjb)  
**程序集：**Cyjb（在 Cyjb.dll 中）

## 语法 ##

	public static ushort NextUInt16 (
		ushort minValue,
		ushort maxValue
	)


**参数**

*minValue*  
&nbsp;&nbsp;类型：[System.UInt16](http://msdn2.microsoft.com/zh-CN/library/s6eyk10z)  
&nbsp;&nbsp;返回的随机数的下界（随机数可取该下界值）。

*maxValue*  
&nbsp;&nbsp;类型：[System.UInt16](http://msdn2.microsoft.com/zh-CN/library/s6eyk10z)  
&nbsp;&nbsp;返回的随机数的上界（随机数不能取该上界值）。*maxValue* 必须大于或等于 *minValue*。

**返回值**  

&nbsp;&nbsp;类型：[System.UInt16](http://msdn2.microsoft.com/zh-CN/library/s6eyk10z)  
&nbsp;&nbsp;一个大于等于 *minValue* 且小于 *maxValue* 的 ``16`` 位无符号整数，即：返回的值范围包括 *minValue* 但不包括 *maxValue*。如果 *minValue* 等于 *maxValue*，则返回 *minValue*。

## 异常 ##

 - [ArgumentOutOfRangeException](http://msdn2.microsoft.com/zh-CN/library/8xt94y6e)
 : 
*minValue* 大于 *maxValue*。

## 请参见 ##

**参考**

 - [NextUInt16 重载](https://github.com/CYJB/Cyjb/wiki/Cyjb.RandomExt.NextUInt16)
 - [RandomExt 类](https://github.com/CYJB/Cyjb/wiki/Cyjb.RandomExt)
 - [Cyjb 命名空间](https://github.com/CYJB/Cyjb/wiki/Cyjb)

***
[Cyjb 类库](https://github.com/CYJB/Cyjb)文档，欢迎访问我的[博客](http://www.cnblogs.com/cyjb/)。
