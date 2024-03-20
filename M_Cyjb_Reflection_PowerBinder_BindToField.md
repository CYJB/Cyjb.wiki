# PowerBinder.BindToField 方法 
 

基于指定的判据，从给定的字段集中选择一个字段。

**Namespace:**&nbsp;<a href="N_Cyjb_Reflection">Cyjb.Reflection</a><br />**Assembly:**&nbsp;Cyjb (in Cyjb.dll) Version: 1.0.23+7750dd8e971297c5fa962a3bee37fb78f72793f6

## 语法

**C#**<br />
``` C#
public override FieldInfo BindToField(
	BindingFlags bindingAttr,
	FieldInfo[] match,
	Object value,
	CultureInfo? culture
)
```


#### 参数
&nbsp;<dl><dt>bindingAttr</dt><dd>Type: <a href="https://docs.microsoft.com/dotnet/api/system.reflection.bindingflags" target="_blank" rel="noopener noreferrer">System.Reflection.BindingFlags</a><br /><a href="https://docs.microsoft.com/dotnet/api/system.reflection.bindingflags" target="_blank" rel="noopener noreferrer">BindingFlags</a> 值的按位组合。</dd><dt>match</dt><dd>Type: <a href="https://docs.microsoft.com/dotnet/api/system.reflection.fieldinfo" target="_blank" rel="noopener noreferrer">System.Reflection.FieldInfo</a>[]<br />用于匹配的候选字段集。<a href="T_Cyjb_Reflection_PowerBinder">PowerBinder</a> 的实现会更改此数组的顺序。</dd><dt>value</dt><dd>Type: <a href="https://docs.microsoft.com/dotnet/api/system.object" target="_blank" rel="noopener noreferrer">System.Object</a><br />用于定位匹配字段的字段值。</dd><dt>culture</dt><dd>Type: <a href="https://docs.microsoft.com/dotnet/api/system.globalization.cultureinfo" target="_blank" rel="noopener noreferrer">System.Globalization.CultureInfo</a><br />一个 <a href="https://docs.microsoft.com/dotnet/api/system.globalization.cultureinfo" target="_blank" rel="noopener noreferrer">CultureInfo</a> 实例，用于在强制类型的联编程序实现中控制数据类型强制。</dd></dl>

#### 返回值
Type: <a href="https://docs.microsoft.com/dotnet/api/system.reflection.fieldinfo" target="_blank" rel="noopener noreferrer">FieldInfo</a><br />匹配的字段。

## Exceptions
&nbsp;<table><tr><th>异常</th><th>条件</th></tr><tr><td><a href="https://docs.microsoft.com/dotnet/api/system.argumentnullexception" target="_blank" rel="noopener noreferrer">ArgumentNullException</a></td><td>*match* 为 `null`。</td></tr><tr><td><a href="https://docs.microsoft.com/dotnet/api/system.argumentexception" target="_blank" rel="noopener noreferrer">ArgumentException</a></td><td>*match* 为空数组。</td></tr><tr><td><a href="https://docs.microsoft.com/dotnet/api/system.argumentexception" target="_blank" rel="noopener noreferrer">ArgumentException</a></td><td>*match* 中包含为 `null` 的元素。</td></tr><tr><td><a href="https://docs.microsoft.com/dotnet/api/system.reflection.ambiguousmatchexception" target="_blank" rel="noopener noreferrer">AmbiguousMatchException</a></td><td>*match* 包含多个与 *value* 匹配程度相同的字段。</td></tr><tr><td><a href="https://docs.microsoft.com/dotnet/api/system.missingfieldexception" target="_blank" rel="noopener noreferrer">MissingFieldException</a></td><td>*bindingAttr* 包含 <a href="https://docs.microsoft.com/dotnet/api/system.reflection.bindingflags" target="_blank" rel="noopener noreferrer">SetField</a>，且 *match* 不包含任何可接受 *value* 的字段。</td></tr></table>

## 参见


#### Reference
<a href="T_Cyjb_Reflection_PowerBinder">PowerBinder 类</a><br /><a href="N_Cyjb_Reflection">Cyjb.Reflection 命名空间</a><br />