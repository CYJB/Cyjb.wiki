# ListBase(*T*).RemoveAt 方法 
 

移除当前列表中指定索引处的元素。

**Namespace:**&nbsp;<a href="N_Cyjb_Collections_ObjectModel">Cyjb.Collections.ObjectModel</a><br />**Assembly:**&nbsp;Cyjb (in Cyjb.dll) Version: 1.0.21+202ead7fb57493a0899c8c3c14c250aa444a2685

## 语法

**C#**<br />
``` C#
public void RemoveAt(
	int index
)
```


#### 参数
&nbsp;<dl><dt>index</dt><dd>Type: <a href="https://docs.microsoft.com/dotnet/api/system.int32" target="_blank" rel="noopener noreferrer">System.Int32</a><br />要移除的元素的从零开始的索引。</dd></dl>

#### 实现
<a href="https://docs.microsoft.com/dotnet/api/system.collections.generic.ilist-1.removeat#system-collections-generic-ilist-1-removeat(system-int32)" target="_blank" rel="noopener noreferrer">IList(T).RemoveAt(Int32)</a><br /><a href="https://docs.microsoft.com/dotnet/api/system.collections.ilist.removeat#system-collections-ilist-removeat(system-int32)" target="_blank" rel="noopener noreferrer">IList.RemoveAt(Int32)</a><br />

## Exceptions
&nbsp;<table><tr><th>异常</th><th>条件</th></tr><tr><td><a href="https://docs.microsoft.com/dotnet/api/system.argumentoutofrangeexception" target="_blank" rel="noopener noreferrer">ArgumentOutOfRangeException</a></td><td>*index* 不是当前列表的有效索引。</td></tr></table>

## 参见


#### Reference
<a href="T_Cyjb_Collections_ObjectModel_ListBase_1">ListBase(T) 类</a><br /><a href="N_Cyjb_Collections_ObjectModel">Cyjb.Collections.ObjectModel 命名空间</a><br />