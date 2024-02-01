# BitList.LastIndexOf 方法 (Boolean, Int32)
 

确定 <a href="T_Cyjb_Collections_BitList">BitList</a> 中特定项最后一次出现的索引。

**Namespace:**&nbsp;<a href="N_Cyjb_Collections">Cyjb.Collections</a><br />**Assembly:**&nbsp;Cyjb (in Cyjb.dll) Version: 1.0.21+202ead7fb57493a0899c8c3c14c250aa444a2685

## 语法

**C#**<br />
``` C#
public int LastIndexOf(
	bool item,
	int startIndex
)
```


#### 参数
&nbsp;<dl><dt>item</dt><dd>Type: <a href="https://docs.microsoft.com/dotnet/api/system.boolean" target="_blank" rel="noopener noreferrer">System.Boolean</a><br />要在 <a href="T_Cyjb_Collections_BitList">BitList</a> 中定位的对象。</dd><dt>startIndex</dt><dd>Type: <a href="https://docs.microsoft.com/dotnet/api/system.int32" target="_blank" rel="noopener noreferrer">System.Int32</a><br />要定位的起始索引。</dd></dl>

#### 返回值
Type: <a href="https://docs.microsoft.com/dotnet/api/system.int32" target="_blank" rel="noopener noreferrer">Int32</a><br />如果在 <a href="T_Cyjb_Collections_BitList">BitList</a> 中找到 *item*， 则为该项最后一次出现的索引；否则为 `-1`。

## Exceptions
&nbsp;<table><tr><th>异常</th><th>条件</th></tr><tr><td><a href="https://docs.microsoft.com/dotnet/api/system.argumentoutofrangeexception" target="_blank" rel="noopener noreferrer">ArgumentOutOfRangeException</a></td><td>*startIndex* 超出了当前列表的有效范围。</td></tr></table>

## 参见


#### Reference
<a href="T_Cyjb_Collections_BitList">BitList 类</a><br /><a href="Overload_Cyjb_Collections_BitList_LastIndexOf">LastIndexOf 重载</a><br /><a href="N_Cyjb_Collections">Cyjb.Collections 命名空间</a><br />