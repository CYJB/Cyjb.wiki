# ILExt 类 #

提供提交 IL 指令的扩展方法。

## 继承层次结构 ##

 - [System.Object](http://msdn2.microsoft.com/zh-CN/library/e5kfa45b)
 - &nbsp;&nbsp;[Cyjb.Reflection.ILExt](https://github.com/CYJB/Cyjb/wiki/Cyjb.Reflection.ILExt)

**命名空间：** [Cyjb.Reflection](https://github.com/CYJB/Cyjb/wiki/Cyjb.Reflection)  
**程序集：**Cyjb（在 Cyjb.dll 中）

## 语法 ##

	public static class ILExt

**ILExt** 类公开以下成员。

## 方法 ##

![公共方法](http://i.msdn.microsoft.com/dynimg/IC91302.gif)
![静态成员](http://i.msdn.microsoft.com/dynimg/IC130242.gif)
&nbsp; 
[CanEmitConstant(object)](https://github.com/CYJB/Cyjb/wiki/Cyjb.Reflection.ILExt.CanEmitConstant_Object)
&nbsp; 
获取指定的常量能否写入到 IL 中。


![公共方法](http://i.msdn.microsoft.com/dynimg/IC91302.gif)
![静态成员](http://i.msdn.microsoft.com/dynimg/IC130242.gif)
&nbsp; 
[CanEmitConstant(object, Type)](https://github.com/CYJB/Cyjb/wiki/Cyjb.Reflection.ILExt.CanEmitConstant_Object,Type)
&nbsp; 
获取指定的常量能否写入到 IL 中。


![公共方法](http://i.msdn.microsoft.com/dynimg/IC91302.gif)
![静态成员](http://i.msdn.microsoft.com/dynimg/IC130242.gif)
&nbsp; 
[Emit](https://github.com/CYJB/Cyjb/wiki/Cyjb.Reflection.ILExt.Emit)
&nbsp; 
将指定的方法或构造函数的指定指令和元数据标记放到 Microsoft 中间语言 (MSIL) 指令流上。


![公共方法](http://i.msdn.microsoft.com/dynimg/IC91302.gif)
![静态成员](http://i.msdn.microsoft.com/dynimg/IC130242.gif)
&nbsp; 
[EmitCall(ILGenerator, Type, MethodInfo)](https://github.com/CYJB/Cyjb/wiki/Cyjb.Reflection.ILExt.EmitCall_ILGenerator,Type,MethodInfo)
&nbsp; 
调用指定的方法（自动决定 call/callvirt）。


![公共方法](http://i.msdn.microsoft.com/dynimg/IC91302.gif)
![静态成员](http://i.msdn.microsoft.com/dynimg/IC130242.gif)
&nbsp; 
[EmitCall(ILGenerator, Type, MethodInfo, bool)](https://github.com/CYJB/Cyjb/wiki/Cyjb.Reflection.ILExt.EmitCall_ILGenerator,Type,MethodInfo,Boolean)
&nbsp; 
调用指定的方法（自动决定 call/callvirt）。


![公共方法](http://i.msdn.microsoft.com/dynimg/IC91302.gif)
![静态成员](http://i.msdn.microsoft.com/dynimg/IC130242.gif)
&nbsp; 
[EmitCall(ILGenerator, Type, MethodInfo, bool, Type[])](https://github.com/CYJB/Cyjb/wiki/Cyjb.Reflection.ILExt.EmitCall_ILGenerator,Type,MethodInfo,Boolean,Type[])
&nbsp; 
调用指定的方法（自动决定 call/callvirt）。


![公共方法](http://i.msdn.microsoft.com/dynimg/IC91302.gif)
![静态成员](http://i.msdn.microsoft.com/dynimg/IC130242.gif)
&nbsp; 
[EmitCall(ILGenerator, Type, MethodInfo, Type[])](https://github.com/CYJB/Cyjb/wiki/Cyjb.Reflection.ILExt.EmitCall_ILGenerator,Type,MethodInfo,Type[])
&nbsp; 
调用指定的方法（自动决定 call/callvirt）。


![公共方法](http://i.msdn.microsoft.com/dynimg/IC91302.gif)
![静态成员](http://i.msdn.microsoft.com/dynimg/IC130242.gif)
&nbsp; 
[EmitCall(ILGenerator, MethodInfo)](https://github.com/CYJB/Cyjb/wiki/Cyjb.Reflection.ILExt.EmitCall_ILGenerator,MethodInfo)
&nbsp; 
调用指定的方法（call）。


![公共方法](http://i.msdn.microsoft.com/dynimg/IC91302.gif)
![静态成员](http://i.msdn.microsoft.com/dynimg/IC130242.gif)
&nbsp; 
[EmitCall(ILGenerator, MethodInfo, bool)](https://github.com/CYJB/Cyjb/wiki/Cyjb.Reflection.ILExt.EmitCall_ILGenerator,MethodInfo,Boolean)
&nbsp; 
调用指定的方法（call）。


![公共方法](http://i.msdn.microsoft.com/dynimg/IC91302.gif)
![静态成员](http://i.msdn.microsoft.com/dynimg/IC130242.gif)
&nbsp; 
[EmitCall(ILGenerator, MethodInfo, bool, Type[])](https://github.com/CYJB/Cyjb/wiki/Cyjb.Reflection.ILExt.EmitCall_ILGenerator,MethodInfo,Boolean,Type[])
&nbsp; 
调用指定的方法（call）。


![公共方法](http://i.msdn.microsoft.com/dynimg/IC91302.gif)
![静态成员](http://i.msdn.microsoft.com/dynimg/IC130242.gif)
&nbsp; 
[EmitCall(ILGenerator, MethodInfo, Type[])](https://github.com/CYJB/Cyjb/wiki/Cyjb.Reflection.ILExt.EmitCall_ILGenerator,MethodInfo,Type[])
&nbsp; 
调用指定的方法（call）。


![公共方法](http://i.msdn.microsoft.com/dynimg/IC91302.gif)
![静态成员](http://i.msdn.microsoft.com/dynimg/IC130242.gif)
&nbsp; 
[EmitConstant(ILGenerator, object)](https://github.com/CYJB/Cyjb/wiki/Cyjb.Reflection.ILExt.EmitConstant_ILGenerator,Object)
&nbsp; 
将指定的常量写入 IL 中。一些常量（如自定义类）不能写入到 IL 中，此时需要使用闭包来实现。


![公共方法](http://i.msdn.microsoft.com/dynimg/IC91302.gif)
![静态成员](http://i.msdn.microsoft.com/dynimg/IC130242.gif)
&nbsp; 
[EmitConstant(ILGenerator, object, Type)](https://github.com/CYJB/Cyjb/wiki/Cyjb.Reflection.ILExt.EmitConstant_ILGenerator,Object,Type)
&nbsp; 
将指定的常量写入 IL 中。一些常量（如自定义类）不能写入到 IL 中，此时需要使用闭包来实现。


![公共方法](http://i.msdn.microsoft.com/dynimg/IC91302.gif)
![静态成员](http://i.msdn.microsoft.com/dynimg/IC130242.gif)
&nbsp; 
[EmitConstant(ILGenerator, string)](https://github.com/CYJB/Cyjb/wiki/Cyjb.Reflection.ILExt.EmitConstant_ILGenerator,String)
&nbsp; 
写入指定的 [String](http://msdn2.microsoft.com/zh-CN/library/s1wwdcbf) 常量。


![公共方法](http://i.msdn.microsoft.com/dynimg/IC91302.gif)
![静态成员](http://i.msdn.microsoft.com/dynimg/IC130242.gif)
&nbsp; 
[EmitConstant(ILGenerator, bool)](https://github.com/CYJB/Cyjb/wiki/Cyjb.Reflection.ILExt.EmitConstant_ILGenerator,Boolean)
&nbsp; 
写入指定的 [Boolean](http://msdn2.microsoft.com/zh-CN/library/a28wyd50) 常量。


![公共方法](http://i.msdn.microsoft.com/dynimg/IC91302.gif)
![静态成员](http://i.msdn.microsoft.com/dynimg/IC130242.gif)
&nbsp; 
[EmitConstant(ILGenerator, byte)](https://github.com/CYJB/Cyjb/wiki/Cyjb.Reflection.ILExt.EmitConstant_ILGenerator,Byte)
&nbsp; 
写入指定的 [Byte](http://msdn2.microsoft.com/zh-CN/library/yyb1w04y) 常量。


![公共方法](http://i.msdn.microsoft.com/dynimg/IC91302.gif)
![静态成员](http://i.msdn.microsoft.com/dynimg/IC130242.gif)
&nbsp; 
[EmitConstant(ILGenerator, Char)](https://github.com/CYJB/Cyjb/wiki/Cyjb.Reflection.ILExt.EmitConstant_ILGenerator,Char)
&nbsp; 
写入指定的 [Char](http://msdn2.microsoft.com/zh-CN/library/k493b04s) 常量。


![公共方法](http://i.msdn.microsoft.com/dynimg/IC91302.gif)
![静态成员](http://i.msdn.microsoft.com/dynimg/IC130242.gif)
&nbsp; 
[EmitConstant(ILGenerator, decimal)](https://github.com/CYJB/Cyjb/wiki/Cyjb.Reflection.ILExt.EmitConstant_ILGenerator,Decimal)
&nbsp; 
写入指定的 [Decimal](http://msdn2.microsoft.com/zh-CN/library/1k2e8atx) 常量。


![公共方法](http://i.msdn.microsoft.com/dynimg/IC91302.gif)
![静态成员](http://i.msdn.microsoft.com/dynimg/IC130242.gif)
&nbsp; 
[EmitConstant(ILGenerator, double)](https://github.com/CYJB/Cyjb/wiki/Cyjb.Reflection.ILExt.EmitConstant_ILGenerator,Double)
&nbsp; 
写入指定的 [Double](http://msdn2.microsoft.com/zh-CN/library/643eft0t) 常量。


![公共方法](http://i.msdn.microsoft.com/dynimg/IC91302.gif)
![静态成员](http://i.msdn.microsoft.com/dynimg/IC130242.gif)
&nbsp; 
[EmitConstant(ILGenerator, short)](https://github.com/CYJB/Cyjb/wiki/Cyjb.Reflection.ILExt.EmitConstant_ILGenerator,Int16)
&nbsp; 
写入指定的 [Int16](http://msdn2.microsoft.com/zh-CN/library/e07e6fds) 常量。


![公共方法](http://i.msdn.microsoft.com/dynimg/IC91302.gif)
![静态成员](http://i.msdn.microsoft.com/dynimg/IC130242.gif)
&nbsp; 
[EmitConstant(ILGenerator, int)](https://github.com/CYJB/Cyjb/wiki/Cyjb.Reflection.ILExt.EmitConstant_ILGenerator,Int32)
&nbsp; 
写入指定的 [Int32](http://msdn2.microsoft.com/zh-CN/library/td2s409d) 常量。


![公共方法](http://i.msdn.microsoft.com/dynimg/IC91302.gif)
![静态成员](http://i.msdn.microsoft.com/dynimg/IC130242.gif)
&nbsp; 
[EmitConstant(ILGenerator, long)](https://github.com/CYJB/Cyjb/wiki/Cyjb.Reflection.ILExt.EmitConstant_ILGenerator,Int64)
&nbsp; 
写入指定的 [Int64](http://msdn2.microsoft.com/zh-CN/library/6yy583ek) 常量。


![公共方法](http://i.msdn.microsoft.com/dynimg/IC91302.gif)
![静态成员](http://i.msdn.microsoft.com/dynimg/IC130242.gif)
&nbsp; 
[EmitConstant(ILGenerator, sbyte)](https://github.com/CYJB/Cyjb/wiki/Cyjb.Reflection.ILExt.EmitConstant_ILGenerator,SByte)
&nbsp; 
写入指定的 [SByte](http://msdn2.microsoft.com/zh-CN/library/f71b253d) 常量。


![公共方法](http://i.msdn.microsoft.com/dynimg/IC91302.gif)
![静态成员](http://i.msdn.microsoft.com/dynimg/IC130242.gif)
&nbsp; 
[EmitConstant(ILGenerator, float)](https://github.com/CYJB/Cyjb/wiki/Cyjb.Reflection.ILExt.EmitConstant_ILGenerator,Single)
&nbsp; 
写入指定的 [Single](http://msdn2.microsoft.com/zh-CN/library/3www918f) 常量。


![公共方法](http://i.msdn.microsoft.com/dynimg/IC91302.gif)
![静态成员](http://i.msdn.microsoft.com/dynimg/IC130242.gif)
&nbsp; 
[EmitConstant(ILGenerator, ushort)](https://github.com/CYJB/Cyjb/wiki/Cyjb.Reflection.ILExt.EmitConstant_ILGenerator,UInt16)
&nbsp; 
写入指定的 [UInt16](http://msdn2.microsoft.com/zh-CN/library/s6eyk10z) 常量。


![公共方法](http://i.msdn.microsoft.com/dynimg/IC91302.gif)
![静态成员](http://i.msdn.microsoft.com/dynimg/IC130242.gif)
&nbsp; 
[EmitConstant(ILGenerator, uint)](https://github.com/CYJB/Cyjb/wiki/Cyjb.Reflection.ILExt.EmitConstant_ILGenerator,UInt32)
&nbsp; 
写入指定的 [UInt32](http://msdn2.microsoft.com/zh-CN/library/ctys3981) 常量。


![公共方法](http://i.msdn.microsoft.com/dynimg/IC91302.gif)
![静态成员](http://i.msdn.microsoft.com/dynimg/IC130242.gif)
&nbsp; 
[EmitConstant(ILGenerator, ulong)](https://github.com/CYJB/Cyjb/wiki/Cyjb.Reflection.ILExt.EmitConstant_ILGenerator,UInt64)
&nbsp; 
写入指定的 [UInt64](http://msdn2.microsoft.com/zh-CN/library/06cf7918) 常量。


![公共方法](http://i.msdn.microsoft.com/dynimg/IC91302.gif)
![静态成员](http://i.msdn.microsoft.com/dynimg/IC130242.gif)
&nbsp; 
[EmitConversion](https://github.com/CYJB/Cyjb/wiki/Cyjb.Reflection.ILExt.EmitConversion)
&nbsp; 
将栈顶的对象从 *inputType* 转换为 *outputType*。


![公共方法](http://i.msdn.microsoft.com/dynimg/IC91302.gif)
![静态成员](http://i.msdn.microsoft.com/dynimg/IC130242.gif)
&nbsp; 
[EmitGetAddress](https://github.com/CYJB/Cyjb/wiki/Cyjb.Reflection.ILExt.EmitGetAddress)
&nbsp; 
将栈顶的值转换为相应的地址。


![公共方法](http://i.msdn.microsoft.com/dynimg/IC91302.gif)
![静态成员](http://i.msdn.microsoft.com/dynimg/IC130242.gif)
&nbsp; 
[EmitInt](https://github.com/CYJB/Cyjb/wiki/Cyjb.Reflection.ILExt.EmitInt)
&nbsp; 
写入指定的 [Int32](http://msdn2.microsoft.com/zh-CN/library/td2s409d) 常量。


![公共方法](http://i.msdn.microsoft.com/dynimg/IC91302.gif)
![静态成员](http://i.msdn.microsoft.com/dynimg/IC130242.gif)
&nbsp; 
[EmitLoadArg(ILGenerator, int)](https://github.com/CYJB/Cyjb/wiki/Cyjb.Reflection.ILExt.EmitLoadArg_ILGenerator,Int32)
&nbsp; 
加载指定索引的参数。


![公共方法](http://i.msdn.microsoft.com/dynimg/IC91302.gif)
![静态成员](http://i.msdn.microsoft.com/dynimg/IC130242.gif)
&nbsp; 
[EmitLoadArg(ILGenerator, int, Type, Type)](https://github.com/CYJB/Cyjb/wiki/Cyjb.Reflection.ILExt.EmitLoadArg_ILGenerator,Int32,Type,Type)
&nbsp; 
加载指定索引的参数，并转换为指定类型。


![公共方法](http://i.msdn.microsoft.com/dynimg/IC91302.gif)
![静态成员](http://i.msdn.microsoft.com/dynimg/IC130242.gif)
&nbsp; 
[EmitLoadArg(ILGenerator, int, Type, Type, bool)](https://github.com/CYJB/Cyjb/wiki/Cyjb.Reflection.ILExt.EmitLoadArg_ILGenerator,Int32,Type,Type,Boolean)
&nbsp; 
加载指定索引的参数，并转换为指定类型。


![公共方法](http://i.msdn.microsoft.com/dynimg/IC91302.gif)
![静态成员](http://i.msdn.microsoft.com/dynimg/IC130242.gif)
&nbsp; 
[EmitLoadArgAddress](https://github.com/CYJB/Cyjb/wiki/Cyjb.Reflection.ILExt.EmitLoadArgAddress)
&nbsp; 
加载指定索引的参数地址。


![公共方法](http://i.msdn.microsoft.com/dynimg/IC91302.gif)
![静态成员](http://i.msdn.microsoft.com/dynimg/IC130242.gif)
&nbsp; 
[EmitLoadElement](https://github.com/CYJB/Cyjb/wiki/Cyjb.Reflection.ILExt.EmitLoadElement)
&nbsp; 
加载数组元素，要求已将数组对象和元素索引压入堆栈。


![公共方法](http://i.msdn.microsoft.com/dynimg/IC91302.gif)
![静态成员](http://i.msdn.microsoft.com/dynimg/IC130242.gif)
&nbsp; 
[EmitLoadField](https://github.com/CYJB/Cyjb/wiki/Cyjb.Reflection.ILExt.EmitLoadField)
&nbsp; 
写入加载字段值的指令。


![公共方法](http://i.msdn.microsoft.com/dynimg/IC91302.gif)
![静态成员](http://i.msdn.microsoft.com/dynimg/IC130242.gif)
&nbsp; 
[EmitLoadFieldAddress](https://github.com/CYJB/Cyjb/wiki/Cyjb.Reflection.ILExt.EmitLoadFieldAddress)
&nbsp; 
写入加载字段地址的指令。


![公共方法](http://i.msdn.microsoft.com/dynimg/IC91302.gif)
![静态成员](http://i.msdn.microsoft.com/dynimg/IC130242.gif)
&nbsp; 
[EmitLoadIndirect](https://github.com/CYJB/Cyjb/wiki/Cyjb.Reflection.ILExt.EmitLoadIndirect)
&nbsp; 
加载栈顶地址指向的值。


![公共方法](http://i.msdn.microsoft.com/dynimg/IC91302.gif)
![静态成员](http://i.msdn.microsoft.com/dynimg/IC130242.gif)
&nbsp; 
[EmitNew](https://github.com/CYJB/Cyjb/wiki/Cyjb.Reflection.ILExt.EmitNew)
&nbsp; 
使用指定类型的无参数构造函数创建实例。


![公共方法](http://i.msdn.microsoft.com/dynimg/IC91302.gif)
![静态成员](http://i.msdn.microsoft.com/dynimg/IC130242.gif)
&nbsp; 
[EmitStoreElement](https://github.com/CYJB/Cyjb/wiki/Cyjb.Reflection.ILExt.EmitStoreElement)
&nbsp; 
替换数组元素，要求已将数组对象、元素索引和元素值压入堆栈。


![公共方法](http://i.msdn.microsoft.com/dynimg/IC91302.gif)
![静态成员](http://i.msdn.microsoft.com/dynimg/IC130242.gif)
&nbsp; 
[EmitStoreField](https://github.com/CYJB/Cyjb/wiki/Cyjb.Reflection.ILExt.EmitStoreField)
&nbsp; 
写入设置字段值的指令。


![公共方法](http://i.msdn.microsoft.com/dynimg/IC91302.gif)
![静态成员](http://i.msdn.microsoft.com/dynimg/IC130242.gif)
&nbsp; 
[FreeLocal](https://github.com/CYJB/Cyjb/wiki/Cyjb.Reflection.ILExt.FreeLocal)
&nbsp; 
释放指定的局部变量，该局部变量之后可以被重复利用。


![公共方法](http://i.msdn.microsoft.com/dynimg/IC91302.gif)
![静态成员](http://i.msdn.microsoft.com/dynimg/IC130242.gif)
&nbsp; 
[GetConversion](https://github.com/CYJB/Cyjb/wiki/Cyjb.Reflection.ILExt.GetConversion)
&nbsp; 
获取转换类型的指令生成器，能够将栈顶的对象从 *inputType* 转换为 *outputType*。


![公共方法](http://i.msdn.microsoft.com/dynimg/IC91302.gif)
![静态成员](http://i.msdn.microsoft.com/dynimg/IC130242.gif)
&nbsp; 
[GetLocal](https://github.com/CYJB/Cyjb/wiki/Cyjb.Reflection.ILExt.GetLocal)
&nbsp; 
返回可用的指定类型的局部变量。


## 请参见 ##

**参考**

 - [Cyjb.Reflection 命名空间](https://github.com/CYJB/Cyjb/wiki/Cyjb.Reflection)

***
[Cyjb 类库](https://github.com/CYJB/Cyjb)文档，欢迎访问我的[博客](http://www.cnblogs.com/cyjb/)。
