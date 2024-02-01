# BitList.AddRange 方法 (IEnumerable(UInt32))
 

将指定集合的元素添加到 <a href="T_Cyjb_Collections_BitList">BitList</a> 的末尾。

**Namespace:**&nbsp;<a href="N_Cyjb_Collections">Cyjb.Collections</a><br />**Assembly:**&nbsp;Cyjb (in Cyjb.dll) Version: 1.0.21+202ead7fb57493a0899c8c3c14c250aa444a2685

## 语法

**C#**<br />
``` C#
public BitList AddRange(
	IEnumerable<uint> collection
)
```


#### 参数
&nbsp;<dl><dt>collection</dt><dd>Type: <a href="https://docs.microsoft.com/dotnet/api/system.collections.generic.ienumerable-1" target="_blank" rel="noopener noreferrer">System.Collections.Generic.IEnumerable</a>(<a href="https://docs.microsoft.com/dotnet/api/system.uint32" target="_blank" rel="noopener noreferrer">UInt32</a>)<br />一个集合，其元素应被添加到 <a href="T_Cyjb_Collections_BitList">BitList</a> 的末尾， 其中每个整数表示 32 个连续位。</dd></dl>

#### 返回值
Type: <a href="T_Cyjb_Collections_BitList">BitList</a><br />当前 <a href="T_Cyjb_Collections_BitList">BitList</a> 集合。

## Exceptions
&nbsp;<table><tr><th>异常</th><th>条件</th></tr><tr><td><a href="https://docs.microsoft.com/dotnet/api/system.argumentnullexception" target="_blank" rel="noopener noreferrer">ArgumentNullException</a></td><td>*collection* 为 `null`。</td></tr></table>

## 参见


#### Reference
<a href="T_Cyjb_Collections_BitList">BitList 类</a><br /><a href="Overload_Cyjb_Collections_BitList_AddRange">AddRange 重载</a><br /><a href="N_Cyjb_Collections">Cyjb.Collections 命名空间</a><br />