# SourceReader.Unget 方法 (Int32)
 

回退 *count* 个字符，只有之前的数据未被丢弃时才可以进行回退。 `Unget(1)` 等价于 <a href="M_Cyjb_Text_SourceReader_Unget">Unget()</a>。

**Namespace:**&nbsp;<a href="N_Cyjb_Text">Cyjb.Text</a><br />**Assembly:**&nbsp;Cyjb (in Cyjb.dll) Version: 1.0.0

## 语法

**C#**<br />
``` C#
public int Unget(
	int count
)
```


#### 参数
&nbsp;<dl><dt>count</dt><dd>Type: <a href="https://docs.microsoft.com/dotnet/api/system.int32" target="_blank" rel="noopener noreferrer">System.Int32</a><br />要回退的字符个数。</dd></dl>

#### 返回值
Type: <a href="https://docs.microsoft.com/dotnet/api/system.int32" target="_blank" rel="noopener noreferrer">Int32</a><br />实际回退的字符个数，小于等于 *count*。

## Exceptions
&nbsp;<table><tr><th>异常</th><th>条件</th></tr><tr><td><a href="https://docs.microsoft.com/dotnet/api/system.objectdisposedexception" target="_blank" rel="noopener noreferrer">ObjectDisposedException</a></td><td>当前 <a href="T_Cyjb_Text_SourceReader">SourceReader</a> 已关闭。</td></tr><tr><td><a href="https://docs.microsoft.com/dotnet/api/system.argumentoutofrangeexception" target="_blank" rel="noopener noreferrer">ArgumentOutOfRangeException</a></td><td>*count* 小于 `0`。</td></tr></table>

## 参见


#### Reference
<a href="T_Cyjb_Text_SourceReader">SourceReader 类</a><br /><a href="Overload_Cyjb_Text_SourceReader_Unget">Unget 重载</a><br /><a href="N_Cyjb_Text">Cyjb.Text 命名空间</a><br />