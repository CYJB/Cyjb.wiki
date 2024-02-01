# ReadOnlyListBase(*T*).Item 属性 
 

获取指定索引处的元素。

**Namespace:**&nbsp;<a href="N_Cyjb_Collections_ObjectModel">Cyjb.Collections.ObjectModel</a><br />**Assembly:**&nbsp;Cyjb (in Cyjb.dll) Version: 1.0.21+202ead7fb57493a0899c8c3c14c250aa444a2685

## 语法

**C#**<br />
``` C#
public T this[
	int index
] { get; }
```


#### 参数
&nbsp;<dl><dt>index</dt><dd>Type: <a href="https://docs.microsoft.com/dotnet/api/system.int32" target="_blank" rel="noopener noreferrer">System.Int32</a><br />要获取的元素从零开始的索引。</dd></dl>

#### 属性值
Type: <a href="T_Cyjb_Collections_ObjectModel_ReadOnlyListBase_1">*T*</a><br />指定索引处的元素。

#### 实现
<a href="https://docs.microsoft.com/dotnet/api/system.collections.generic.ireadonlylist-1.item#system-collections-generic-ireadonlylist-1-item(system-int32)" target="_blank" rel="noopener noreferrer">IReadOnlyList(T).Item(Int32)</a><br />

## Exceptions
&nbsp;<table><tr><th>异常</th><th>条件</th></tr><tr><td><a href="https://docs.microsoft.com/dotnet/api/system.argumentoutofrangeexception" target="_blank" rel="noopener noreferrer">ArgumentOutOfRangeException</a></td><td>*index* 不是当前列表的有效索引。</td></tr></table>

## 参见


#### Reference
<a href="T_Cyjb_Collections_ObjectModel_ReadOnlyListBase_1">ReadOnlyListBase(T) 类</a><br /><a href="N_Cyjb_Collections_ObjectModel">Cyjb.Collections.ObjectModel 命名空间</a><br />