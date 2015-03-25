# MethodArgumentsOption 枚举 #

方法实参的选项。

**命名空间：** [Cyjb.Reflection](https://github.com/CYJB/Cyjb/wiki/Cyjb.Reflection)  
**程序集：**Cyjb（在 Cyjb.dll 中）

## 语法 ##

	[Flags]
	public enum MethodArgumentsOption

## 成员 ##

 - None
&nbsp;
无任何选项。
 - ContainsInstance
&nbsp;
方法的第一个实参表示方法实例。
 - OptionalParamBinding
&nbsp;
对可选参数进行绑定。
 - Explicit
&nbsp;
类型检查时，使用显式类型转换，而不是默认的隐式类型转换。
 - ConvertRefType
&nbsp;
允许对按引用传递的类型进行类型转换。
 - OptionalAndExplicit
&nbsp;
对可选参数进行绑定，且使用显式类型转换。

## 请参见 ##

**参考**

 - [Cyjb.Reflection 命名空间](https://github.com/CYJB/Cyjb/wiki/Cyjb.Reflection)

***
[Cyjb 类库](https://github.com/CYJB/Cyjb)文档，欢迎访问我的[博客](http://www.cnblogs.com/cyjb/)。
