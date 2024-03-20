# ListBase(*T*).Item 属性 
 

获取或设置指定索引处的元素。

**Namespace:**&nbsp;<a href="N_Cyjb_Collections_ObjectModel">Cyjb.Collections.ObjectModel</a><br />**Assembly:**&nbsp;Cyjb (in Cyjb.dll) Version: 1.0.23+7750dd8e971297c5fa962a3bee37fb78f72793f6

## 语法

**C#**<br />
``` C#
public T this[
	int index
] { get; set; }
```


#### 参数
&nbsp;<dl><dt>index</dt><dd>Type: <a href="https://docs.microsoft.com/dotnet/api/system.int32" target="_blank" rel="noopener noreferrer">System.Int32</a><br />要获取或设置的元素从零开始的索引。</dd></dl>

#### 属性值
Type: <a href="T_Cyjb_Collections_ObjectModel_ListBase_1">*T*</a><br />指定索引处的元素。

#### 实现
<a href="https://docs.microsoft.com/dotnet/api/system.collections.generic.ilist-1.item#system-collections-generic-ilist-1-item(system-int32)" target="_blank" rel="noopener noreferrer">IList(T).Item(Int32)</a><br /><a href="https://docs.microsoft.com/dotnet/api/system.collections.generic.ireadonlylist-1.item#system-collections-generic-ireadonlylist-1-item(system-int32)" target="_blank" rel="noopener noreferrer">IReadOnlyList(T).Item(Int32)</a><br />

## Exceptions
&nbsp;<table><tr><th>异常</th><th>条件</th></tr><tr><td><a href="https://docs.microsoft.com/dotnet/api/system.argumentoutofrangeexception" target="_blank" rel="noopener noreferrer">ArgumentOutOfRangeException</a></td><td>*index* 不是当前列表的有效索引。</td></tr></table>

## 参见


#### Reference
<a href="T_Cyjb_Collections_ObjectModel_ListBase_1">ListBase(T) 类</a><br /><a href="N_Cyjb_Collections_ObjectModel">Cyjb.Collections.ObjectModel 命名空间</a><br />