# PooledList(*T*).Insert 方法 (Int32, *T*, Int32)
 

将指定元素重复多次插入到当前列表的指定索引处。

**Namespace:**&nbsp;<a href="N_Cyjb_Collections">Cyjb.Collections</a><br />**Assembly:**&nbsp;Cyjb (in Cyjb.dll) Version: 1.0.21+202ead7fb57493a0899c8c3c14c250aa444a2685

## 语法

**C#**<br />
``` C#
public void Insert(
	int index,
	T item,
	int count
)
```


#### 参数
&nbsp;<dl><dt>index</dt><dd>Type: <a href="https://docs.microsoft.com/dotnet/api/system.int32" target="_blank" rel="noopener noreferrer">System.Int32</a><br />从零开始的索引，应在该位置插入 *item*。</dd><dt>item</dt><dd>Type: <a href="T_Cyjb_Collections_PooledList_1">*T*</a><br />要插入到当前列表的元素。</dd><dt>count</dt><dd>Type: <a href="https://docs.microsoft.com/dotnet/api/system.int32" target="_blank" rel="noopener noreferrer">System.Int32</a><br />要重复的次数。</dd></dl>

## Exceptions
&nbsp;<table><tr><th>异常</th><th>条件</th></tr><tr><td><a href="https://docs.microsoft.com/dotnet/api/system.argumentoutofrangeexception" target="_blank" rel="noopener noreferrer">ArgumentOutOfRangeException</a></td><td>*index* 不是当前列表中的有效索引。</td></tr><tr><td><a href="https://docs.microsoft.com/dotnet/api/system.argumentoutofrangeexception" target="_blank" rel="noopener noreferrer">ArgumentOutOfRangeException</a></td><td>*count* 小于 0。</td></tr></table>

## 参见


#### Reference
<a href="T_Cyjb_Collections_PooledList_1">PooledList(T) 类</a><br /><a href="Overload_Cyjb_Collections_PooledList_1_Insert">Insert 重载</a><br /><a href="N_Cyjb_Collections">Cyjb.Collections 命名空间</a><br />