# PowerBinder.BindToMethod 方法 
 

基于提供的参数，从给定的方法集中选择要调用的方法。

**Namespace:**&nbsp;<a href="N_Cyjb_Reflection">Cyjb.Reflection</a><br />**Assembly:**&nbsp;Cyjb (in Cyjb.dll) Version: 1.0.21+202ead7fb57493a0899c8c3c14c250aa444a2685

## 语法

**C#**<br />
``` C#
public override MethodBase BindToMethod(
	BindingFlags bindingAttr,
	MethodBase[] match,
	ref Object?[]? args,
	ParameterModifier[]? modifiers,
	CultureInfo? culture,
	string[]? names,
	out Object?? state
)
```


#### 参数
&nbsp;<dl><dt>bindingAttr</dt><dd>Type: <a href="https://docs.microsoft.com/dotnet/api/system.reflection.bindingflags" target="_blank" rel="noopener noreferrer">System.Reflection.BindingFlags</a><br /><a href="https://docs.microsoft.com/dotnet/api/system.reflection.bindingflags" target="_blank" rel="noopener noreferrer">BindingFlags</a> 值的按位组合。</dd><dt>match</dt><dd>Type: <a href="https://docs.microsoft.com/dotnet/api/system.reflection.methodbase" target="_blank" rel="noopener noreferrer">System.Reflection.MethodBase</a>[]<br />用于匹配的候选方法集。</dd><dt>args</dt><dd>Type: <a href="https://docs.microsoft.com/dotnet/api/system.object" target="_blank" rel="noopener noreferrer">System.Object</a>[]<br />传入的参数。</dd><dt>modifiers</dt><dd>Type: <a href="https://docs.microsoft.com/dotnet/api/system.reflection.parametermodifier" target="_blank" rel="noopener noreferrer">System.Reflection.ParameterModifier</a>[]<br />使绑定能够处理在其中修改了类型的参数签名的参数修饰符数组。</dd><dt>culture</dt><dd>Type: <a href="https://docs.microsoft.com/dotnet/api/system.globalization.cultureinfo" target="_blank" rel="noopener noreferrer">System.Globalization.CultureInfo</a><br />一个 <a href="https://docs.microsoft.com/dotnet/api/system.globalization.cultureinfo" target="_blank" rel="noopener noreferrer">CultureInfo</a> 实例， 用于在强制类型的联编程序实现中控制数据类型强制。</dd><dt>names</dt><dd>Type: <a href="https://docs.microsoft.com/dotnet/api/system.string" target="_blank" rel="noopener noreferrer">System.String</a>[]<br />参数名（如果匹配时要考虑参数名）或 `null`（如果要将变量视为纯位置）。</dd><dt>state</dt><dd>Type: <a href="https://docs.microsoft.com/dotnet/api/system.object" target="_blank" rel="noopener noreferrer">System.Object</a><br />方法返回之后，*state* 包含一个联编程序提供的对象， 用于跟踪参数的重新排序。</dd></dl>

#### 返回值
Type: <a href="https://docs.microsoft.com/dotnet/api/system.reflection.methodbase" target="_blank" rel="noopener noreferrer">MethodBase</a><br />匹配的方法。

## Exceptions
&nbsp;<table><tr><th>异常</th><th>条件</th></tr><tr><td><a href="https://docs.microsoft.com/dotnet/api/system.argumentnullexception" target="_blank" rel="noopener noreferrer">ArgumentNullException</a></td><td>*match* 为 `null`。</td></tr><tr><td><a href="https://docs.microsoft.com/dotnet/api/system.argumentnullexception" target="_blank" rel="noopener noreferrer">ArgumentNullException</a></td><td>*args* 为 `null`。</td></tr><tr><td><a href="https://docs.microsoft.com/dotnet/api/system.argumentexception" target="_blank" rel="noopener noreferrer">ArgumentException</a></td><td>*match* 为空数组。</td></tr><tr><td><a href="https://docs.microsoft.com/dotnet/api/system.argumentexception" target="_blank" rel="noopener noreferrer">ArgumentException</a></td><td>*match* 中包含为 `null` 的元素。</td></tr><tr><td><a href="https://docs.microsoft.com/dotnet/api/system.reflection.ambiguousmatchexception" target="_blank" rel="noopener noreferrer">AmbiguousMatchException</a></td><td>*match* 包含多个与 *args* 匹配程度相同的方法。</td></tr><tr><td><a href="https://docs.microsoft.com/dotnet/api/system.missingfieldexception" target="_blank" rel="noopener noreferrer">MissingFieldException</a></td><td>*bindingAttr* 包含 <a href="https://docs.microsoft.com/dotnet/api/system.reflection.bindingflags" target="_blank" rel="noopener noreferrer">SetField</a>，且 *match* 不包含任何可接受 *args* 的方法。</td></tr></table>

## 参见


#### Reference
<a href="T_Cyjb_Reflection_PowerBinder">PowerBinder 类</a><br /><a href="N_Cyjb_Reflection">Cyjb.Reflection 命名空间</a><br />