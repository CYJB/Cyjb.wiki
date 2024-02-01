# TypeUtil.PowerDelegate 方法 (Type, String, Type, Object, BindingFlags)
 

使用指定的第一个参数，创建用于表示指定静态或实例成员的指定类型的委托。

**Namespace:**&nbsp;<a href="N_Cyjb">Cyjb</a><br />**Assembly:**&nbsp;Cyjb (in Cyjb.dll) Version: 1.0.21+202ead7fb57493a0899c8c3c14c250aa444a2685

## 语法

**C#**<br />
``` C#
public static Delegate? PowerDelegate(
	this Type type,
	string name,
	Type delegateType,
	Object? firstArgument,
	BindingFlags flags = BindingFlags.Default
)
```


#### 参数
&nbsp;<dl><dt>type</dt><dd>Type: <a href="https://docs.microsoft.com/dotnet/api/system.type" target="_blank" rel="noopener noreferrer">System.Type</a><br />要创建委托的类型。</dd><dt>name</dt><dd>Type: <a href="https://docs.microsoft.com/dotnet/api/system.string" target="_blank" rel="noopener noreferrer">System.String</a><br />要创建委托的构造函数、方法、属性或字段成员的名称。</dd><dt>delegateType</dt><dd>Type: <a href="https://docs.microsoft.com/dotnet/api/system.type" target="_blank" rel="noopener noreferrer">System.Type</a><br />要创建的委托类型。</dd><dt>firstArgument</dt><dd>Type: <a href="https://docs.microsoft.com/dotnet/api/system.object" target="_blank" rel="noopener noreferrer">System.Object</a><br />如果是实例成员（非构造函数），则作为委托要绑定到的对象； 否则将作为方法的第一个参数。</dd><dt>flags (Optional)</dt><dd>Type: <a href="https://docs.microsoft.com/dotnet/api/system.reflection.bindingflags" target="_blank" rel="noopener noreferrer">System.Reflection.BindingFlags</a><br />指示如何搜索成员的枚举值，默认会搜索全部公共成员。</dd></dl>

#### 返回值
Type: <a href="https://docs.microsoft.com/dotnet/api/system.delegate" target="_blank" rel="noopener noreferrer">Delegate</a><br />指定类型的委托，表示访问指定的静态或实例成员。如果无法绑定 *name*， 则为 `null`。

#### 备注
在 Visual Basic 和 C# 中，这个方法可以当成为类型<a href="https://docs.microsoft.com/dotnet/api/system.type" target="_blank" rel="noopener noreferrer">Type</a>的实例方法来调用。在采用实例方法语法调用这个方法时，请省略第一个参数。请参考 <a href="https://docs.microsoft.com/dotnet/visual-basic/programming-guide/language-features/procedures/extension-methods" target="_blank" rel="noopener noreferrer">扩展方法 (Visual Basic)</a> 或 <a href="https://docs.microsoft.com/dotnet/csharp/programming-guide/classes-and-structs/extension-methods" target="_blank" rel="noopener noreferrer">扩展方法 (C# 编程指南)</a> 获取更多信息。

## Exceptions
&nbsp;<table><tr><th>异常</th><th>条件</th></tr><tr><td><a href="https://docs.microsoft.com/dotnet/api/system.argumentnullexception" target="_blank" rel="noopener noreferrer">ArgumentNullException</a></td><td>*type* 为 `null`。</td></tr><tr><td><a href="https://docs.microsoft.com/dotnet/api/system.argumentnullexception" target="_blank" rel="noopener noreferrer">ArgumentNullException</a></td><td>*delegateType* 为 `null`。</td></tr><tr><td><a href="https://docs.microsoft.com/dotnet/api/system.argumentexception" target="_blank" rel="noopener noreferrer">ArgumentException</a></td><td>*delegateType* 不是委托类型。</td></tr><tr><td><a href="https://docs.microsoft.com/dotnet/api/system.argumentnullexception" target="_blank" rel="noopener noreferrer">ArgumentNullException</a></td><td>*name* 为 `null`。</td></tr><tr><td><a href="https://docs.microsoft.com/dotnet/api/system.methodaccessexception" target="_blank" rel="noopener noreferrer">MethodAccessException</a></td><td>调用方无权访问 *name*。</td></tr></table>

## Remarks
如果是实例方法（非构造函数），需要将实例对象作为委托的第一个参数。 支持参数的强制类型转换，参数声明可以与实际类型不同。

## 参见


#### Reference
<a href="T_Cyjb_TypeUtil">TypeUtil 类</a><br /><a href="Overload_Cyjb_TypeUtil_PowerDelegate">PowerDelegate 重载</a><br /><a href="N_Cyjb">Cyjb 命名空间</a><br />