# StringView.Concat 方法 (IEnumerable(StringView))
 

连接指定字符串视图的数组。

**Namespace:**&nbsp;<a href="N_Cyjb">Cyjb</a><br />**Assembly:**&nbsp;Cyjb (in Cyjb.dll) Version: 1.0.21+202ead7fb57493a0899c8c3c14c250aa444a2685

## 语法

**C#**<br />
``` C#
public static StringView Concat(
	IEnumerable<StringView> texts
)
```


#### 参数
&nbsp;<dl><dt>texts</dt><dd>Type: <a href="https://docs.microsoft.com/dotnet/api/system.collections.generic.ienumerable-1" target="_blank" rel="noopener noreferrer">System.Collections.Generic.IEnumerable</a>(<a href="T_Cyjb_StringView">StringView</a>)<br />要连接的符串视图数组。</dd></dl>

#### 返回值
Type: <a href="T_Cyjb_StringView">StringView</a><br />多个字符串视图连接后的字符串。根据参数的不同可能会创建新的字符串。

## Exceptions
&nbsp;<table><tr><th>异常</th><th>条件</th></tr><tr><td><a href="https://docs.microsoft.com/dotnet/api/system.argumentnullexception" target="_blank" rel="noopener noreferrer">ArgumentNullException</a></td><td>*texts* 为 `null`。</td></tr></table>

## 参见


#### Reference
<a href="T_Cyjb_StringView">StringView 结构</a><br /><a href="Overload_Cyjb_StringView_Concat">Concat 重载</a><br /><a href="N_Cyjb">Cyjb 命名空间</a><br />