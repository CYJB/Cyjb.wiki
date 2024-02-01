# StringView.Remove 方法 (Int32, Int32)
 

返回删除当前字符串视图中指定位置之后指定个数字符的新字符串视图。

**Namespace:**&nbsp;<a href="N_Cyjb">Cyjb</a><br />**Assembly:**&nbsp;Cyjb (in Cyjb.dll) Version: 1.0.21+202ead7fb57493a0899c8c3c14c250aa444a2685

## 语法

**C#**<br />
``` C#
public StringView Remove(
	int startIndex,
	int count
)
```


#### 参数
&nbsp;<dl><dt>startIndex</dt><dd>Type: <a href="https://docs.microsoft.com/dotnet/api/system.int32" target="_blank" rel="noopener noreferrer">System.Int32</a><br />要开始删除字符的索引。</dd><dt>count</dt><dd>Type: <a href="https://docs.microsoft.com/dotnet/api/system.int32" target="_blank" rel="noopener noreferrer">System.Int32</a><br />要删除的字符串个数。</dd></dl>

#### 返回值
Type: <a href="T_Cyjb_StringView">StringView</a><br />删除指定字符之后的新字符串视图。

## Exceptions
&nbsp;<table><tr><th>异常</th><th>条件</th></tr><tr><td><a href="https://docs.microsoft.com/dotnet/api/system.argumentoutofrangeexception" target="_blank" rel="noopener noreferrer">ArgumentOutOfRangeException</a></td><td>*startIndex* 小于 `0`。</td></tr><tr><td><a href="https://docs.microsoft.com/dotnet/api/system.argumentoutofrangeexception" target="_blank" rel="noopener noreferrer">ArgumentOutOfRangeException</a></td><td>`startIndex + count` 不表示当前字符串视图中的有效位置。</td></tr></table>

## 参见


#### Reference
<a href="T_Cyjb_StringView">StringView 结构</a><br /><a href="Overload_Cyjb_StringView_Remove">Remove 重载</a><br /><a href="N_Cyjb">Cyjb 命名空间</a><br />