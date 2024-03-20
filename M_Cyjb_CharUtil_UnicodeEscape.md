# CharUtil.UnicodeEscape 方法 
 

返回当前字符的 Unicode 转义字符串。

**Namespace:**&nbsp;<a href="N_Cyjb">Cyjb</a><br />**Assembly:**&nbsp;Cyjb (in Cyjb.dll) Version: 1.0.23+7750dd8e971297c5fa962a3bee37fb78f72793f6

## 语法

**C#**<br />
``` C#
public static string UnicodeEscape(
	this char ch,
	bool escapeVisibleUnicode = true
)
```


#### 参数
&nbsp;<dl><dt>ch</dt><dd>Type: <a href="https://docs.microsoft.com/dotnet/api/system.char" target="_blank" rel="noopener noreferrer">System.Char</a><br />要获取转义字符串的字符。</dd><dt>escapeVisibleUnicode (Optional)</dt><dd>Type: <a href="https://docs.microsoft.com/dotnet/api/system.boolean" target="_blank" rel="noopener noreferrer">System.Boolean</a><br />是否转义可见的 Unicode 字符，默认为 `true`。</dd></dl>

#### 返回值
Type: <a href="https://docs.microsoft.com/dotnet/api/system.string" target="_blank" rel="noopener noreferrer">String</a><br />字符的转义字符串，如果无需转义则返回原始字符。

#### 备注
在 Visual Basic 和 C# 中，这个方法可以当成为类型<a href="https://docs.microsoft.com/dotnet/api/system.char" target="_blank" rel="noopener noreferrer">Char</a>的实例方法来调用。在采用实例方法语法调用这个方法时，请省略第一个参数。请参考 <a href="https://docs.microsoft.com/dotnet/visual-basic/programming-guide/language-features/procedures/extension-methods" target="_blank" rel="noopener noreferrer">扩展方法 (Visual Basic)</a> 或 <a href="https://docs.microsoft.com/dotnet/csharp/programming-guide/classes-and-structs/extension-methods" target="_blank" rel="noopener noreferrer">扩展方法 (C# 编程指南)</a> 获取更多信息。

## Remarks

对于 ASCII 可见字符（从 0x20 空格到 0x7E ~ 符号），会返回原始字符。

对于某些特殊字符（\0, \, \a, \b, \f, \n, \r, \t, \v）以及自定义的字符，会返回其转义形式。

对于其它字符，会返回其十六进制转义形式（\u0000）。


## 参见


#### Reference
<a href="T_Cyjb_CharUtil">CharUtil 类</a><br /><a href="N_Cyjb">Cyjb 命名空间</a><br />