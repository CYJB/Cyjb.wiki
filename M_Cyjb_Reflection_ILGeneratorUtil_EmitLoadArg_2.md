# ILGeneratorUtil.EmitLoadArg 方法 (ILGenerator, Int32, Type, Type, Boolean)
 

加载指定索引的参数，并转换为指定类型。

**Namespace:**&nbsp;<a href="N_Cyjb_Reflection">Cyjb.Reflection</a><br />**Assembly:**&nbsp;Cyjb (in Cyjb.dll) Version: 1.0.21+202ead7fb57493a0899c8c3c14c250aa444a2685

## 语法

**C#**<br />
``` C#
public static void EmitLoadArg(
	this ILGenerator il,
	int index,
	Type paramType,
	Type targetType,
	bool isChecked
)
```


#### 参数
&nbsp;<dl><dt>il</dt><dd>Type: <a href="https://docs.microsoft.com/dotnet/api/system.reflection.emit.ilgenerator" target="_blank" rel="noopener noreferrer">System.Reflection.Emit.ILGenerator</a><br />IL 指令生成器。</dd><dt>index</dt><dd>Type: <a href="https://docs.microsoft.com/dotnet/api/system.int32" target="_blank" rel="noopener noreferrer">System.Int32</a><br />要加载的参数索引。</dd><dt>paramType</dt><dd>Type: <a href="https://docs.microsoft.com/dotnet/api/system.type" target="_blank" rel="noopener noreferrer">System.Type</a><br />要加载的参数类型。</dd><dt>targetType</dt><dd>Type: <a href="https://docs.microsoft.com/dotnet/api/system.type" target="_blank" rel="noopener noreferrer">System.Type</a><br />要转换到的类型。</dd><dt>isChecked</dt><dd>Type: <a href="https://docs.microsoft.com/dotnet/api/system.boolean" target="_blank" rel="noopener noreferrer">System.Boolean</a><br />是否执行溢出检查。</dd></dl>

#### 备注
在 Visual Basic 和 C# 中，这个方法可以当成为类型<a href="https://docs.microsoft.com/dotnet/api/system.reflection.emit.ilgenerator" target="_blank" rel="noopener noreferrer">ILGenerator</a>的实例方法来调用。在采用实例方法语法调用这个方法时，请省略第一个参数。请参考 <a href="https://docs.microsoft.com/dotnet/visual-basic/programming-guide/language-features/procedures/extension-methods" target="_blank" rel="noopener noreferrer">扩展方法 (Visual Basic)</a> 或 <a href="https://docs.microsoft.com/dotnet/csharp/programming-guide/classes-and-structs/extension-methods" target="_blank" rel="noopener noreferrer">扩展方法 (C# 编程指南)</a> 获取更多信息。

## Exceptions
&nbsp;<table><tr><th>异常</th><th>条件</th></tr><tr><td><a href="https://docs.microsoft.com/dotnet/api/system.argumentnullexception" target="_blank" rel="noopener noreferrer">ArgumentNullException</a></td><td>*il* 为 `null`。</td></tr><tr><td><a href="https://docs.microsoft.com/dotnet/api/system.argumentoutofrangeexception" target="_blank" rel="noopener noreferrer">ArgumentOutOfRangeException</a></td><td>*index* 小于 `0`。</td></tr><tr><td><a href="https://docs.microsoft.com/dotnet/api/system.argumentnullexception" target="_blank" rel="noopener noreferrer">ArgumentNullException</a></td><td>*paramType* 为 `null`。</td></tr><tr><td><a href="https://docs.microsoft.com/dotnet/api/system.argumentnullexception" target="_blank" rel="noopener noreferrer">ArgumentNullException</a></td><td>*targetType* 为 `null`。</td></tr><tr><td><a href="https://docs.microsoft.com/dotnet/api/system.argumentexception" target="_blank" rel="noopener noreferrer">ArgumentException</a></td><td>*paramType* 包含泛型参数。</td></tr><tr><td><a href="https://docs.microsoft.com/dotnet/api/system.argumentexception" target="_blank" rel="noopener noreferrer">ArgumentException</a></td><td>*targetType* 包含泛型参数。</td></tr></table>

## Remarks
会根据 *index* 的值，选择最合适的 IL 指令。

## 参见


#### Reference
<a href="T_Cyjb_Reflection_ILGeneratorUtil">ILGeneratorUtil 类</a><br /><a href="Overload_Cyjb_Reflection_ILGeneratorUtil_EmitLoadArg">EmitLoadArg 重载</a><br /><a href="N_Cyjb_Reflection">Cyjb.Reflection 命名空间</a><br />