# BitList.InsertRange 方法 (Int32, IEnumerable(UInt32))
 

将指定集合中的元素插入 <a href="T_Cyjb_Collections_BitList">BitList</a> 的指定索引处。

**Namespace:**&nbsp;<a href="N_Cyjb_Collections">Cyjb.Collections</a><br />**Assembly:**&nbsp;Cyjb (in Cyjb.dll) Version: 1.0.23+7750dd8e971297c5fa962a3bee37fb78f72793f6

## 语法

**C#**<br />
``` C#
public BitList InsertRange(
	int index,
	IEnumerable<uint> collection
)
```


#### 参数
&nbsp;<dl><dt>index</dt><dd>Type: <a href="https://docs.microsoft.com/dotnet/api/system.int32" target="_blank" rel="noopener noreferrer">System.Int32</a><br />应在此处插入新元素的从零开始的索引。</dd><dt>collection</dt><dd>Type: <a href="https://docs.microsoft.com/dotnet/api/system.collections.generic.ienumerable-1" target="_blank" rel="noopener noreferrer">System.Collections.Generic.IEnumerable</a>(<a href="https://docs.microsoft.com/dotnet/api/system.uint32" target="_blank" rel="noopener noreferrer">UInt32</a>)<br />一个集合，应将其元素插入到 <a href="T_Cyjb_Collections_BitList">BitList</a> 中，其中每个整数表示 32 个连续位。</dd></dl>

#### 返回值
Type: <a href="T_Cyjb_Collections_BitList">BitList</a><br />当前 <a href="T_Cyjb_Collections_BitList">BitList</a> 集合。

## Exceptions
&nbsp;<table><tr><th>异常</th><th>条件</th></tr><tr><td><a href="https://docs.microsoft.com/dotnet/api/system.argumentnullexception" target="_blank" rel="noopener noreferrer">ArgumentNullException</a></td><td>*collection* 为 `null`。</td></tr><tr><td><a href="https://docs.microsoft.com/dotnet/api/system.argumentoutofrangeexception" target="_blank" rel="noopener noreferrer">ArgumentOutOfRangeException</a></td><td>*index* 小于 `0`。</td></tr><tr><td><a href="https://docs.microsoft.com/dotnet/api/system.argumentoutofrangeexception" target="_blank" rel="noopener noreferrer">ArgumentOutOfRangeException</a></td><td>*index* 大于 <a href="P_Cyjb_Collections_BitList_Count">Count</a>。</td></tr></table>

## 参见


#### Reference
<a href="T_Cyjb_Collections_BitList">BitList 类</a><br /><a href="Overload_Cyjb_Collections_BitList_InsertRange">InsertRange 重载</a><br /><a href="N_Cyjb_Collections">Cyjb.Collections 命名空间</a><br />