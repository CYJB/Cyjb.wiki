# StringView.Split 方法 (String, Int32, StringSplitOptions)
 

使用指定的分隔符将字符串视图拆分为子字符串视图。

**Namespace:**&nbsp;<a href="N_Cyjb">Cyjb</a><br />**Assembly:**&nbsp;Cyjb (in Cyjb.dll) Version: 1.0.23+7750dd8e971297c5fa962a3bee37fb78f72793f6

## 语法

**C#**<br />
``` C#
public StringView[] Split(
	string? separator,
	int count,
	StringSplitOptions options = StringSplitOptions.None
)
```


#### 参数
&nbsp;<dl><dt>separator</dt><dd>Type: <a href="https://docs.microsoft.com/dotnet/api/system.string" target="_blank" rel="noopener noreferrer">System.String</a><br />分割字符的字符串。</dd><dt>count</dt><dd>Type: <a href="https://docs.microsoft.com/dotnet/api/system.int32" target="_blank" rel="noopener noreferrer">System.Int32</a><br />要返回的子字符串视图的最大数量。</dd><dt>options (Optional)</dt><dd>Type: <a href="https://learn.microsoft.com/dotnet/api/system.stringsplitoptions" target="_blank" rel="noopener noreferrer">System.StringSplitOptions</a><br />拆分字符串视图的选项。</dd></dl>

#### 返回值
Type: <a href="T_Cyjb_StringView">StringView</a>[]<br />拆分后的子字符串视图。

## Exceptions
&nbsp;<table><tr><th>异常</th><th>条件</th></tr><tr><td><a href="https://docs.microsoft.com/dotnet/api/system.argumentoutofrangeexception" target="_blank" rel="noopener noreferrer">ArgumentOutOfRangeException</a></td><td>*count* 小于 0。</td></tr></table>

## 参见


#### Reference
<a href="T_Cyjb_StringView">StringView 结构</a><br /><a href="Overload_Cyjb_StringView_Split">Split 重载</a><br /><a href="N_Cyjb">Cyjb 命名空间</a><br />