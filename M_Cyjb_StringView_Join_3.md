# StringView.Join 方法 (String, StringView[])
 

连接字符串视图数组，每个成员之间使用指定的分隔符。

**Namespace:**&nbsp;<a href="N_Cyjb">Cyjb</a><br />**Assembly:**&nbsp;Cyjb (in Cyjb.dll) Version: 1.0.23+7750dd8e971297c5fa962a3bee37fb78f72793f6

## 语法

**C#**<br />
``` C#
public static StringView Join(
	string? separator,
	params StringView[] texts
)
```


#### 参数
&nbsp;<dl><dt>separator</dt><dd>Type: <a href="https://docs.microsoft.com/dotnet/api/system.string" target="_blank" rel="noopener noreferrer">System.String</a><br />用作分隔符的字符。</dd><dt>texts</dt><dd>Type: <a href="T_Cyjb_StringView">Cyjb.StringView</a>[]<br />要连接的字符串视图数组。</dd></dl>

#### 返回值
Type: <a href="T_Cyjb_StringView">StringView</a><br />连接结果。根据参数的不同可能会创建新的字符串。

## Exceptions
&nbsp;<table><tr><th>异常</th><th>条件</th></tr><tr><td><a href="https://docs.microsoft.com/dotnet/api/system.argumentnullexception" target="_blank" rel="noopener noreferrer">ArgumentNullException</a></td><td>*texts* 为 `null`。</td></tr><tr><td><a href="https://learn.microsoft.com/dotnet/api/system.outofmemoryexception" target="_blank" rel="noopener noreferrer">OutOfMemoryException</a></td><td>内存不足。</td></tr></table>

## 参见


#### Reference
<a href="T_Cyjb_StringView">StringView 结构</a><br /><a href="Overload_Cyjb_StringView_Join">Join 重载</a><br /><a href="N_Cyjb">Cyjb 命名空间</a><br />