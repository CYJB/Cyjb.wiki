# PooledList(*T*).CopyTo 方法 
 

将当前列表中的元素复制到目标 <a href="https://docs.microsoft.com/dotnet/api/system.span-1" target="_blank" rel="noopener noreferrer">Span(T)</a>。

**Namespace:**&nbsp;<a href="N_Cyjb_Collections">Cyjb.Collections</a><br />**Assembly:**&nbsp;Cyjb (in Cyjb.dll) Version: 1.0.23+7750dd8e971297c5fa962a3bee37fb78f72793f6

## 语法

**C#**<br />
``` C#
public void CopyTo(
	Span<T> destination
)
```


#### 参数
&nbsp;<dl><dt>destination</dt><dd>Type: <a href="https://docs.microsoft.com/dotnet/api/system.span-1" target="_blank" rel="noopener noreferrer">System.Span</a>(<a href="T_Cyjb_Collections_PooledList_1">*T*</a>)<br />要复制到的目标 <a href="https://docs.microsoft.com/dotnet/api/system.span-1" target="_blank" rel="noopener noreferrer">Span(T)</a>。</dd></dl>

## Exceptions
&nbsp;<table><tr><th>异常</th><th>条件</th></tr><tr><td><a href="https://docs.microsoft.com/dotnet/api/system.argumentexception" target="_blank" rel="noopener noreferrer">ArgumentException</a></td><td>*destination* 短于当前列表。</td></tr></table>

## 参见


#### Reference
<a href="T_Cyjb_Collections_PooledList_1">PooledList(T) 类</a><br /><a href="N_Cyjb_Collections">Cyjb.Collections 命名空间</a><br />