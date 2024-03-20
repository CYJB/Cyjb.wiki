# BitList.InsertRange 方法 (Int32, Int32, Boolean)
 

将指定长度的值插入 <a href="T_Cyjb_Collections_BitList">BitList</a> 的指定索引处。

**Namespace:**&nbsp;<a href="N_Cyjb_Collections">Cyjb.Collections</a><br />**Assembly:**&nbsp;Cyjb (in Cyjb.dll) Version: 1.0.23+7750dd8e971297c5fa962a3bee37fb78f72793f6

## 语法

**C#**<br />
``` C#
public BitList InsertRange(
	int index,
	int length,
	bool value
)
```


#### 参数
&nbsp;<dl><dt>index</dt><dd>Type: <a href="https://docs.microsoft.com/dotnet/api/system.int32" target="_blank" rel="noopener noreferrer">System.Int32</a><br />应在此处插入值的从零开始的索引。</dd><dt>length</dt><dd>Type: <a href="https://docs.microsoft.com/dotnet/api/system.int32" target="_blank" rel="noopener noreferrer">System.Int32</a><br />要插入的值的长度。</dd><dt>value</dt><dd>Type: <a href="https://docs.microsoft.com/dotnet/api/system.boolean" target="_blank" rel="noopener noreferrer">System.Boolean</a><br />要插入的值。</dd></dl>

#### 返回值
Type: <a href="T_Cyjb_Collections_BitList">BitList</a><br />当前 <a href="T_Cyjb_Collections_BitList">BitList</a> 集合。

## Exceptions
&nbsp;<table><tr><th>异常</th><th>条件</th></tr><tr><td><a href="https://docs.microsoft.com/dotnet/api/system.argumentoutofrangeexception" target="_blank" rel="noopener noreferrer">ArgumentOutOfRangeException</a></td><td>*index* 小于 `0`。</td></tr><tr><td><a href="https://docs.microsoft.com/dotnet/api/system.argumentoutofrangeexception" target="_blank" rel="noopener noreferrer">ArgumentOutOfRangeException</a></td><td>*length* 小于 `0`。</td></tr><tr><td><a href="https://docs.microsoft.com/dotnet/api/system.argumentoutofrangeexception" target="_blank" rel="noopener noreferrer">ArgumentOutOfRangeException</a></td><td>*index* 大于 <a href="P_Cyjb_Collections_BitList_Count">Count</a>。</td></tr></table>

## 参见


#### Reference
<a href="T_Cyjb_Collections_BitList">BitList 类</a><br /><a href="Overload_Cyjb_Collections_BitList_InsertRange">InsertRange 重载</a><br /><a href="N_Cyjb_Collections">Cyjb.Collections 命名空间</a><br />