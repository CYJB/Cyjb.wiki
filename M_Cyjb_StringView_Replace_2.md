# StringView.Replace 方法 (String, String, Boolean, CultureInfo)
 

返回一个新的字符串视图，将当前字符串视图中的指定字符串替换为其它字符串。

**Namespace:**&nbsp;<a href="N_Cyjb">Cyjb</a><br />**Assembly:**&nbsp;Cyjb (in Cyjb.dll) Version: 1.0.21+202ead7fb57493a0899c8c3c14c250aa444a2685

## 语法

**C#**<br />
``` C#
public StringView Replace(
	string oldValue,
	string? newValue,
	bool ignoreCase,
	CultureInfo? culture
)
```


#### 参数
&nbsp;<dl><dt>oldValue</dt><dd>Type: <a href="https://docs.microsoft.com/dotnet/api/system.string" target="_blank" rel="noopener noreferrer">System.String</a><br />要替换的字符串。</dd><dt>newValue</dt><dd>Type: <a href="https://docs.microsoft.com/dotnet/api/system.string" target="_blank" rel="noopener noreferrer">System.String</a><br />要替换到的字符串。</dd><dt>ignoreCase</dt><dd>Type: <a href="https://docs.microsoft.com/dotnet/api/system.boolean" target="_blank" rel="noopener noreferrer">System.Boolean</a><br />比较时是否忽略大小写。</dd><dt>culture</dt><dd>Type: <a href="https://docs.microsoft.com/dotnet/api/system.globalization.cultureinfo" target="_blank" rel="noopener noreferrer">System.Globalization.CultureInfo</a><br />比较中要使用的区域性。如果为 `null`，则使用当前区域性。</dd></dl>

#### 返回值
Type: <a href="T_Cyjb_StringView">StringView</a><br />替换后的字符串视图。

## Exceptions
&nbsp;<table><tr><th>异常</th><th>条件</th></tr><tr><td><a href="https://docs.microsoft.com/dotnet/api/system.argumentnullexception" target="_blank" rel="noopener noreferrer">ArgumentNullException</a></td><td>*oldValue* 为 `null`。</td></tr><tr><td><a href="https://docs.microsoft.com/dotnet/api/system.argumentexception" target="_blank" rel="noopener noreferrer">ArgumentException</a></td><td>*oldValue* 为空字符串。</td></tr></table>

## 参见


#### Reference
<a href="T_Cyjb_StringView">StringView 结构</a><br /><a href="Overload_Cyjb_StringView_Replace">Replace 重载</a><br /><a href="N_Cyjb">Cyjb 命名空间</a><br />