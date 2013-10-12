# RandomExt.NextUInt16 方法 (ushort) #

返回一个小于所指定最大值的非负随机数。

**命名空间：** [Cyjb](https://github.com/CYJB/Cyjb/wiki/Cyjb)  
**程序集：**Cyjb（在 Cyjb.dll 中）

## 语法 ##

	public static ushort NextUInt16 (
		ushort maxValue
	)


**参数**

*maxValue*  
&nbsp;&nbsp;类型：[System.UInt16](http://msdn2.microsoft.com/zh-CN/library/s6eyk10z)  
&nbsp;&nbsp;要生成的随机数的上限（随机数不能取该上限值）。*maxValue* 必须大于或等于零。

**返回值**  

&nbsp;&nbsp;类型：[System.UInt16](http://msdn2.microsoft.com/zh-CN/library/s6eyk10z)  
&nbsp;&nbsp;大于等于零且小于 *maxValue* 的 ``16`` 位无符号整数，即：返回值的范围通常包括零但不包括 *maxValue*。不过，如果 *maxValue* 等于零，则返回 *maxValue*。

## 请参见 ##

**参考**

 - [NextUInt16 重载](https://github.com/CYJB/Cyjb/wiki/Cyjb.RandomExt.NextUInt16)
 - [RandomExt 类](https://github.com/CYJB/Cyjb/wiki/Cyjb.RandomExt)
 - [Cyjb 命名空间](https://github.com/CYJB/Cyjb/wiki/Cyjb)

***
[Cyjb 类库](https://github.com/CYJB/Cyjb)文档，欢迎访问我的[博客](http://www.cnblogs.com/cyjb/)。
