# BaseConvert.ToString 方法 (UInt16, Int32)
 

将 `16` 位无符号整数的值转换为其指定基的等效字符串表示形式。

**Namespace:**&nbsp;<a href="N_Cyjb_Conversions">Cyjb.Conversions</a><br />**Assembly:**&nbsp;Cyjb (in Cyjb.dll) Version: 1.0.21+202ead7fb57493a0899c8c3c14c250aa444a2685

## 语法

**C#**<br />
``` C#
public static string ToString(
	this ushort value,
	int toBase
)
```


#### 参数
&nbsp;<dl><dt>value</dt><dd>Type: <a href="https://docs.microsoft.com/dotnet/api/system.uint16" target="_blank" rel="noopener noreferrer">System.UInt16</a><br />要转换的 `16` 位无符号整数。</dd><dt>toBase</dt><dd>Type: <a href="https://docs.microsoft.com/dotnet/api/system.int32" target="_blank" rel="noopener noreferrer">System.Int32</a><br />返回值的基数，必须位于 `2` 到 `36` 之间。</dd></dl>

#### 返回值
Type: <a href="https://docs.microsoft.com/dotnet/api/system.string" target="_blank" rel="noopener noreferrer">String</a><br />以 *toBase* 为基的 *value* 的字符串表示形式。

#### 备注
在 Visual Basic 和 C# 中，这个方法可以当成为类型<a href="https://docs.microsoft.com/dotnet/api/system.uint16" target="_blank" rel="noopener noreferrer">UInt16</a>的实例方法来调用。在采用实例方法语法调用这个方法时，请省略第一个参数。请参考 <a href="https://docs.microsoft.com/dotnet/visual-basic/programming-guide/language-features/procedures/extension-methods" target="_blank" rel="noopener noreferrer">扩展方法 (Visual Basic)</a> 或 <a href="https://docs.microsoft.com/dotnet/csharp/programming-guide/classes-and-structs/extension-methods" target="_blank" rel="noopener noreferrer">扩展方法 (C# 编程指南)</a> 获取更多信息。

## Exceptions
&nbsp;<table><tr><th>异常</th><th>条件</th></tr><tr><td><a href="https://docs.microsoft.com/dotnet/api/system.argumentexception" target="_blank" rel="noopener noreferrer">ArgumentException</a></td><td>*toBase* 不是 `2` 到 `36` 之间的数字。</td></tr></table>

## 参见


#### Reference
<a href="T_Cyjb_Conversions_BaseConvert">BaseConvert 类</a><br /><a href="Overload_Cyjb_Conversions_BaseConvert_ToString">ToString 重载</a><br /><a href="N_Cyjb_Conversions">Cyjb.Conversions 命名空间</a><br />