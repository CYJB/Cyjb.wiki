# EnumExt.GetTextValues&lt;TEnum&gt; 方法 (bool) #

检索指定枚举类型中常数文本和值的集合。

**命名空间：** [Cyjb](https://github.com/CYJB/Cyjb/wiki/Cyjb)  
**程序集：**Cyjb（在 Cyjb.dll 中）

## 语法 ##

	public static TextValuePairCollection<TEnum> GetTextValues<TEnum> (
		bool useDescription
	)


**类型参数**

TEnum : 要获取常数文本和值的枚举类型。

**参数**

*useDescription*  
&nbsp;&nbsp;类型：[System.Boolean](http://msdn2.microsoft.com/zh-CN/library/a28wyd50)  
&nbsp;&nbsp;是否读取枚举值的描述信息作为文本。

**返回值**  

&nbsp;&nbsp;类型：[Cyjb.TextValuePairCollection](https://github.com/CYJB/Cyjb/wiki/Cyjb.TextValuePairCollection`1)<[TEnum](https://github.com/CYJB/Cyjb/wiki/Cyjb.EnumExt.GetTextValues_Boolean)>  
&nbsp;&nbsp;一个数组，其中包含 *TEnum* 中实例的文本和值。该集合的元素按枚举阐述的二进制值排序。

## 异常 ##

 - [ArgumentException](http://msdn2.microsoft.com/zh-CN/library/3w1b3114)
 : 
*TEnum* 不是 [Enum](http://msdn2.microsoft.com/zh-CN/library/1zt1ybx4)。

## 请参见 ##

**参考**

 - [GetTextValues 重载](https://github.com/CYJB/Cyjb/wiki/Cyjb.EnumExt.GetTextValues)
 - [EnumExt 类](https://github.com/CYJB/Cyjb/wiki/Cyjb.EnumExt)
 - [Cyjb 命名空间](https://github.com/CYJB/Cyjb/wiki/Cyjb)

***
[Cyjb 类库](https://github.com/CYJB/Cyjb)文档，欢迎访问我的[博客](http://www.cnblogs.com/cyjb/)。
