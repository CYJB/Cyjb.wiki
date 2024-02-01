# BaseConvert.ToUInt16 方法 
 

将指定基的数字的字符串表示形式转换为等效的 `16` 位无符号整数。

**Namespace:**&nbsp;<a href="N_Cyjb_Conversions">Cyjb.Conversions</a><br />**Assembly:**&nbsp;Cyjb (in Cyjb.dll) Version: 1.0.21+202ead7fb57493a0899c8c3c14c250aa444a2685

## 语法

**C#**<br />
``` C#
public static ushort ToUInt16(
	ReadOnlySpan<char> value,
	int fromBase
)
```


#### 参数
&nbsp;<dl><dt>value</dt><dd>Type: <a href="https://docs.microsoft.com/dotnet/api/system.readonlyspan-1" target="_blank" rel="noopener noreferrer">System.ReadOnlySpan</a>(<a href="https://docs.microsoft.com/dotnet/api/system.char" target="_blank" rel="noopener noreferrer">Char</a>)<br />包含要转换的数字的字符串，使用不区分大小写的字母表示大于 `10` 的数。</dd><dt>fromBase</dt><dd>Type: <a href="https://docs.microsoft.com/dotnet/api/system.int32" target="_blank" rel="noopener noreferrer">System.Int32</a><br />*value* 中数字的基数，它必须位于 `2` 到 `36` 之间。</dd></dl>

#### 返回值
Type: <a href="https://docs.microsoft.com/dotnet/api/system.uint16" target="_blank" rel="noopener noreferrer">UInt16</a><br />与 *value* 中数字等效的 `16` 位无符号整数， 如果 *value* 为 `null`，则为 `0`（零）。

## Exceptions
&nbsp;<table><tr><th>异常</th><th>条件</th></tr><tr><td><a href="https://docs.microsoft.com/dotnet/api/system.argumentexception" target="_blank" rel="noopener noreferrer">ArgumentException</a></td><td>*fromBase* 不是 `2` 到 `36` 之间的数字。</td></tr><tr><td><a href="https://docs.microsoft.com/dotnet/api/system.argumentexception" target="_blank" rel="noopener noreferrer">ArgumentException</a></td><td>*value* 表示一个非 `10` 为基的有符号数， 但前面带一个负号。</td></tr><tr><td><a href="https://docs.microsoft.com/dotnet/api/system.formatexception" target="_blank" rel="noopener noreferrer">FormatException</a></td><td>*value* 包含的一个字符不是 *fromBase* 指定的基中的有效数字。如果 *value* 中的第一个字符无效，异常消息则指示没有可转换的数字； 否则，该消息将指示 *value* 包含无效的尾随字符。</td></tr><tr><td><a href="https://docs.microsoft.com/dotnet/api/system.overflowexception" target="_blank" rel="noopener noreferrer">OverflowException</a></td><td>*value* 表示小于 <a href="https://docs.microsoft.com/dotnet/api/system.uint16.minvalue" target="_blank" rel="noopener noreferrer">MinValue</a> 或大于 <a href="https://docs.microsoft.com/dotnet/api/system.uint16.maxvalue" target="_blank" rel="noopener noreferrer">MaxValue</a> 的数字。</td></tr></table>

## 参见


#### Reference
<a href="T_Cyjb_Conversions_BaseConvert">BaseConvert 类</a><br /><a href="N_Cyjb_Conversions">Cyjb.Conversions 命名空间</a><br />