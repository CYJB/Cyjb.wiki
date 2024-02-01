# MethodInfoUtil.GenericArgumentsInferences 方法 (MethodBase, Type[], MethodArgumentsOption)
 

根据给定的方法实参类型数组推断泛型方法的泛型类型。

**Namespace:**&nbsp;<a href="N_Cyjb_Reflection">Cyjb.Reflection</a><br />**Assembly:**&nbsp;Cyjb (in Cyjb.dll) Version: 1.0.21+202ead7fb57493a0899c8c3c14c250aa444a2685

## 语法

**C#**<br />
``` C#
public static Type[]? GenericArgumentsInferences(
	this MethodBase method,
	Type[] types,
	MethodArgumentsOption options
)
```


#### 参数
&nbsp;<dl><dt>method</dt><dd>Type: <a href="https://docs.microsoft.com/dotnet/api/system.reflection.methodbase" target="_blank" rel="noopener noreferrer">System.Reflection.MethodBase</a><br />要推断泛型类型的泛型方法定义。</dd><dt>types</dt><dd>Type: <a href="https://docs.microsoft.com/dotnet/api/system.type" target="_blank" rel="noopener noreferrer">System.Type</a>[]<br />方法实参类型数组。</dd><dt>options</dt><dd>Type: <a href="T_Cyjb_Reflection_MethodArgumentsOption">Cyjb.Reflection.MethodArgumentsOption</a><br />泛型类型推断的选项。</dd></dl>

#### 返回值
Type: <a href="https://docs.microsoft.com/dotnet/api/system.type" target="_blank" rel="noopener noreferrer">Type</a>[]<br />如果成功推断泛型方法的类型参数，则为推断结果；否则为 `null`。

#### 备注
在 Visual Basic 和 C# 中，这个方法可以当成为类型<a href="https://docs.microsoft.com/dotnet/api/system.reflection.methodbase" target="_blank" rel="noopener noreferrer">MethodBase</a>的实例方法来调用。在采用实例方法语法调用这个方法时，请省略第一个参数。请参考 <a href="https://docs.microsoft.com/dotnet/visual-basic/programming-guide/language-features/procedures/extension-methods" target="_blank" rel="noopener noreferrer">扩展方法 (Visual Basic)</a> 或 <a href="https://docs.microsoft.com/dotnet/csharp/programming-guide/classes-and-structs/extension-methods" target="_blank" rel="noopener noreferrer">扩展方法 (C# 编程指南)</a> 获取更多信息。

## Exceptions
&nbsp;<table><tr><th>异常</th><th>条件</th></tr><tr><td><a href="https://docs.microsoft.com/dotnet/api/system.argumentnullexception" target="_blank" rel="noopener noreferrer">ArgumentNullException</a></td><td>*method* 为 `null`。</td></tr><tr><td><a href="https://docs.microsoft.com/dotnet/api/system.argumentnullexception" target="_blank" rel="noopener noreferrer">ArgumentNullException</a></td><td>*types* 为 `null`。</td></tr><tr><td><a href="https://docs.microsoft.com/dotnet/api/system.invalidoperationexception" target="_blank" rel="noopener noreferrer">InvalidOperationException</a></td><td>当前 <a href="https://docs.microsoft.com/dotnet/api/system.reflection.methodinfo" target="_blank" rel="noopener noreferrer">MethodInfo</a> 不表示泛型方法定义。 也就是说，<a href="https://docs.microsoft.com/dotnet/api/system.reflection.methodbase.isgenericmethoddefinition#system-reflection-methodbase-isgenericmethoddefinition" target="_blank" rel="noopener noreferrer">IsGenericMethodDefinition</a> 返回 `false`。</td></tr></table>

## 参见


#### Reference
<a href="T_Cyjb_Reflection_MethodInfoUtil">MethodInfoUtil 类</a><br /><a href="Overload_Cyjb_Reflection_MethodInfoUtil_GenericArgumentsInferences">GenericArgumentsInferences 重载</a><br /><a href="N_Cyjb_Reflection">Cyjb.Reflection 命名空间</a><br />