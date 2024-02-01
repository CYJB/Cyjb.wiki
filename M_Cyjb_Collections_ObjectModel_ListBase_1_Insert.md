# ListBase(*T*).Insert 方法 
 

将元素插入当前列表的指定索引处。

**Namespace:**&nbsp;<a href="N_Cyjb_Collections_ObjectModel">Cyjb.Collections.ObjectModel</a><br />**Assembly:**&nbsp;Cyjb (in Cyjb.dll) Version: 1.0.21+202ead7fb57493a0899c8c3c14c250aa444a2685

## 语法

**C#**<br />
``` C#
public void Insert(
	int index,
	T item
)
```


#### 参数
&nbsp;<dl><dt>index</dt><dd>Type: <a href="https://docs.microsoft.com/dotnet/api/system.int32" target="_blank" rel="noopener noreferrer">System.Int32</a><br />从零开始的索引，应在该位置插入 *item*。</dd><dt>item</dt><dd>Type: <a href="T_Cyjb_Collections_ObjectModel_ListBase_1">*T*</a><br />要插入到当前列表中的对象。</dd></dl>

#### 实现
<a href="https://docs.microsoft.com/dotnet/api/system.collections.generic.ilist-1.insert#system-collections-generic-ilist-1-insert(system-int32-0)" target="_blank" rel="noopener noreferrer">IList(T).Insert(Int32, T)</a><br />

## Exceptions
&nbsp;<table><tr><th>异常</th><th>条件</th></tr><tr><td><a href="https://docs.microsoft.com/dotnet/api/system.argumentoutofrangeexception" target="_blank" rel="noopener noreferrer">ArgumentOutOfRangeException</a></td><td>*index* 不是当前列表中的有效索引。</td></tr></table>

## 参见


#### Reference
<a href="T_Cyjb_Collections_ObjectModel_ListBase_1">ListBase(T) 类</a><br /><a href="N_Cyjb_Collections_ObjectModel">Cyjb.Collections.ObjectModel 命名空间</a><br />