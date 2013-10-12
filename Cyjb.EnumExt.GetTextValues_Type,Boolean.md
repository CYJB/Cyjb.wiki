# EnumExt.GetTextValues 方法 (Type, bool) #

检索指定枚举类型中常数文本和值的集合。

**命名空间：** [Cyjb](https://github.com/CYJB/Cyjb/wiki/Cyjb)  
**程序集：**Cyjb（在 Cyjb.dll 中）

## 语法 ##

	public static TextValuePairCollection GetTextValues (
		Type enumType,
		bool useDescription
	)


**参数**

*enumType*  
&nbsp;&nbsp;类型：[System.Type](http://msdn2.microsoft.com/zh-CN/library/42892f65)  
&nbsp;&nbsp;枚举类型。

*useDescription*  
&nbsp;&nbsp;类型：[System.Boolean](http://msdn2.microsoft.com/zh-CN/library/a28wyd50)  
&nbsp;&nbsp;是否读取枚举值的描述信息作为文本。

**返回值**  

&nbsp;&nbsp;类型：[Cyjb.TextValuePairCollection](https://github.com/CYJB/Cyjb/wiki/Cyjb.TextValuePairCollection)  
&nbsp;&nbsp;一个数组，其中包含 *enumType* 中实例的文本和值。该集合的元素按枚举阐述的二进制值排序。

## 异常 ##

 - [ArgumentException](http://msdn2.microsoft.com/zh-CN/library/3w1b3114)
 : 
*enumType* 不是 [Enum](http://msdn2.microsoft.com/zh-CN/library/1zt1ybx4)。

## 请参见 ##

**参考**

 - [GetTextValues 重载](https://github.com/CYJB/Cyjb/wiki/Cyjb.EnumExt.GetTextValues)
 - [EnumExt 类](https://github.com/CYJB/Cyjb/wiki/Cyjb.EnumExt)
 - [Cyjb 命名空间](https://github.com/CYJB/Cyjb/wiki/Cyjb)

***
[Cyjb 类库](https://github.com/CYJB/Cyjb)文档，欢迎访问我的[博客](http://www.cnblogs.com/cyjb/)。
