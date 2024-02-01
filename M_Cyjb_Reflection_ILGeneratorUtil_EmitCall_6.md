# ILGeneratorUtil.EmitCall 方法 (ILGenerator, Type, MethodInfo, Boolean, Type[])
 

调用指定的方法（自动决定 call/callvirt）。

**Namespace:**&nbsp;<a href="N_Cyjb_Reflection">Cyjb.Reflection</a><br />**Assembly:**&nbsp;Cyjb (in Cyjb.dll) Version: 1.0.21+202ead7fb57493a0899c8c3c14c250aa444a2685

## 语法

**C#**<br />
``` C#
public static void EmitCall(
	this ILGenerator il,
	Type instanceType,
	MethodInfo method,
	bool tailCall,
	params Type[]? parameterTypes
)
```


#### 参数
&nbsp;<dl><dt>il</dt><dd>Type: <a href="https://docs.microsoft.com/dotnet/api/system.reflection.emit.ilgenerator" target="_blank" rel="noopener noreferrer">System.Reflection.Emit.ILGenerator</a><br />IL 指令生成器。</dd><dt>instanceType</dt><dd>Type: <a href="https://docs.microsoft.com/dotnet/api/system.type" target="_blank" rel="noopener noreferrer">System.Type</a><br />要调用方法的实例类型；如果 *method* 是静态方法， 则忽略该参数。</dd><dt>method</dt><dd>Type: <a href="https://docs.microsoft.com/dotnet/api/system.reflection.methodinfo" target="_blank" rel="noopener noreferrer">System.Reflection.MethodInfo</a><br />要调用的方法。</dd><dt>tailCall</dt><dd>Type: <a href="https://docs.microsoft.com/dotnet/api/system.boolean" target="_blank" rel="noopener noreferrer">System.Boolean</a><br />是否执行后缀的方法调用。</dd><dt>parameterTypes</dt><dd>Type: <a href="https://docs.microsoft.com/dotnet/api/system.type" target="_blank" rel="noopener noreferrer">System.Type</a>[]<br />参数的类型；如果 *method* 不是可变参数方法， 则忽略该参数。</dd></dl>

#### 备注
在 Visual Basic 和 C# 中，这个方法可以当成为类型<a href="https://docs.microsoft.com/dotnet/api/system.reflection.emit.ilgenerator" target="_blank" rel="noopener noreferrer">ILGenerator</a>的实例方法来调用。在采用实例方法语法调用这个方法时，请省略第一个参数。请参考 <a href="https://docs.microsoft.com/dotnet/visual-basic/programming-guide/language-features/procedures/extension-methods" target="_blank" rel="noopener noreferrer">扩展方法 (Visual Basic)</a> 或 <a href="https://docs.microsoft.com/dotnet/csharp/programming-guide/classes-and-structs/extension-methods" target="_blank" rel="noopener noreferrer">扩展方法 (C# 编程指南)</a> 获取更多信息。

## Exceptions
&nbsp;<table><tr><th>异常</th><th>条件</th></tr><tr><td><a href="https://docs.microsoft.com/dotnet/api/system.argumentnullexception" target="_blank" rel="noopener noreferrer">ArgumentNullException</a></td><td>*il* 为 `null`。</td></tr><tr><td><a href="https://docs.microsoft.com/dotnet/api/system.argumentnullexception" target="_blank" rel="noopener noreferrer">ArgumentNullException</a></td><td>*method* 为 `null`。</td></tr></table>

## 参见


#### Reference
<a href="T_Cyjb_Reflection_ILGeneratorUtil">ILGeneratorUtil 类</a><br /><a href="Overload_Cyjb_Reflection_ILGeneratorUtil_EmitCall">EmitCall 重载</a><br /><a href="N_Cyjb_Reflection">Cyjb.Reflection 命名空间</a><br />