# PropertyInfoUtil.PowerDelegate 方法 (PropertyInfo, Type, Object)
 

使用指定的第一个参数，创建用于表示指定静态或实例属性的指定类型的委托。

**Namespace:**&nbsp;<a href="N_Cyjb_Reflection">Cyjb.Reflection</a><br />**Assembly:**&nbsp;Cyjb (in Cyjb.dll) Version: 1.0.23+7750dd8e971297c5fa962a3bee37fb78f72793f6

## 语法

**C#**<br />
``` C#
public static Delegate? PowerDelegate(
	this PropertyInfo property,
	Type delegateType,
	Object? firstArgument
)
```


#### 参数
&nbsp;<dl><dt>property</dt><dd>Type: <a href="https://docs.microsoft.com/dotnet/api/system.reflection.propertyinfo" target="_blank" rel="noopener noreferrer">System.Reflection.PropertyInfo</a><br />描述委托要表示的静态或实例属性的 <a href="https://docs.microsoft.com/dotnet/api/system.reflection.propertyinfo" target="_blank" rel="noopener noreferrer">PropertyInfo</a>。</dd><dt>delegateType</dt><dd>Type: <a href="https://docs.microsoft.com/dotnet/api/system.type" target="_blank" rel="noopener noreferrer">System.Type</a><br />要创建的委托类型。</dd><dt>firstArgument</dt><dd>Type: <a href="https://docs.microsoft.com/dotnet/api/system.object" target="_blank" rel="noopener noreferrer">System.Object</a><br />如果是实例属性，则作为委托要绑定到的对象；否则将作为属性的第一个参数。</dd></dl>

#### 返回值
Type: <a href="https://docs.microsoft.com/dotnet/api/system.delegate" target="_blank" rel="noopener noreferrer">Delegate</a><br />指定类型的委托，表示访问指定的静态或实例属性。如果无法绑定，则为 `null`。

#### 备注
在 Visual Basic 和 C# 中，这个方法可以当成为类型<a href="https://docs.microsoft.com/dotnet/api/system.reflection.propertyinfo" target="_blank" rel="noopener noreferrer">PropertyInfo</a>的实例方法来调用。在采用实例方法语法调用这个方法时，请省略第一个参数。请参考 <a href="https://docs.microsoft.com/dotnet/visual-basic/programming-guide/language-features/procedures/extension-methods" target="_blank" rel="noopener noreferrer">扩展方法 (Visual Basic)</a> 或 <a href="https://docs.microsoft.com/dotnet/csharp/programming-guide/classes-and-structs/extension-methods" target="_blank" rel="noopener noreferrer">扩展方法 (C# 编程指南)</a> 获取更多信息。

## Exceptions
&nbsp;<table><tr><th>异常</th><th>条件</th></tr><tr><td><a href="https://docs.microsoft.com/dotnet/api/system.argumentnullexception" target="_blank" rel="noopener noreferrer">ArgumentNullException</a></td><td>*property* 为 `null`。</td></tr><tr><td><a href="https://docs.microsoft.com/dotnet/api/system.argumentnullexception" target="_blank" rel="noopener noreferrer">ArgumentNullException</a></td><td>*delegateType* 为 `null`。</td></tr><tr><td><a href="https://docs.microsoft.com/dotnet/api/system.argumentexception" target="_blank" rel="noopener noreferrer">ArgumentException</a></td><td>*delegateType* 不是委托类型。</td></tr><tr><td><a href="https://docs.microsoft.com/dotnet/api/system.methodaccessexception" target="_blank" rel="noopener noreferrer">MethodAccessException</a></td><td>调用方无权访问 *property*。</td></tr></table>

## Remarks
如果委托具有返回值，则认为是获取属性，否则认为是设置属性。 支持参数的强制类型转换，参数声明可以与实际类型不同。

## 参见


#### Reference
<a href="T_Cyjb_Reflection_PropertyInfoUtil">PropertyInfoUtil 类</a><br /><a href="Overload_Cyjb_Reflection_PropertyInfoUtil_PowerDelegate">PowerDelegate 重载</a><br /><a href="N_Cyjb_Reflection">Cyjb.Reflection 命名空间</a><br />