# CharSet.AddIgnoreCase 方法 (Char, Char, CultureInfo)
 

将指定字符范围及其相应的大/小写字母添加到当前集合中。

**Namespace:**&nbsp;<a href="N_Cyjb_Collections">Cyjb.Collections</a><br />**Assembly:**&nbsp;Cyjb (in Cyjb.dll) Version: 1.0.23+7750dd8e971297c5fa962a3bee37fb78f72793f6

## 语法

**C#**<br />
``` C#
public bool AddIgnoreCase(
	char start,
	char end,
	CultureInfo? culture = null
)
```


#### 参数
&nbsp;<dl><dt>start</dt><dd>Type: <a href="https://docs.microsoft.com/dotnet/api/system.char" target="_blank" rel="noopener noreferrer">System.Char</a><br />要添加到当前集合的字符范围起始（包含）。</dd><dt>end</dt><dd>Type: <a href="https://docs.microsoft.com/dotnet/api/system.char" target="_blank" rel="noopener noreferrer">System.Char</a><br />要添加到当前集合的字符范围结束（包含）。</dd><dt>culture (Optional)</dt><dd>Type: <a href="https://docs.microsoft.com/dotnet/api/system.globalization.cultureinfo" target="_blank" rel="noopener noreferrer">System.Globalization.CultureInfo</a><br />大小写转换使用的区域信息。</dd></dl>

#### 返回值
Type: <a href="https://docs.microsoft.com/dotnet/api/system.boolean" target="_blank" rel="noopener noreferrer">Boolean</a><br />如果该字符范围内的<b>任何</b>大/小写字符已添加到集合内，则为 `true`； 如果该字符范围已全部在集合内，则为 `false`。

## Exceptions
&nbsp;<table><tr><th>异常</th><th>条件</th></tr><tr><td><a href="https://docs.microsoft.com/dotnet/api/system.argumentoutofrangeexception" target="_blank" rel="noopener noreferrer">ArgumentOutOfRangeException</a></td><td>字符范围的起始大于结束。</td></tr></table>

## 参见


#### Reference
<a href="T_Cyjb_Collections_CharSet">CharSet 类</a><br /><a href="Overload_Cyjb_Collections_CharSet_AddIgnoreCase">AddIgnoreCase 重载</a><br /><a href="N_Cyjb_Collections">Cyjb.Collections 命名空间</a><br />