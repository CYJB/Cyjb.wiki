# TypeExt 类 #

提供 [Type](http://msdn2.microsoft.com/zh-CN/library/42892f65) 类的扩展方法。

## 继承层次结构 ##

 - [System.Object](http://msdn2.microsoft.com/zh-CN/library/e5kfa45b)
 - &nbsp;&nbsp;[Cyjb.Reflection.TypeExt](https://github.com/CYJB/Cyjb/wiki/Cyjb.Reflection.TypeExt)

**命名空间：** [Cyjb.Reflection](https://github.com/CYJB/Cyjb/wiki/Cyjb.Reflection)  
**程序集：**Cyjb（在 Cyjb.dll 中）

## 语法 ##

	public static class TypeExt

**TypeExt** 类公开以下成员。

## 方法 ##

![公共方法](http://i.msdn.microsoft.com/dynimg/IC91302.gif)
![静态成员](http://i.msdn.microsoft.com/dynimg/IC130242.gif)
&nbsp; 
[CloseDefinitionFrom](https://github.com/CYJB/Cyjb/wiki/Cyjb.Reflection.TypeExt.CloseDefinitionFrom)
&nbsp; 
沿着指定 [Type](http://msdn2.microsoft.com/zh-CN/library/42892f65) 的继承链向上查找，直到找到当前泛型类型定义的封闭构造类型。


![公共方法](http://i.msdn.microsoft.com/dynimg/IC91302.gif)
![静态成员](http://i.msdn.microsoft.com/dynimg/IC130242.gif)
&nbsp; 
[FullName](https://github.com/CYJB/Cyjb/wiki/Cyjb.Reflection.TypeExt.FullName)
&nbsp; 
获取 [Type](http://msdn2.microsoft.com/zh-CN/library/42892f65) 的完全限定名，包括 [Type](http://msdn2.microsoft.com/zh-CN/library/42892f65) 的命名空间，但不包括程序集。


![公共方法](http://i.msdn.microsoft.com/dynimg/IC91302.gif)
![静态成员](http://i.msdn.microsoft.com/dynimg/IC130242.gif)
&nbsp; 
[GetEncompassedType](https://github.com/CYJB/Cyjb/wiki/Cyjb.Reflection.TypeExt.GetEncompassedType)
&nbsp; 
返回 *types* 中能够被其它所有类型包含的类型（可以隐式转换为其它所有类型）。


![公共方法](http://i.msdn.microsoft.com/dynimg/IC91302.gif)
![静态成员](http://i.msdn.microsoft.com/dynimg/IC130242.gif)
&nbsp; 
[GetEncompassingType](https://github.com/CYJB/Cyjb/wiki/Cyjb.Reflection.TypeExt.GetEncompassingType)
&nbsp; 
返回 *types* 中能够包含其它所有类型的类型（可以从其它所有类型隐式转换而来）。


![公共方法](http://i.msdn.microsoft.com/dynimg/IC91302.gif)
![静态成员](http://i.msdn.microsoft.com/dynimg/IC130242.gif)
&nbsp; 
[GetNonNullableType](https://github.com/CYJB/Cyjb/wiki/Cyjb.Reflection.TypeExt.GetNonNullableType)
&nbsp; 
返回与当前 [Type](http://msdn2.microsoft.com/zh-CN/library/42892f65) 对应的非可空类型。


![公共方法](http://i.msdn.microsoft.com/dynimg/IC91302.gif)
![静态成员](http://i.msdn.microsoft.com/dynimg/IC130242.gif)
&nbsp; 
[IsConvertFrom](https://github.com/CYJB/Cyjb/wiki/Cyjb.Reflection.TypeExt.IsConvertFrom)
&nbsp; 
确定当前 [Type](http://msdn2.microsoft.com/zh-CN/library/42892f65) 的实例是否可以从 *fromType* 的实例类型转换得到。这里仅考虑预定义的类型转换，不考虑由 ``implicit`` 运算符和 ``explicit`` 运算符指定的转换。


![公共方法](http://i.msdn.microsoft.com/dynimg/IC91302.gif)
![静态成员](http://i.msdn.microsoft.com/dynimg/IC130242.gif)
&nbsp; 
[IsDelegate](https://github.com/CYJB/Cyjb/wiki/Cyjb.Reflection.TypeExt.IsDelegate)
&nbsp; 
检查当前 [Type](http://msdn2.microsoft.com/zh-CN/library/42892f65) 是否表示委托。


![公共方法](http://i.msdn.microsoft.com/dynimg/IC91302.gif)
![静态成员](http://i.msdn.microsoft.com/dynimg/IC130242.gif)
&nbsp; 
[IsExplicitFrom](https://github.com/CYJB/Cyjb/wiki/Cyjb.Reflection.TypeExt.IsExplicitFrom)
&nbsp; 
确定当前 [Type](http://msdn2.microsoft.com/zh-CN/library/42892f65) 的实例是否可以从 *fromType* 的实例显式类型转换得到。这里仅考虑预定义的显式类型转换，不考虑由 ``implicit`` 运算符和 ``explicit`` 运算符指定的转换。


![公共方法](http://i.msdn.microsoft.com/dynimg/IC91302.gif)
![静态成员](http://i.msdn.microsoft.com/dynimg/IC130242.gif)
&nbsp; 
[IsImplicitFrom](https://github.com/CYJB/Cyjb/wiki/Cyjb.Reflection.TypeExt.IsImplicitFrom)
&nbsp; 
确定当前 [Type](http://msdn2.microsoft.com/zh-CN/library/42892f65) 的实例是否可以从 *fromType* 的实例隐式类型转换得到。这里仅考虑预定义的隐式类型转换，不考虑由 ``implicit`` 运算符指定的转换。


![公共方法](http://i.msdn.microsoft.com/dynimg/IC91302.gif)
![静态成员](http://i.msdn.microsoft.com/dynimg/IC130242.gif)
&nbsp; 
[IsNullable](https://github.com/CYJB/Cyjb/wiki/Cyjb.Reflection.TypeExt.IsNullable)
&nbsp; 
确定当前 [Type](http://msdn2.microsoft.com/zh-CN/library/42892f65) 是否是可空类型。


![公共方法](http://i.msdn.microsoft.com/dynimg/IC91302.gif)
![静态成员](http://i.msdn.microsoft.com/dynimg/IC130242.gif)
&nbsp; 
[IsNumeric(Type)](https://github.com/CYJB/Cyjb/wiki/Cyjb.Reflection.TypeExt.IsNumeric_Type)
&nbsp; 
返回当前 [Type](http://msdn2.microsoft.com/zh-CN/library/42892f65) 是否表示数字类型。


![公共方法](http://i.msdn.microsoft.com/dynimg/IC91302.gif)
![静态成员](http://i.msdn.microsoft.com/dynimg/IC130242.gif)
&nbsp; 
[IsNumeric(TypeCode)](https://github.com/CYJB/Cyjb/wiki/Cyjb.Reflection.TypeExt.IsNumeric_TypeCode)
&nbsp; 
返回当前 [TypeCode](http://msdn2.microsoft.com/zh-CN/library/9z1bfk9y) 是否表示数字类型。


![公共方法](http://i.msdn.microsoft.com/dynimg/IC91302.gif)
![静态成员](http://i.msdn.microsoft.com/dynimg/IC130242.gif)
&nbsp; 
[IsSigned(Type)](https://github.com/CYJB/Cyjb/wiki/Cyjb.Reflection.TypeExt.IsSigned_Type)
&nbsp; 
返回当前 [Type](http://msdn2.microsoft.com/zh-CN/library/42892f65) 是否表示有符号整数类型。


![公共方法](http://i.msdn.microsoft.com/dynimg/IC91302.gif)
![静态成员](http://i.msdn.microsoft.com/dynimg/IC130242.gif)
&nbsp; 
[IsSigned(TypeCode)](https://github.com/CYJB/Cyjb/wiki/Cyjb.Reflection.TypeExt.IsSigned_TypeCode)
&nbsp; 
返回当前 [TypeCode](http://msdn2.microsoft.com/zh-CN/library/9z1bfk9y) 是否表示有符号整数类型。


![公共方法](http://i.msdn.microsoft.com/dynimg/IC91302.gif)
![静态成员](http://i.msdn.microsoft.com/dynimg/IC130242.gif)
&nbsp; 
[IsUnsigned(Type)](https://github.com/CYJB/Cyjb/wiki/Cyjb.Reflection.TypeExt.IsUnsigned_Type)
&nbsp; 
返回当前 [Type](http://msdn2.microsoft.com/zh-CN/library/42892f65) 是否表示无符号整数类型。


![公共方法](http://i.msdn.microsoft.com/dynimg/IC91302.gif)
![静态成员](http://i.msdn.microsoft.com/dynimg/IC130242.gif)
&nbsp; 
[IsUnsigned(TypeCode)](https://github.com/CYJB/Cyjb/wiki/Cyjb.Reflection.TypeExt.IsUnsigned_TypeCode)
&nbsp; 
返回当前 [TypeCode](http://msdn2.microsoft.com/zh-CN/library/9z1bfk9y) 是否表示无符号整数类型。


![公共方法](http://i.msdn.microsoft.com/dynimg/IC91302.gif)
![静态成员](http://i.msdn.microsoft.com/dynimg/IC130242.gif)
&nbsp; 
[UniqueCloseDefinitionFrom](https://github.com/CYJB/Cyjb/wiki/Cyjb.Reflection.TypeExt.UniqueCloseDefinitionFrom)
&nbsp; 
沿着指定 [Type](http://msdn2.microsoft.com/zh-CN/library/42892f65) 的继承链向上查找，直到找到当前泛型类型定义的封闭构造类型。


## 请参见 ##

**参考**

 - [Cyjb.Reflection 命名空间](https://github.com/CYJB/Cyjb/wiki/Cyjb.Reflection)

***
[Cyjb 类库](https://github.com/CYJB/Cyjb)文档，欢迎访问我的[博客](http://www.cnblogs.com/cyjb/)。
