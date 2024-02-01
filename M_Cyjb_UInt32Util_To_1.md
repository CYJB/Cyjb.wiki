# UInt32Util.To 方法 (UInt32, UInt32, Action(UInt32))
 

从当前值递增（递减）到指定值并执行操作。

**Namespace:**&nbsp;<a href="N_Cyjb">Cyjb</a><br />**Assembly:**&nbsp;Cyjb (in Cyjb.dll) Version: 1.0.21+202ead7fb57493a0899c8c3c14c250aa444a2685

## 语法

**C#**<br />
``` C#
public static void To(
	this uint source,
	uint destination,
	Action<uint> action
)
```


#### 参数
&nbsp;<dl><dt>source</dt><dd>Type: <a href="https://docs.microsoft.com/dotnet/api/system.uint32" target="_blank" rel="noopener noreferrer">System.UInt32</a><br />要执行操作的起始值。</dd><dt>destination</dt><dd>Type: <a href="https://docs.microsoft.com/dotnet/api/system.uint32" target="_blank" rel="noopener noreferrer">System.UInt32</a><br />要执行操作的目标值。</dd><dt>action</dt><dd>Type: <a href="https://docs.microsoft.com/dotnet/api/system.action-1" target="_blank" rel="noopener noreferrer">System.Action</a>(<a href="https://docs.microsoft.com/dotnet/api/system.uint32" target="_blank" rel="noopener noreferrer">UInt32</a>)<br />要执行的操作，参数为当前的值。</dd></dl>

#### 备注
在 Visual Basic 和 C# 中，这个方法可以当成为类型<a href="https://docs.microsoft.com/dotnet/api/system.uint32" target="_blank" rel="noopener noreferrer">UInt32</a>的实例方法来调用。在采用实例方法语法调用这个方法时，请省略第一个参数。请参考 <a href="https://docs.microsoft.com/dotnet/visual-basic/programming-guide/language-features/procedures/extension-methods" target="_blank" rel="noopener noreferrer">扩展方法 (Visual Basic)</a> 或 <a href="https://docs.microsoft.com/dotnet/csharp/programming-guide/classes-and-structs/extension-methods" target="_blank" rel="noopener noreferrer">扩展方法 (C# 编程指南)</a> 获取更多信息。

## 参见


#### Reference
<a href="T_Cyjb_UInt32Util">UInt32Util 类</a><br /><a href="Overload_Cyjb_UInt32Util_To">To 重载</a><br /><a href="N_Cyjb">Cyjb 命名空间</a><br />