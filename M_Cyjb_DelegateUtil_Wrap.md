# DelegateUtil.Wrap 方法 (Delegate, Type)
 

将指定的委托包装为指定类型，支持对参数进行强制类型转换。

**Namespace:**&nbsp;<a href="N_Cyjb">Cyjb</a><br />**Assembly:**&nbsp;Cyjb (in Cyjb.dll) Version: 1.0.21+202ead7fb57493a0899c8c3c14c250aa444a2685

## 语法

**C#**<br />
``` C#
public static Delegate? Wrap(
	this Delegate dlg,
	Type delegateType
)
```


#### 参数
&nbsp;<dl><dt>dlg</dt><dd>Type: <a href="https://docs.microsoft.com/dotnet/api/system.delegate" target="_blank" rel="noopener noreferrer">System.Delegate</a><br />要被包装的委托。</dd><dt>delegateType</dt><dd>Type: <a href="https://docs.microsoft.com/dotnet/api/system.type" target="_blank" rel="noopener noreferrer">System.Type</a><br />要包装为的委托的类型。</dd></dl>

#### 返回值
Type: <a href="https://docs.microsoft.com/dotnet/api/system.delegate" target="_blank" rel="noopener noreferrer">Delegate</a><br />指定类型的委托，其包装了 *dlg*。 如果参数个数不同，或者参数间不能执行强制类型转换，则为 `null`。

#### 备注
在 Visual Basic 和 C# 中，这个方法可以当成为类型<a href="https://docs.microsoft.com/dotnet/api/system.delegate" target="_blank" rel="noopener noreferrer">Delegate</a>的实例方法来调用。在采用实例方法语法调用这个方法时，请省略第一个参数。请参考 <a href="https://docs.microsoft.com/dotnet/visual-basic/programming-guide/language-features/procedures/extension-methods" target="_blank" rel="noopener noreferrer">扩展方法 (Visual Basic)</a> 或 <a href="https://docs.microsoft.com/dotnet/csharp/programming-guide/classes-and-structs/extension-methods" target="_blank" rel="noopener noreferrer">扩展方法 (C# 编程指南)</a> 获取更多信息。

## Exceptions
&nbsp;<table><tr><th>异常</th><th>条件</th></tr><tr><td><a href="https://docs.microsoft.com/dotnet/api/system.argumentnullexception" target="_blank" rel="noopener noreferrer">ArgumentNullException</a></td><td>*dlg* 为 `null`。</td></tr><tr><td><a href="https://docs.microsoft.com/dotnet/api/system.argumentnullexception" target="_blank" rel="noopener noreferrer">ArgumentNullException</a></td><td>*delegateType* 为 `null`。</td></tr><tr><td><a href="https://docs.microsoft.com/dotnet/api/system.argumentexception" target="_blank" rel="noopener noreferrer">ArgumentException</a></td><td>*delegateType* 不是委托类型。</td></tr><tr><td><a href="https://docs.microsoft.com/dotnet/api/system.methodaccessexception" target="_blank" rel="noopener noreferrer">MethodAccessException</a></td><td>调用方无权访问成员。</td></tr></table>

## 参见


#### Reference
<a href="T_Cyjb_DelegateUtil">DelegateUtil 类</a><br /><a href="Overload_Cyjb_DelegateUtil_Wrap">Wrap 重载</a><br /><a href="N_Cyjb">Cyjb 命名空间</a><br />