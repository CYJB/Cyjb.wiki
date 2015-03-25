# Convert 类 #

提供将一种类型转换为另一种类型的方法。

## 继承层次结构 ##

 - [System.Object](http://msdn2.microsoft.com/zh-CN/library/e5kfa45b)
 - &nbsp;&nbsp;[Cyjb.Convert](https://github.com/CYJB/Cyjb/wiki/Cyjb.Convert)

**命名空间：** [Cyjb](https://github.com/CYJB/Cyjb/wiki/Cyjb)  
**程序集：**Cyjb（在 Cyjb.dll 中）

## 语法 ##

	public static class Convert

**Convert** 类公开以下成员。

## 方法 ##

![公共方法](http://i.msdn.microsoft.com/dynimg/IC91302.gif)
![静态成员](http://i.msdn.microsoft.com/dynimg/IC130242.gif)
&nbsp; 
[AddConverter&lt;TInput, TOutput&gt;](https://github.com/CYJB/Cyjb/wiki/Cyjb.Convert.AddConverter)
&nbsp; 
添加将对象从 *TInput* 类型转换为 *TOutput* 类型的转换器。


![公共方法](http://i.msdn.microsoft.com/dynimg/IC91302.gif)
![静态成员](http://i.msdn.microsoft.com/dynimg/IC130242.gif)
&nbsp; 
[AddConverterProvider](https://github.com/CYJB/Cyjb/wiki/Cyjb.Convert.AddConverterProvider)
&nbsp; 
添加指定的类型转换器提供者。


![公共方法](http://i.msdn.microsoft.com/dynimg/IC91302.gif)
![静态成员](http://i.msdn.microsoft.com/dynimg/IC130242.gif)
&nbsp; 
[CanChangeType](https://github.com/CYJB/Cyjb/wiki/Cyjb.Convert.CanChangeType)
&nbsp; 
返回对象能否从 *inputType* 类型转换为 *outputType* 类型。


![公共方法](http://i.msdn.microsoft.com/dynimg/IC91302.gif)
![静态成员](http://i.msdn.microsoft.com/dynimg/IC130242.gif)
&nbsp; 
[ChangeType(object, Type)](https://github.com/CYJB/Cyjb/wiki/Cyjb.Convert.ChangeType_Object,Type)
&nbsp; 
返回指定类型的对象，其值等效于指定对象。


![公共方法](http://i.msdn.microsoft.com/dynimg/IC91302.gif)
![静态成员](http://i.msdn.microsoft.com/dynimg/IC130242.gif)
&nbsp; 
[ChangeType&lt;TOutput&gt;(object)](https://github.com/CYJB/Cyjb/wiki/Cyjb.Convert.ChangeType_Object)
&nbsp; 
返回指定类型的对象，其值等效于指定对象。


![公共方法](http://i.msdn.microsoft.com/dynimg/IC91302.gif)
![静态成员](http://i.msdn.microsoft.com/dynimg/IC130242.gif)
&nbsp; 
[ChangeType&lt;TInput, TOutput&gt;(TInput)](https://github.com/CYJB/Cyjb/wiki/Cyjb.Convert.ChangeType_TInput)
&nbsp; 
返回指定类型的对象，其值等效于指定对象。


![公共方法](http://i.msdn.microsoft.com/dynimg/IC91302.gif)
![静态成员](http://i.msdn.microsoft.com/dynimg/IC130242.gif)
&nbsp; 
[GetConverter(Type, Type)](https://github.com/CYJB/Cyjb/wiki/Cyjb.Convert.GetConverter_Type,Type)
&nbsp; 
获取将对象从 *inputType* 类型转换为 *outputType* 类型的转换器。


![公共方法](http://i.msdn.microsoft.com/dynimg/IC91302.gif)
![静态成员](http://i.msdn.microsoft.com/dynimg/IC130242.gif)
&nbsp; 
[GetConverter&lt;TInput, TOutput&gt;](https://github.com/CYJB/Cyjb/wiki/Cyjb.Convert.GetConverter_)
&nbsp; 
获取将对象从 *TInput* 类型转换为 *TOutput* 类型的转换器。


![公共方法](http://i.msdn.microsoft.com/dynimg/IC91302.gif)
![静态成员](http://i.msdn.microsoft.com/dynimg/IC130242.gif)
&nbsp; 
[GetConverterType](https://github.com/CYJB/Cyjb/wiki/Cyjb.Convert.GetConverterType)
&nbsp; 
返回具有指定输入和输出类型的 [Converter&lt;TInput, TOutput&gt;](http://msdn2.microsoft.com/zh-CN/library/kt456a2y) 类型。


![公共方法](http://i.msdn.microsoft.com/dynimg/IC91302.gif)
![静态成员](http://i.msdn.microsoft.com/dynimg/IC130242.gif)
&nbsp; 
[ToByte](https://github.com/CYJB/Cyjb/wiki/Cyjb.Convert.ToByte)
&nbsp; 
将指定基的数字的字符串表示形式转换为等效的 ``8`` 位无符号整数。


![公共方法](http://i.msdn.microsoft.com/dynimg/IC91302.gif)
![静态成员](http://i.msdn.microsoft.com/dynimg/IC130242.gif)
&nbsp; 
[ToInt16](https://github.com/CYJB/Cyjb/wiki/Cyjb.Convert.ToInt16)
&nbsp; 
将指定基的数字的字符串表示形式转换为等效的 ``16`` 位有符号整数。


![公共方法](http://i.msdn.microsoft.com/dynimg/IC91302.gif)
![静态成员](http://i.msdn.microsoft.com/dynimg/IC130242.gif)
&nbsp; 
[ToInt32](https://github.com/CYJB/Cyjb/wiki/Cyjb.Convert.ToInt32)
&nbsp; 
将指定基的数字的字符串表示形式转换为等效的 ``32`` 位有符号整数。


![公共方法](http://i.msdn.microsoft.com/dynimg/IC91302.gif)
![静态成员](http://i.msdn.microsoft.com/dynimg/IC130242.gif)
&nbsp; 
[ToInt64](https://github.com/CYJB/Cyjb/wiki/Cyjb.Convert.ToInt64)
&nbsp; 
将指定基的数字的字符串表示形式转换为等效的 ``64`` 位有符号整数。


![公共方法](http://i.msdn.microsoft.com/dynimg/IC91302.gif)
![静态成员](http://i.msdn.microsoft.com/dynimg/IC130242.gif)
&nbsp; 
[ToSByte](https://github.com/CYJB/Cyjb/wiki/Cyjb.Convert.ToSByte)
&nbsp; 
将指定基的数字的字符串表示形式转换为等效的 ``8`` 位有符号整数。


![公共方法](http://i.msdn.microsoft.com/dynimg/IC91302.gif)
![静态成员](http://i.msdn.microsoft.com/dynimg/IC130242.gif)
&nbsp; 
[ToString(byte, int)](https://github.com/CYJB/Cyjb/wiki/Cyjb.Convert.ToString_Byte,Int32)
&nbsp; 
将 ``8`` 位无符号整数的值转换为其指定基的等效字符串表示形式。


![公共方法](http://i.msdn.microsoft.com/dynimg/IC91302.gif)
![静态成员](http://i.msdn.microsoft.com/dynimg/IC130242.gif)
&nbsp; 
[ToString(short, int)](https://github.com/CYJB/Cyjb/wiki/Cyjb.Convert.ToString_Int16,Int32)
&nbsp; 
将 ``16`` 位有符号整数的值转换为其指定基的等效字符串表示形式。


![公共方法](http://i.msdn.microsoft.com/dynimg/IC91302.gif)
![静态成员](http://i.msdn.microsoft.com/dynimg/IC130242.gif)
&nbsp; 
[ToString(int, int)](https://github.com/CYJB/Cyjb/wiki/Cyjb.Convert.ToString_Int32,Int32)
&nbsp; 
将 ``32`` 位有符号整数的值转换为其指定基的等效字符串表示形式。


![公共方法](http://i.msdn.microsoft.com/dynimg/IC91302.gif)
![静态成员](http://i.msdn.microsoft.com/dynimg/IC130242.gif)
&nbsp; 
[ToString(long, int)](https://github.com/CYJB/Cyjb/wiki/Cyjb.Convert.ToString_Int64,Int32)
&nbsp; 
将 ``64`` 位有符号整数的值转换为其指定基的等效字符串表示形式。


![公共方法](http://i.msdn.microsoft.com/dynimg/IC91302.gif)
![静态成员](http://i.msdn.microsoft.com/dynimg/IC130242.gif)
&nbsp; 
[ToString(sbyte, int)](https://github.com/CYJB/Cyjb/wiki/Cyjb.Convert.ToString_SByte,Int32)
&nbsp; 
将 ``8`` 位有符号整数的值转换为其指定基的等效字符串表示形式。


![公共方法](http://i.msdn.microsoft.com/dynimg/IC91302.gif)
![静态成员](http://i.msdn.microsoft.com/dynimg/IC130242.gif)
&nbsp; 
[ToString(ushort, int)](https://github.com/CYJB/Cyjb/wiki/Cyjb.Convert.ToString_UInt16,Int32)
&nbsp; 
将 ``16`` 位无符号整数的值转换为其指定基的等效字符串表示形式。


![公共方法](http://i.msdn.microsoft.com/dynimg/IC91302.gif)
![静态成员](http://i.msdn.microsoft.com/dynimg/IC130242.gif)
&nbsp; 
[ToString(uint, int)](https://github.com/CYJB/Cyjb/wiki/Cyjb.Convert.ToString_UInt32,Int32)
&nbsp; 
将 ``32`` 位无符号整数的值转换为其指定基的等效字符串表示形式。


![公共方法](http://i.msdn.microsoft.com/dynimg/IC91302.gif)
![静态成员](http://i.msdn.microsoft.com/dynimg/IC130242.gif)
&nbsp; 
[ToString(ulong, int)](https://github.com/CYJB/Cyjb/wiki/Cyjb.Convert.ToString_UInt64,Int32)
&nbsp; 
将 ``64`` 位无符号整数的值转换为其指定基的等效字符串表示形式。


![公共方法](http://i.msdn.microsoft.com/dynimg/IC91302.gif)
![静态成员](http://i.msdn.microsoft.com/dynimg/IC130242.gif)
&nbsp; 
[ToUInt16](https://github.com/CYJB/Cyjb/wiki/Cyjb.Convert.ToUInt16)
&nbsp; 
将指定基的数字的字符串表示形式转换为等效的 ``16`` 位无符号整数。


![公共方法](http://i.msdn.microsoft.com/dynimg/IC91302.gif)
![静态成员](http://i.msdn.microsoft.com/dynimg/IC130242.gif)
&nbsp; 
[ToUInt32](https://github.com/CYJB/Cyjb/wiki/Cyjb.Convert.ToUInt32)
&nbsp; 
将指定基的数字的字符串表示形式转换为等效的 ``32`` 位无符号整数。


![公共方法](http://i.msdn.microsoft.com/dynimg/IC91302.gif)
![静态成员](http://i.msdn.microsoft.com/dynimg/IC130242.gif)
&nbsp; 
[ToUInt64](https://github.com/CYJB/Cyjb/wiki/Cyjb.Convert.ToUInt64)
&nbsp; 
将指定基的数字的字符串表示形式转换为等效的 ``64`` 位无符号整数。


## 备注 ##


支持预定义的隐式、显式类型转换，用户自定义类型转换（Implicit 和 Explicit 运算符），并可以通过 [AddConverter&lt;TInput, TOutput&gt;](https://github.com/CYJB/Cyjb/wiki/Cyjb.Convert.AddConverter) 和 [AddConverterProvider](https://github.com/CYJB/Cyjb/wiki/Cyjb.Convert.AddConverterProvider) 方法注入额外的类型转换方法。

默认添加了所有类型转换为字符串，和字符串转换为数字、布尔和日期/时间的额外方法。

所有数值类型转换，都会对溢出进行检查，如果数值不在范围内则会抛出异常。

explicit 和 implicit 方法缓存的键为 Cyjb.UserConversionCache，默认使用上限为 ``256`` 的 [LruCache&lt;TKey, TValue&gt;](https://github.com/CYJB/Cyjb/wiki/Cyjb.Utility.LruCache`2)。动态生成的类型转换方法缓存的键为 Cyjb.ConverterCache，默认使用无上限的 [SimplyCache&lt;TKey, TValue&gt;](https://github.com/CYJB/Cyjb/wiki/Cyjb.Utility.SimplyCache`2)。关于如何设置缓存，可以参见 [CacheFactory](https://github.com/CYJB/Cyjb/wiki/Cyjb.Utility.CacheFactory)。


## 请参见 ##

**参考**

 - [Cyjb 命名空间](https://github.com/CYJB/Cyjb/wiki/Cyjb)

***
[Cyjb 类库](https://github.com/CYJB/Cyjb)文档，欢迎访问我的[博客](http://www.cnblogs.com/cyjb/)。
