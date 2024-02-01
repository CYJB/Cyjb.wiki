# PooledList(*T*).TryCopyTo 方法 
 

尝试将当前列表中的元素复制到目标 <a href="https://docs.microsoft.com/dotnet/api/system.span-1" target="_blank" rel="noopener noreferrer">Span(T)</a>，并返回已复制的元素个数。

**Namespace:**&nbsp;<a href="N_Cyjb_Collections">Cyjb.Collections</a><br />**Assembly:**&nbsp;Cyjb (in Cyjb.dll) Version: 1.0.21+202ead7fb57493a0899c8c3c14c250aa444a2685

## 语法

**C#**<br />
``` C#
public bool TryCopyTo(
	Span<T> destination,
	out int itemsWritten
)
```


#### 参数
&nbsp;<dl><dt>destination</dt><dd>Type: <a href="https://docs.microsoft.com/dotnet/api/system.span-1" target="_blank" rel="noopener noreferrer">System.Span</a>(<a href="T_Cyjb_Collections_PooledList_1">*T*</a>)<br />要复制到的目标 <a href="https://docs.microsoft.com/dotnet/api/system.span-1" target="_blank" rel="noopener noreferrer">Span(T)</a>。</dd><dt>itemsWritten</dt><dd>Type: <a href="https://docs.microsoft.com/dotnet/api/system.int32" target="_blank" rel="noopener noreferrer">System.Int32</a><br />已复制的元素个数；如果无法复制，则返回 0。</dd></dl>

#### 返回值
Type: <a href="https://docs.microsoft.com/dotnet/api/system.boolean" target="_blank" rel="noopener noreferrer">Boolean</a><br />是否成功复制元素。

## 参见


#### Reference
<a href="T_Cyjb_Collections_PooledList_1">PooledList(T) 类</a><br /><a href="N_Cyjb_Collections">Cyjb.Collections 命名空间</a><br />