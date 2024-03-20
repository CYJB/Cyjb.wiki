# MethodInfoUtil.MakeGenericMethodFromArgumentTypes 方法 (MethodInfo, Type[], MethodArgumentsOption)
 

根据实参参数类型推断当前泛型方法定义的类型参数，并返回表示结果封闭构造方法的 <a href="https://docs.microsoft.com/dotnet/api/system.reflection.methodinfo" target="_blank" rel="noopener noreferrer">MethodInfo</a> 对象。

**Namespace:**&nbsp;<a href="N_Cyjb_Reflection">Cyjb.Reflection</a><br />**Assembly:**&nbsp;Cyjb (in Cyjb.dll) Version: 1.0.23+7750dd8e971297c5fa962a3bee37fb78f72793f6

## 语法

**C#**<br />
``` C#
public static MethodInfo MakeGenericMethodFromArgumentTypes(
	this MethodInfo method,
	Type[] types,
	MethodArgumentsOption options
)
```


#### 参数
&nbsp;<dl><dt>method</dt><dd>Type: <a href="https://docs.microsoft.com/dotnet/api/system.reflection.methodinfo" target="_blank" rel="noopener noreferrer">System.Reflection.MethodInfo</a><br />要进行类型参数推断的泛型方法定义。</dd><dt>types</dt><dd>Type: <a href="https://docs.microsoft.com/dotnet/api/system.type" target="_blank" rel="noopener noreferrer">System.Type</a>[]<br />泛型方法的实参参数数组。</dd><dt>options</dt><dd>Type: <a href="T_Cyjb_Reflection_MethodArgumentsOption">Cyjb.Reflection.MethodArgumentsOption</a><br />泛型类型推断的选项。</dd></dl>

#### 返回值
Type: <a href="https://docs.microsoft.com/dotnet/api/system.reflection.methodinfo" target="_blank" rel="noopener noreferrer">MethodInfo</a><br />一个 <a href="https://docs.microsoft.com/dotnet/api/system.reflection.methodinfo" target="_blank" rel="noopener noreferrer">MethodInfo</a> 对象，表示通过将当前泛型方法定义的类型参数替换为根据 *types* 推断得到的元素生成的封闭构造方法。

#### 备注
在 Visual Basic 和 C# 中，这个方法可以当成为类型<a href="https://docs.microsoft.com/dotnet/api/system.reflection.methodinfo" target="_blank" rel="noopener noreferrer">MethodInfo</a>的实例方法来调用。在采用实例方法语法调用这个方法时，请省略第一个参数。请参考 <a href="https://docs.microsoft.com/dotnet/visual-basic/programming-guide/language-features/procedures/extension-methods" target="_blank" rel="noopener noreferrer">扩展方法 (Visual Basic)</a> 或 <a href="https://docs.microsoft.com/dotnet/csharp/programming-guide/classes-and-structs/extension-methods" target="_blank" rel="noopener noreferrer">扩展方法 (C# 编程指南)</a> 获取更多信息。

## Exceptions
&nbsp;<table><tr><th>异常</th><th>条件</th></tr><tr><td><a href="https://docs.microsoft.com/dotnet/api/system.invalidoperationexception" target="_blank" rel="noopener noreferrer">InvalidOperationException</a></td><td>当前 <a href="https://docs.microsoft.com/dotnet/api/system.reflection.methodinfo" target="_blank" rel="noopener noreferrer">MethodInfo</a> 不表示泛型方法定义。 也就是说，<a href="https://docs.microsoft.com/dotnet/api/system.reflection.methodbase.isgenericmethoddefinition#system-reflection-methodbase-isgenericmethoddefinition" target="_blank" rel="noopener noreferrer">IsGenericMethodDefinition</a> 返回 `false`。</td></tr><tr><td><a href="https://docs.microsoft.com/dotnet/api/system.argumentnullexception" target="_blank" rel="noopener noreferrer">ArgumentNullException</a></td><td>*method* 为 `null`。</td></tr><tr><td><a href="https://docs.microsoft.com/dotnet/api/system.argumentnullexception" target="_blank" rel="noopener noreferrer">ArgumentNullException</a></td><td>*types* 为 `null`。</td></tr><tr><td><a href="https://docs.microsoft.com/dotnet/api/system.argumentexception" target="_blank" rel="noopener noreferrer">ArgumentException</a></td><td>不能从 *types* 推断得到类型参数。</td></tr><tr><td><a href="https://docs.microsoft.com/dotnet/api/system.argumentexception" target="_blank" rel="noopener noreferrer">ArgumentException</a></td><td>根据 *types* 推断出来的类型参数中的某个元素不满足为当前泛型方法定义的相应类型参数指定的约束。</td></tr></table>

## 参见


#### Reference
<a href="T_Cyjb_Reflection_MethodInfoUtil">MethodInfoUtil 类</a><br /><a href="Overload_Cyjb_Reflection_MethodInfoUtil_MakeGenericMethodFromArgumentTypes">MakeGenericMethodFromArgumentTypes 重载</a><br /><a href="N_Cyjb_Reflection">Cyjb.Reflection 命名空间</a><br />