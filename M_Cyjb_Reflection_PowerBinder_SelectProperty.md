# PowerBinder.SelectProperty 方法 
 

基于参数类型，从给定的属性集中选择一个属性。

**Namespace:**&nbsp;<a href="N_Cyjb_Reflection">Cyjb.Reflection</a><br />**Assembly:**&nbsp;Cyjb (in Cyjb.dll) Version: 1.0.21+202ead7fb57493a0899c8c3c14c250aa444a2685

## 语法

**C#**<br />
``` C#
public override PropertyInfo? SelectProperty(
	BindingFlags bindingAttr,
	PropertyInfo[] match,
	Type? returnType,
	Type[]? indexes,
	ParameterModifier[]? modifiers
)
```


#### 参数
&nbsp;<dl><dt>bindingAttr</dt><dd>Type: <a href="https://docs.microsoft.com/dotnet/api/system.reflection.bindingflags" target="_blank" rel="noopener noreferrer">System.Reflection.BindingFlags</a><br /><a href="https://docs.microsoft.com/dotnet/api/system.reflection.bindingflags" target="_blank" rel="noopener noreferrer">BindingFlags</a> 值的按位组合。</dd><dt>match</dt><dd>Type: <a href="https://docs.microsoft.com/dotnet/api/system.reflection.propertyinfo" target="_blank" rel="noopener noreferrer">System.Reflection.PropertyInfo</a>[]<br />用于匹配的候选属性集。</dd><dt>returnType</dt><dd>Type: <a href="https://docs.microsoft.com/dotnet/api/system.type" target="_blank" rel="noopener noreferrer">System.Type</a><br />匹配属性必须具有的返回值。</dd><dt>indexes</dt><dd>Type: <a href="https://docs.microsoft.com/dotnet/api/system.type" target="_blank" rel="noopener noreferrer">System.Type</a>[]<br />所搜索的属性的索引类型。</dd><dt>modifiers</dt><dd>Type: <a href="https://docs.microsoft.com/dotnet/api/system.reflection.parametermodifier" target="_blank" rel="noopener noreferrer">System.Reflection.ParameterModifier</a>[]<br />使绑定能够处理在其中修改了类型的参数签名的参数修饰符数组。</dd></dl>

#### 返回值
Type: <a href="https://docs.microsoft.com/dotnet/api/system.reflection.propertyinfo" target="_blank" rel="noopener noreferrer">PropertyInfo</a><br />如果找到，则为匹配的属性；否则为 `null`。

## Exceptions
&nbsp;<table><tr><th>异常</th><th>条件</th></tr><tr><td><a href="https://docs.microsoft.com/dotnet/api/system.argumentnullexception" target="_blank" rel="noopener noreferrer">ArgumentNullException</a></td><td>*match* 为 `null`。</td></tr><tr><td><a href="https://docs.microsoft.com/dotnet/api/system.argumentnullexception" target="_blank" rel="noopener noreferrer">ArgumentNullException</a></td><td>*returnType* 为 `null`。</td></tr><tr><td><a href="https://docs.microsoft.com/dotnet/api/system.argumentexception" target="_blank" rel="noopener noreferrer">ArgumentException</a></td><td>*match* 为空数组。</td></tr><tr><td><a href="https://docs.microsoft.com/dotnet/api/system.argumentexception" target="_blank" rel="noopener noreferrer">ArgumentException</a></td><td>*match* 中包含为 `null` 的元素。</td></tr><tr><td><a href="https://docs.microsoft.com/dotnet/api/system.reflection.ambiguousmatchexception" target="_blank" rel="noopener noreferrer">AmbiguousMatchException</a></td><td>*match* 包含多个与 *returnType* 匹配程度相同的方法。</td></tr></table>

## 参见


#### Reference
<a href="T_Cyjb_Reflection_PowerBinder">PowerBinder 类</a><br /><a href="N_Cyjb_Reflection">Cyjb.Reflection 命名空间</a><br />