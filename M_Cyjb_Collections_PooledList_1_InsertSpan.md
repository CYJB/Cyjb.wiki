# PooledList(*T*).InsertSpan 方法 
 

在当前列表的指定索引处插入指定长度的元素，并返回相应的切片用于初始化。

**Namespace:**&nbsp;<a href="N_Cyjb_Collections">Cyjb.Collections</a><br />**Assembly:**&nbsp;Cyjb (in Cyjb.dll) Version: 1.0.21+202ead7fb57493a0899c8c3c14c250aa444a2685

## 语法

**C#**<br />
``` C#
public Span<T> InsertSpan(
	int index,
	int count
)
```


#### 参数
&nbsp;<dl><dt>index</dt><dd>Type: <a href="https://docs.microsoft.com/dotnet/api/system.int32" target="_blank" rel="noopener noreferrer">System.Int32</a><br />从零开始的索引，应在该位置插入元素。</dd><dt>count</dt><dd>Type: <a href="https://docs.microsoft.com/dotnet/api/system.int32" target="_blank" rel="noopener noreferrer">System.Int32</a><br />要插入的元素个数。</dd></dl>

#### 返回值
Type: <a href="https://docs.microsoft.com/dotnet/api/system.span-1" target="_blank" rel="noopener noreferrer">Span</a>(<a href="T_Cyjb_Collections_PooledList_1">*T*</a>)<br />被插入元素的切片。

## Exceptions
&nbsp;<table><tr><th>异常</th><th>条件</th></tr><tr><td><a href="https://docs.microsoft.com/dotnet/api/system.argumentoutofrangeexception" target="_blank" rel="noopener noreferrer">ArgumentOutOfRangeException</a></td><td>*index* 不是当前列表中的有效索引。</td></tr><tr><td><a href="https://docs.microsoft.com/dotnet/api/system.argumentoutofrangeexception" target="_blank" rel="noopener noreferrer">ArgumentOutOfRangeException</a></td><td>*count* 小于 0。</td></tr></table>

## 参见


#### Reference
<a href="T_Cyjb_Collections_PooledList_1">PooledList(T) 类</a><br /><a href="N_Cyjb_Collections">Cyjb.Collections 命名空间</a><br />