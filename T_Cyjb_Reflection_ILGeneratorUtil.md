# ILGeneratorUtil 类
 

提供提交常量 IL 指令的扩展方法。

提供提交 IL 指令的扩展方法。

提供异常相关 IL 指令的扩展方法。

提供提交加载的 IL 指令的扩展方法。


## 继承层次
<a href="https://docs.microsoft.com/dotnet/api/system.object" target="_blank" rel="noopener noreferrer">System.Object</a><br />&nbsp;&nbsp;Cyjb.Reflection.ILGeneratorUtil<br />
**Namespace:**&nbsp;<a href="N_Cyjb_Reflection">Cyjb.Reflection</a><br />**Assembly:**&nbsp;Cyjb (in Cyjb.dll) Version: 1.0.23+7750dd8e971297c5fa962a3bee37fb78f72793f6

## 语法

**C#**<br />
``` C#
public static class ILGeneratorUtil
```

The ILGeneratorUtil type exposes the following members.


## 方法
&nbsp;<table><tr><th></th><th>名称</th><th>说明</th></tr><tr><td>![公共方法](media/pubmethod.gif "公共方法")![静态成员](media/static.gif "静态成员")</td><td><a href="M_Cyjb_Reflection_ILGeneratorUtil_Emit">Emit</a></td><td>
将指定的方法或构造函数的指定指令和元数据标记放到 Microsoft 中间语言 (MSIL) 指令流上。</td></tr><tr><td>![公共方法](media/pubmethod.gif "公共方法")![静态成员](media/static.gif "静态成员")</td><td><a href="M_Cyjb_Reflection_ILGeneratorUtil_EmitCall">EmitCall(ILGenerator, MethodInfo)</a></td><td>
调用指定的方法（call）。</td></tr><tr><td>![公共方法](media/pubmethod.gif "公共方法")![静态成员](media/static.gif "静态成员")</td><td><a href="M_Cyjb_Reflection_ILGeneratorUtil_EmitCall_1">EmitCall(ILGenerator, MethodInfo, Boolean)</a></td><td>
调用指定的方法（call）。</td></tr><tr><td>![公共方法](media/pubmethod.gif "公共方法")![静态成员](media/static.gif "静态成员")</td><td><a href="M_Cyjb_Reflection_ILGeneratorUtil_EmitCall_3">EmitCall(ILGenerator, MethodInfo, Type[])</a></td><td>
调用指定的方法（call）。</td></tr><tr><td>![公共方法](media/pubmethod.gif "公共方法")![静态成员](media/static.gif "静态成员")</td><td><a href="M_Cyjb_Reflection_ILGeneratorUtil_EmitCall_4">EmitCall(ILGenerator, Type, MethodInfo)</a></td><td>
调用指定的方法（自动决定 call/callvirt）。</td></tr><tr><td>![公共方法](media/pubmethod.gif "公共方法")![静态成员](media/static.gif "静态成员")</td><td><a href="M_Cyjb_Reflection_ILGeneratorUtil_EmitCall_2">EmitCall(ILGenerator, MethodInfo, Boolean, Type[])</a></td><td>
调用指定的方法（call）。</td></tr><tr><td>![公共方法](media/pubmethod.gif "公共方法")![静态成员](media/static.gif "静态成员")</td><td><a href="M_Cyjb_Reflection_ILGeneratorUtil_EmitCall_5">EmitCall(ILGenerator, Type, MethodInfo, Boolean)</a></td><td>
调用指定的方法（自动决定 call/callvirt）。</td></tr><tr><td>![公共方法](media/pubmethod.gif "公共方法")![静态成员](media/static.gif "静态成员")</td><td><a href="M_Cyjb_Reflection_ILGeneratorUtil_EmitCall_7">EmitCall(ILGenerator, Type, MethodInfo, Type[])</a></td><td>
调用指定的方法（自动决定 call/callvirt）。</td></tr><tr><td>![公共方法](media/pubmethod.gif "公共方法")![静态成员](media/static.gif "静态成员")</td><td><a href="M_Cyjb_Reflection_ILGeneratorUtil_EmitCall_6">EmitCall(ILGenerator, Type, MethodInfo, Boolean, Type[])</a></td><td>
调用指定的方法（自动决定 call/callvirt）。</td></tr><tr><td>![公共方法](media/pubmethod.gif "公共方法")![静态成员](media/static.gif "静态成员")</td><td><a href="M_Cyjb_Reflection_ILGeneratorUtil_EmitConstant">EmitConstant(ILGenerator, Boolean)</a></td><td>
写入指定的 <a href="https://docs.microsoft.com/dotnet/api/system.boolean" target="_blank" rel="noopener noreferrer">Boolean</a> 常量。</td></tr><tr><td>![公共方法](media/pubmethod.gif "公共方法")![静态成员](media/static.gif "静态成员")</td><td><a href="M_Cyjb_Reflection_ILGeneratorUtil_EmitConstant_1">EmitConstant(ILGenerator, Byte)</a></td><td>
写入指定的 <a href="https://docs.microsoft.com/dotnet/api/system.byte" target="_blank" rel="noopener noreferrer">Byte</a> 常量。</td></tr><tr><td>![公共方法](media/pubmethod.gif "公共方法")![静态成员](media/static.gif "静态成员")</td><td><a href="M_Cyjb_Reflection_ILGeneratorUtil_EmitConstant_2">EmitConstant(ILGenerator, Char)</a></td><td>
写入指定的 <a href="https://docs.microsoft.com/dotnet/api/system.char" target="_blank" rel="noopener noreferrer">Char</a> 常量。</td></tr><tr><td>![公共方法](media/pubmethod.gif "公共方法")![静态成员](media/static.gif "静态成员")</td><td><a href="M_Cyjb_Reflection_ILGeneratorUtil_EmitConstant_3">EmitConstant(ILGenerator, Decimal)</a></td><td>
写入指定的 <a href="https://docs.microsoft.com/dotnet/api/system.decimal" target="_blank" rel="noopener noreferrer">Decimal</a> 常量。</td></tr><tr><td>![公共方法](media/pubmethod.gif "公共方法")![静态成员](media/static.gif "静态成员")</td><td><a href="M_Cyjb_Reflection_ILGeneratorUtil_EmitConstant_4">EmitConstant(ILGenerator, Double)</a></td><td>
写入指定的 <a href="https://docs.microsoft.com/dotnet/api/system.double" target="_blank" rel="noopener noreferrer">Double</a> 常量。</td></tr><tr><td>![公共方法](media/pubmethod.gif "公共方法")![静态成员](media/static.gif "静态成员")</td><td><a href="M_Cyjb_Reflection_ILGeneratorUtil_EmitConstant_5">EmitConstant(ILGenerator, Int16)</a></td><td>
写入指定的 <a href="https://docs.microsoft.com/dotnet/api/system.int16" target="_blank" rel="noopener noreferrer">Int16</a> 常量。</td></tr><tr><td>![公共方法](media/pubmethod.gif "公共方法")![静态成员](media/static.gif "静态成员")</td><td><a href="M_Cyjb_Reflection_ILGeneratorUtil_EmitConstant_6">EmitConstant(ILGenerator, Int32)</a></td><td>
写入指定的 <a href="https://docs.microsoft.com/dotnet/api/system.int32" target="_blank" rel="noopener noreferrer">Int32</a> 常量。</td></tr><tr><td>![公共方法](media/pubmethod.gif "公共方法")![静态成员](media/static.gif "静态成员")</td><td><a href="M_Cyjb_Reflection_ILGeneratorUtil_EmitConstant_7">EmitConstant(ILGenerator, Int64)</a></td><td>
写入指定的 <a href="https://docs.microsoft.com/dotnet/api/system.int64" target="_blank" rel="noopener noreferrer">Int64</a> 常量。</td></tr><tr><td>![公共方法](media/pubmethod.gif "公共方法")![静态成员](media/static.gif "静态成员")</td><td><a href="M_Cyjb_Reflection_ILGeneratorUtil_EmitConstant_8">EmitConstant(ILGenerator, Object)</a></td><td>
将指定的常量写入 IL 中。不能写入到 IL 中的常量（如自定义类）会使用闭包来实现。</td></tr><tr><td>![公共方法](media/pubmethod.gif "公共方法")![静态成员](media/static.gif "静态成员")</td><td><a href="M_Cyjb_Reflection_ILGeneratorUtil_EmitConstant_9">EmitConstant(ILGenerator, SByte)</a></td><td>
写入指定的 <a href="https://docs.microsoft.com/dotnet/api/system.sbyte" target="_blank" rel="noopener noreferrer">SByte</a> 常量。</td></tr><tr><td>![公共方法](media/pubmethod.gif "公共方法")![静态成员](media/static.gif "静态成员")</td><td><a href="M_Cyjb_Reflection_ILGeneratorUtil_EmitConstant_10">EmitConstant(ILGenerator, Single)</a></td><td>
写入指定的 <a href="https://docs.microsoft.com/dotnet/api/system.single" target="_blank" rel="noopener noreferrer">Single</a> 常量。</td></tr><tr><td>![公共方法](media/pubmethod.gif "公共方法")![静态成员](media/static.gif "静态成员")</td><td><a href="M_Cyjb_Reflection_ILGeneratorUtil_EmitConstant_11">EmitConstant(ILGenerator, String)</a></td><td>
写入指定的 <a href="https://docs.microsoft.com/dotnet/api/system.string" target="_blank" rel="noopener noreferrer">String</a> 常量。</td></tr><tr><td>![公共方法](media/pubmethod.gif "公共方法")![静态成员](media/static.gif "静态成员")</td><td><a href="M_Cyjb_Reflection_ILGeneratorUtil_EmitConstant_12">EmitConstant(ILGenerator, UInt16)</a></td><td>
写入指定的 <a href="https://docs.microsoft.com/dotnet/api/system.uint16" target="_blank" rel="noopener noreferrer">UInt16</a> 常量。</td></tr><tr><td>![公共方法](media/pubmethod.gif "公共方法")![静态成员](media/static.gif "静态成员")</td><td><a href="M_Cyjb_Reflection_ILGeneratorUtil_EmitConstant_13">EmitConstant(ILGenerator, UInt32)</a></td><td>
写入指定的 <a href="https://docs.microsoft.com/dotnet/api/system.uint32" target="_blank" rel="noopener noreferrer">UInt32</a> 常量。</td></tr><tr><td>![公共方法](media/pubmethod.gif "公共方法")![静态成员](media/static.gif "静态成员")</td><td><a href="M_Cyjb_Reflection_ILGeneratorUtil_EmitConstant_14">EmitConstant(ILGenerator, UInt64)</a></td><td>
写入指定的 <a href="https://docs.microsoft.com/dotnet/api/system.uint64" target="_blank" rel="noopener noreferrer">UInt64</a> 常量。</td></tr><tr><td>![公共方法](media/pubmethod.gif "公共方法")![静态成员](media/static.gif "静态成员")</td><td><a href="M_Cyjb_Reflection_ILGeneratorUtil_EmitConversion">EmitConversion</a></td><td>
将栈顶的对象从 *inputType* 转换为 *outputType*。</td></tr><tr><td>![公共方法](media/pubmethod.gif "公共方法")![静态成员](media/static.gif "静态成员")</td><td><a href="M_Cyjb_Reflection_ILGeneratorUtil_EmitEmptyArray">EmitEmptyArray</a></td><td>
写入指定类型的空数组常量。</td></tr><tr><td>![公共方法](media/pubmethod.gif "公共方法")![静态成员](media/static.gif "静态成员")</td><td><a href="M_Cyjb_Reflection_ILGeneratorUtil_EmitGetAddress">EmitGetAddress</a></td><td>
将栈顶的值转换为相应的地址。</td></tr><tr><td>![公共方法](media/pubmethod.gif "公共方法")![静态成员](media/static.gif "静态成员")</td><td><a href="M_Cyjb_Reflection_ILGeneratorUtil_EmitInt">EmitInt</a></td><td>
写入指定的 <a href="https://docs.microsoft.com/dotnet/api/system.int32" target="_blank" rel="noopener noreferrer">Int32</a> 常量。</td></tr><tr><td>![公共方法](media/pubmethod.gif "公共方法")![静态成员](media/static.gif "静态成员")</td><td><a href="M_Cyjb_Reflection_ILGeneratorUtil_EmitLoadArg">EmitLoadArg(ILGenerator, Int32)</a></td><td>
加载指定索引的参数。</td></tr><tr><td>![公共方法](media/pubmethod.gif "公共方法")![静态成员](media/static.gif "静态成员")</td><td><a href="M_Cyjb_Reflection_ILGeneratorUtil_EmitLoadArg_1">EmitLoadArg(ILGenerator, Int32, Type, Type)</a></td><td>
加载指定索引的参数，并转换为指定类型。</td></tr><tr><td>![公共方法](media/pubmethod.gif "公共方法")![静态成员](media/static.gif "静态成员")</td><td><a href="M_Cyjb_Reflection_ILGeneratorUtil_EmitLoadArg_2">EmitLoadArg(ILGenerator, Int32, Type, Type, Boolean)</a></td><td>
加载指定索引的参数，并转换为指定类型。</td></tr><tr><td>![公共方法](media/pubmethod.gif "公共方法")![静态成员](media/static.gif "静态成员")</td><td><a href="M_Cyjb_Reflection_ILGeneratorUtil_EmitLoadArgAddress">EmitLoadArgAddress</a></td><td>
加载指定索引的参数地址。</td></tr><tr><td>![公共方法](media/pubmethod.gif "公共方法")![静态成员](media/static.gif "静态成员")</td><td><a href="M_Cyjb_Reflection_ILGeneratorUtil_EmitLoadElement">EmitLoadElement</a></td><td>
加载数组元素，要求已将数组对象和元素索引压入堆栈。</td></tr><tr><td>![公共方法](media/pubmethod.gif "公共方法")![静态成员](media/static.gif "静态成员")</td><td><a href="M_Cyjb_Reflection_ILGeneratorUtil_EmitLoadField">EmitLoadField</a></td><td>
写入加载字段值的指令。</td></tr><tr><td>![公共方法](media/pubmethod.gif "公共方法")![静态成员](media/static.gif "静态成员")</td><td><a href="M_Cyjb_Reflection_ILGeneratorUtil_EmitLoadFieldAddress">EmitLoadFieldAddress</a></td><td>
写入加载字段地址的指令。</td></tr><tr><td>![公共方法](media/pubmethod.gif "公共方法")![静态成员](media/static.gif "静态成员")</td><td><a href="M_Cyjb_Reflection_ILGeneratorUtil_EmitLoadIndirect">EmitLoadIndirect</a></td><td>
加载栈顶地址指向的值。</td></tr><tr><td>![公共方法](media/pubmethod.gif "公共方法")![静态成员](media/static.gif "静态成员")</td><td><a href="M_Cyjb_Reflection_ILGeneratorUtil_EmitNew">EmitNew</a></td><td>
使用指定类型的无参数构造函数创建实例。</td></tr><tr><td>![公共方法](media/pubmethod.gif "公共方法")![静态成员](media/static.gif "静态成员")</td><td><a href="M_Cyjb_Reflection_ILGeneratorUtil_EmitStoreElement">EmitStoreElement</a></td><td>
替换数组元素，要求已将数组对象、元素索引和元素值压入堆栈。</td></tr><tr><td>![公共方法](media/pubmethod.gif "公共方法")![静态成员](media/static.gif "静态成员")</td><td><a href="M_Cyjb_Reflection_ILGeneratorUtil_EmitStoreField">EmitStoreField</a></td><td>
写入设置字段值的指令。</td></tr><tr><td>![公共方法](media/pubmethod.gif "公共方法")![静态成员](media/static.gif "静态成员")</td><td><a href="M_Cyjb_Reflection_ILGeneratorUtil_FreeLocal">FreeLocal</a></td><td>
释放指定的局部变量，该局部变量之后可以被重复利用。</td></tr><tr><td>![公共方法](media/pubmethod.gif "公共方法")![静态成员](media/static.gif "静态成员")</td><td><a href="M_Cyjb_Reflection_ILGeneratorUtil_GetClosure">GetClosure(ILGenerator)</a></td><td>
返回当前的闭包。</td></tr><tr><td>![公共方法](media/pubmethod.gif "公共方法")![静态成员](media/static.gif "静态成员")</td><td><a href="M_Cyjb_Reflection_ILGeneratorUtil_GetClosure_1">GetClosure(ILGenerator, Object)</a></td><td>
返回指定闭包值的索引。</td></tr><tr><td>![公共方法](media/pubmethod.gif "公共方法")![静态成员](media/static.gif "静态成员")</td><td><a href="M_Cyjb_Reflection_ILGeneratorUtil_GetConversion">GetConversion</a></td><td>
获取转换类型的指令生成器，能够将栈顶的对象从 *inputType* 转换为 *outputType*。</td></tr><tr><td>![公共方法](media/pubmethod.gif "公共方法")![静态成员](media/static.gif "静态成员")</td><td><a href="M_Cyjb_Reflection_ILGeneratorUtil_GetLocal">GetLocal</a></td><td>
返回可用的指定类型的局部变量。</td></tr></table>&nbsp;
<a href="#ilgeneratorutil-类">Back to Top</a>

## 参见


#### Reference
<a href="N_Cyjb_Reflection">Cyjb.Reflection 命名空间</a><br />