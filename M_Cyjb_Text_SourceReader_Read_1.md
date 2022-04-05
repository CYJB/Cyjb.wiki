# SourceReader.Read 方法 (Int32)
 

读取文本读取器中之后的 *idx* 索引的字符，并使该字符的位置提升。 `Read(0)` 等价于 <a href="M_Cyjb_Text_SourceReader_Read">Read()</a>。

**Namespace:**&nbsp;<a href="N_Cyjb_Text">Cyjb.Text</a><br />**Assembly:**&nbsp;Cyjb (in Cyjb.dll) Version: 1.0.0

## 语法

**C#**<br />
``` C#
public int Read(
	int idx
)
```


#### 参数
&nbsp;<dl><dt>idx</dt><dd>Type: <a href="https://docs.microsoft.com/dotnet/api/system.int32" target="_blank" rel="noopener noreferrer">System.Int32</a><br />要读取的索引。</dd></dl>

#### 返回值
Type: <a href="https://docs.microsoft.com/dotnet/api/system.int32" target="_blank" rel="noopener noreferrer">Int32</a><br />文本读取器中之后的 *idx* 索引的字符， 或为 `-1`（如果没有更多的可用字符）。

## Exceptions
&nbsp;<table><tr><th>异常</th><th>条件</th></tr><tr><td><a href="https://docs.microsoft.com/dotnet/api/system.objectdisposedexception" target="_blank" rel="noopener noreferrer">ObjectDisposedException</a></td><td>当前 <a href="T_Cyjb_Text_SourceReader">SourceReader</a> 已关闭。</td></tr><tr><td><a href="https://docs.microsoft.com/dotnet/api/system.argumentoutofrangeexception" target="_blank" rel="noopener noreferrer">ArgumentOutOfRangeException</a></td><td>*idx* 小于 `0`。</td></tr></table>

## 参见


#### Reference
<a href="T_Cyjb_Text_SourceReader">SourceReader 类</a><br /><a href="Overload_Cyjb_Text_SourceReader_Read">Read 重载</a><br /><a href="N_Cyjb_Text">Cyjb.Text 命名空间</a><br />