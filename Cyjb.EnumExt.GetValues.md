# EnumExt.GetValues&lt;TEnum&gt; 方法 #

检索指定枚举类型中常数值的数组。

**命名空间：** [Cyjb](https://github.com/CYJB/Cyjb/wiki/Cyjb)  
**程序集：**Cyjb（在 Cyjb.dll 中）

## 语法 ##

	public static TEnum[] GetValues<TEnum> ()


**类型参数**

TEnum : 要获取常数值的枚举类型。

**返回值**  

&nbsp;&nbsp;类型：[TEnum](https://github.com/CYJB/Cyjb/wiki/Cyjb.EnumExt.GetValues)[]  
&nbsp;&nbsp;一个数组，其中包含 *TEnum* 中实例的值。该数组的元素按枚举常数的二进制值排序。

## 异常 ##

 - [ArgumentException](http://msdn2.microsoft.com/zh-CN/library/3w1b3114)
 : 
*TEnum* 不是 [Enum](http://msdn2.microsoft.com/zh-CN/library/1zt1ybx4)。

## 请参见 ##

**参考**

 - [EnumExt 类](https://github.com/CYJB/Cyjb/wiki/Cyjb.EnumExt)
 - [Cyjb 命名空间](https://github.com/CYJB/Cyjb/wiki/Cyjb)

***
[Cyjb 类库](https://github.com/CYJB/Cyjb)文档，欢迎访问我的[博客](http://www.cnblogs.com/cyjb/)。
