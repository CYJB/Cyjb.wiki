# PowerBinder.SelectMethod 方法 
 

基于参数类型，从给定的方法集中选择一个方法。 允许通过指定 <a href="https://docs.microsoft.com/dotnet/api/system.reflection.bindingflags" target="_blank" rel="noopener noreferrer">OptionalParamBinding</a> 来匹配可选参数。

**Namespace:**&nbsp;<a href="N_Cyjb_Reflection">Cyjb.Reflection</a><br />**Assembly:**&nbsp;Cyjb (in Cyjb.dll) Version: 1.0.21+202ead7fb57493a0899c8c3c14c250aa444a2685

## 语法

**C#**<br />
``` C#
public override MethodBase? SelectMethod(
	BindingFlags bindingAttr,
	MethodBase[] match,
	Type[] types,
	ParameterModifier[]? modifiers
)
```


#### 参数
&nbsp;<dl><dt>bindingAttr</dt><dd>Type: <a href="https://docs.microsoft.com/dotnet/api/system.reflection.bindingflags" target="_blank" rel="noopener noreferrer">System.Reflection.BindingFlags</a><br /><a href="https://docs.microsoft.com/dotnet/api/system.reflection.bindingflags" target="_blank" rel="noopener noreferrer">BindingFlags</a> 值的按位组合。</dd><dt>match</dt><dd>Type: <a href="https://docs.microsoft.com/dotnet/api/system.reflection.methodbase" target="_blank" rel="noopener noreferrer">System.Reflection.MethodBase</a>[]<br />用于匹配的候选方法集。</dd><dt>types</dt><dd>Type: <a href="https://docs.microsoft.com/dotnet/api/system.type" target="_blank" rel="noopener noreferrer">System.Type</a>[]<br />用于定位匹配方法的参数类型。</dd><dt>modifiers</dt><dd>Type: <a href="https://docs.microsoft.com/dotnet/api/system.reflection.parametermodifier" target="_blank" rel="noopener noreferrer">System.Reflection.ParameterModifier</a>[]<br />使绑定能够处理在其中修改了类型的参数签名的参数修饰符数组。</dd></dl>

#### 返回值
Type: <a href="https://docs.microsoft.com/dotnet/api/system.reflection.methodbase" target="_blank" rel="noopener noreferrer">MethodBase</a><br />如果找到，则为匹配的方法；否则为 `null`。

## Exceptions
&nbsp;<table><tr><th>异常</th><th>条件</th></tr><tr><td><a href="https://docs.microsoft.com/dotnet/api/system.argumentnullexception" target="_blank" rel="noopener noreferrer">ArgumentNullException</a></td><td>*match* 为 `null`。</td></tr><tr><td><a href="https://docs.microsoft.com/dotnet/api/system.argumentnullexception" target="_blank" rel="noopener noreferrer">ArgumentNullException</a></td><td>*types* 为 `null`。</td></tr><tr><td><a href="https://docs.microsoft.com/dotnet/api/system.argumentexception" target="_blank" rel="noopener noreferrer">ArgumentException</a></td><td>*match* 为空数组。</td></tr><tr><td><a href="https://docs.microsoft.com/dotnet/api/system.argumentexception" target="_blank" rel="noopener noreferrer">ArgumentException</a></td><td>*match* 中包含为 `null` 的元素。</td></tr><tr><td><a href="https://docs.microsoft.com/dotnet/api/system.reflection.ambiguousmatchexception" target="_blank" rel="noopener noreferrer">AmbiguousMatchException</a></td><td>*match* 包含多个与 *types* 匹配程度相同的方法。</td></tr></table>

## Remarks
此方法支持可选参数，可以通过为参数类型指定 <a href="https://docs.microsoft.com/dotnet/api/system.reflection.missing" target="_blank" rel="noopener noreferrer">Missing</a> 来表示使用可选参数。 或者为 *bindingAttr* 设置 <a href="https://docs.microsoft.com/dotnet/api/system.reflection.bindingflags" target="_blank" rel="noopener noreferrer">InvokeMethod</a>、 <a href="https://docs.microsoft.com/dotnet/api/system.reflection.bindingflags" target="_blank" rel="noopener noreferrer">CreateInstance</a>、<a href="https://docs.microsoft.com/dotnet/api/system.reflection.bindingflags" target="_blank" rel="noopener noreferrer">GetProperty</a> 或 <a href="https://docs.microsoft.com/dotnet/api/system.reflection.bindingflags" target="_blank" rel="noopener noreferrer">SetProperty</a> 之一，就可以直接省略掉可选参数对应的类型。

## 参见


#### Reference
<a href="T_Cyjb_Reflection_PowerBinder">PowerBinder 类</a><br /><a href="N_Cyjb_Reflection">Cyjb.Reflection 命名空间</a><br />