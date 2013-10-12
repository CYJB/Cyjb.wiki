# EnumExt.GetDescription 方法 #

返回指定枚举值的描述（通过 [DescriptionAttribute](http://msdn2.microsoft.com/zh-CN/library/xwb66ftt) 指定）。如果没有指定描述，则返回枚举常数的名称，没有找到枚举常数则返回枚举值。

**命名空间：** [Cyjb](https://github.com/CYJB/Cyjb/wiki/Cyjb)  
**程序集：**Cyjb（在 Cyjb.dll 中）

## 语法 ##

	public static string GetDescription (
		this Enum value
	)


**参数**

*value*  
&nbsp;&nbsp;类型：[System.Enum](http://msdn2.microsoft.com/zh-CN/library/1zt1ybx4)  
&nbsp;&nbsp;要获取描述的枚举值。

**返回值**  

&nbsp;&nbsp;类型：[System.String](http://msdn2.microsoft.com/zh-CN/library/s1wwdcbf)  
&nbsp;&nbsp;指定枚举值的描述。

## 请参见 ##

**参考**

 - [EnumExt 类](https://github.com/CYJB/Cyjb/wiki/Cyjb.EnumExt)
 - [Cyjb 命名空间](https://github.com/CYJB/Cyjb/wiki/Cyjb)

***
[Cyjb 类库](https://github.com/CYJB/Cyjb)文档，欢迎访问我的[博客](http://www.cnblogs.com/cyjb/)。
