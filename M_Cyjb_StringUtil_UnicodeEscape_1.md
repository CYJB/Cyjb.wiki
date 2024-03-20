# StringUtil.UnicodeEscape 方法 (ReadOnlySpan(Char), Boolean)
 

返回当前字符串的 Unicode 转义字符串。

**Namespace:**&nbsp;<a href="N_Cyjb">Cyjb</a><br />**Assembly:**&nbsp;Cyjb (in Cyjb.dll) Version: 1.0.23+7750dd8e971297c5fa962a3bee37fb78f72793f6

## 语法

**C#**<br />
``` C#
public static string UnicodeEscape(
	this ReadOnlySpan<char> str,
	bool escapeVisibleUnicode = true
)
```


#### 参数
&nbsp;<dl><dt>str</dt><dd>Type: <a href="https://docs.microsoft.com/dotnet/api/system.readonlyspan-1" target="_blank" rel="noopener noreferrer">System.ReadOnlySpan</a>(<a href="https://docs.microsoft.com/dotnet/api/system.char" target="_blank" rel="noopener noreferrer">Char</a>)<br />要进行转义的字符串。</dd><dt>escapeVisibleUnicode (Optional)</dt><dd>Type: <a href="https://docs.microsoft.com/dotnet/api/system.boolean" target="_blank" rel="noopener noreferrer">System.Boolean</a><br />是否转义可见的 Unicode 字符，默认为 `true`。</dd></dl>

#### 返回值
Type: <a href="https://docs.microsoft.com/dotnet/api/system.string" target="_blank" rel="noopener noreferrer">String</a><br />转义后的字符串。

#### 备注
在 Visual Basic 和 C# 中，这个方法可以当成为类型<a href="https://docs.microsoft.com/dotnet/api/system.readonlyspan-1" target="_blank" rel="noopener noreferrer">ReadOnlySpan</a>(<a href="https://docs.microsoft.com/dotnet/api/system.char" target="_blank" rel="noopener noreferrer">Char</a>)的实例方法来调用。在采用实例方法语法调用这个方法时，请省略第一个参数。请参考 <a href="https://docs.microsoft.com/dotnet/visual-basic/programming-guide/language-features/procedures/extension-methods" target="_blank" rel="noopener noreferrer">扩展方法 (Visual Basic)</a> 或 <a href="https://docs.microsoft.com/dotnet/csharp/programming-guide/classes-and-structs/extension-methods" target="_blank" rel="noopener noreferrer">扩展方法 (C# 编程指南)</a> 获取更多信息。

## Remarks

对于 ASCII 可见字符（从 0x20 空格到 0x7E ~ 符号），不会发生改变。

对于某些特殊字符（\0, \, \a, \b, \f, \n, \r, \t, \v），会替换为其转义形式。

对于其它字符，会替换为其十六进制转义形式（\u0000）。


## 参见


#### Reference
<a href="T_Cyjb_StringUtil">StringUtil 类</a><br /><a href="Overload_Cyjb_StringUtil_UnicodeEscape">UnicodeEscape 重载</a><br /><a href="N_Cyjb">Cyjb 命名空间</a><br />